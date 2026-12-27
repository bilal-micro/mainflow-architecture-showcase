# Data and State Topology

MainFlow is local-first: each pillar owns its own state, storage format, and consistency model. Optional Cloudflare R2 sync connects state across devices without requiring a central database.

## State Ownership

```mermaid
flowchart TB
  subgraph OS["Orchestrator Studio"]
    ODB[(SQLite WAL<br/>chats · messages · repos · settings<br/>usage · git trace · ToDos · tombstones)]
    OIPC[(Worker IPC DB<br/>leases + event broadcast)]
  end

  subgraph PL["Planner / Searcher MCP"]
    PDBS[(Versioned SQLite WAL<br/>components · edges · sync_meta)]
    PCACHE[MatrixLRUCache<br/>bounded vector matrices]
    PSTATE[.sync_state.json sidecars]
  end

  subgraph GT["Gitter MCP"]
    GSTATE[Stateless: repository files + git metadata only]
  end

  subgraph SD["SystemDestructor"]
    SDDB[(.sd/runs.db · schema v11<br/>projects · runs · chats · blueprints · seeds · checkpoints)]
    SDART[.sd/logs · .sd/reports · .sd/bootstrap]
    RING[EventHubBroker ring buffer 1000<br/>4 channels in memory]
  end

  R2[(Cloudflare R2<br/>versioned snapshots)]

  ODB <-->|tombstone-aware merge| R2
  PDBS <-->|manual zstd snapshots| R2
  PDBS --- PCACHE
  PDBS --- PSTATE
  SDDB --- SDART
  RING -. transient .- SDDB
```

## Store Inventory

| Pillar | Store / artifact | Format | Consistency and retention |
| :--- | :--- | :--- | :--- |
| Orchestrator | Primary local DB | SQLite WAL + hardened PRAGMAs | Single local database; debounced R2 snapshots |
| Orchestrator | Worker IPC store | SQLite | Short-lived leases and events shared across workers |
| Orchestrator | Tombstones | SQLite tables | Deletions win during merges; prevent resurrection |
| Planner | Versioned index DB | `<project>_<UTC-timestamp>.sqlite3` + WAL/SHM | Atomic replace; old versions pruned; bounded cache |
| Planner | Sync state | `<db>.sync_state.json` | Written on R2 pull; supports version comparison |
| Gitter | Repository state | Git objects, refs, worktree | No database; filesystem is the source of truth |
| SystemDestructor | Control DB | `.sd/runs.db` (schema v11) | SQLite WAL; stores runs, projects, plans, chats, seeds, checkpoints |
| SystemDestructor | Artifacts | JSONL logs, Markdown reports, bootstrap files | Per-run artifacts under `.sd/` |
| SystemDestructor | Event streams | In-memory ring buffer per channel | Capacity 1000; transient live fan-out |
| Optional | Cloudflare R2 | Versioned compressed snapshots | Immutable versions; remote pruning window |

## Orchestrator R2 State Sync

```mermaid
sequenceDiagram
  participant Mutation as Local mutation
  participant Sync as R2StateSync
  participant Store as SQLite stores
  participant R2 as Cloudflare R2
  participant Merge as Tombstone / SQLite / ToDo merge

  Mutation->>Store: Write entity / delete entity
  Mutation->>Sync: schedule_push (debounced)
  Sync->>Store: Collect snapshot state + tombstones
  Sync->>R2: Upload versioned snapshot
  Sync-->>Sync: Record sync epoch
  Note over Sync,R2: Later on another device or startup
  Sync->>R2: Fetch remote snapshot metadata
  Sync->>R2: Download newer snapshot
  Sync->>Merge: Merge local + remote + tombstones
  Merge-->>Store: Apply deterministic merged state
```

Key properties:

- **Deletion safety:** deletes create tombstones; merging older data cannot bring the entity back.
- **Scoped merge helpers:** repositories, ToDos, skills, and general SQLite records have dedicated merge logic.
- **Debounced push:** mutation bursts do not trigger a snapshot per write.
- **Tombstone tables:** deleted repositories and dismissed repositories are tracked explicitly; ToDos use soft deletes.

## Planner Versioned Index Lifecycle

```mermaid
flowchart LR
  BUILD[Full index or remap] --> WRITE[Write components + edges + sync_meta]
  WRITE --> CKPT[WAL checkpoint TRUNCATE]
  CKPT --> RENAME[Atomic os.replace to versioned timestamp DB]
  RENAME --> PRUNE[Prune old local versions]
  RENAME -. manual push .-> PUSH[zstd + SHA-256 + upload]
  PUSH --> RPRUNE[Prune remote versions]
  PULL[Manual pull latest] --> VERIFY[Decompress + SHA-256 + integrity_check]
  VERIFY --> REPLACE[Remove stale WAL/SHM + atomic replace]
  REPLACE --> STATE[Write .sync_state.json + prune local]
```

- **Embedding matrices:** stored as float32 BLOBs and loaded into a bounded in-memory cache.
- **Incremental remap:** removes components by path, upserts parsed components, re-resolves edges on the remapped subset, records remap metadata, checkpoints, and publishes a new version.
- **Version comparison:** compares local metadata/version timestamps with remote object metadata and reports `local`, `r2`, `in_sync`, `neither`, or `unknown`.

## SystemDestructor State and Events

- **Control DB:** schema version 11 covers projects, runs, blueprints, seeds, checkpoints, traces, settings, and operator inputs.
- **Run lifecycle:** a run moves through planning, approval, execution, verification, teardown, and reporting; checkpoints and operator inputs are persisted for recovery.
- **Pre-flight and teardown:** a pre-flight fingerprint captures initial state; the mutation ledger records changes; the post-teardown auditor verifies cleanup.
- **Live events:** `EventEnvelope` frames flow through four channels (`workers.telemetry`, `agents.live`, `paths.execution`, `feed.global`) with a ring buffer of 1000 per broker. The Cockpit and chat clients subscribe over WebSockets.
- **Artifacts:** JSONL logs and reports stay on disk under `.sd/`; reports can be diffed across runs and summarized into scorecards.

## Concurrency and Consistency Model

| Concern | Approach |
| :--- | :--- |
| Multiple local readers/writers | SQLite WAL + busy timeout; short transactions |
| Multiple Uvicorn workers | SQLite IPC leases + broadcast events; persisted chat data is authoritative |
| Large planners vs memory | Bounded store cache + bounded matrix cache (default capacity 2 projects) |
| Atomic index updates | Checkpoint, write new versioned file, atomic rename, prune old |
| Remote sync conflicts | Tombstone-aware deterministic merge; versioned snapshots instead of blind overwrite |
| Live event backpressure | Ring buffer + ring-buffered WebSocket subscribers; persistence remains separate |
| Dirty worktree during sync | WIP rescue branch before fetch/fast-forward |
| Target mutation safety | Pre-flight fingerprint + mutation ledger + rollback + teardown audit |

## Retention and Recovery

- **Planner:** keeps a bounded set of recent local and remote versions; sync-state sidecar allows safe skip when up to date.
- **Orchestrator:** retains local history and sync epochs; an older snapshot cannot override newer tombstones.
- **SystemDestructor:** keeps run history, logs, reports, and checkpoints under `.sd/`; recovery command can resume interrupted runs.
- **Gitter:** no retention to manage; recovery is Git's own object store and reflog plus explicit rescue branches.

## Related Reading

- [Orchestrator Studio](../02_pillars/orchestrator-studio.md)
- [Planner / Codebase Intelligence](../02_pillars/planner-code-intelligence.md)
- [SystemDestructor](../02_pillars/systemdestructor-verification.md)
- [ADR-004: SQLite WAL, tombstones, and versioned R2 snapshots](../05_adrs/ADR-004-sqlite-wal-ipc-and-r2.md)
