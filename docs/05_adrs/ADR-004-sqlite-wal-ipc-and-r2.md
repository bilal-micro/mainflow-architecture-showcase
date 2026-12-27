# ADR-004 · SQLite WAL, Tombstones, and Versioned R2 Snapshots

- **Status:** Accepted
- **Date:** 2026-12-27
- **Deciders:** MainFlow architecture
- **Scope:** Orchestrator Studio, Planner, and optional Cloudflare R2 sync

## Context

MainFlow is a local-first developer toolchain. It must work offline, start with minimal infrastructure, survive multi-worker concurrency, and optionally sync state across devices without losing deletions or corrupting binary index databases.

The workloads are modest by database standards but sensitive to:

- concurrent access from multiple local worker processes;
- deletion resurrection during merges;
- partial/corrupt snapshot downloads;
- long-running re-indexing that replaces a database while queries are in flight;
- avoiding operational overhead (no always-on Postgres/Redis required for a single developer).

## Decision

Use **SQLite WAL** as the local persistence engine, augmented by deletion-safe merges and versioned snapshots.

### Orchestrator

- Store chats, messages, repos, settings, usage, Git trace, ToDos, and tombstones in SQLite with WAL and busy timeouts.
- Coordinate the 3-worker process model through a small SQLite IPC store for leases and event broadcast.
- Push debounced, versioned state snapshots to R2 when configured.
- Use deterministic merge helpers for SQLite state, ToDos, and tombstones. Deletions create tombstones that take precedence during merge so older snapshots cannot resurrect deleted entities.

### Planner

- Replaceable indexes use timestamped versioned files (`<project>_<UTC>.sqlite3`).
- Writes finish with a WAL checkpoint, then an atomic file replace; stale WAL/SHM sidecars are removed before replacement.
- Old local and remote versions are pruned within a bounded retention window.
- R2 snapshots are zstd-compressed (level 3), SHA-256 checksummed, and verified with SQLite `integrity_check` before use.
- A `.sync_state.json` sidecar records pulled version metadata; `check_vector_db_version` compares local vs remote state without downloading by default.
- Bounded in-memory caches (`MatrixLRUCache` and store cache) keep hot vector matrices within a memory budget.

### SystemDestructor

- Store control-plane state in a versioned SQLite WAL database (`.sd/runs.db`, schema v11) and keep large/append-only run artifacts as JSONL/Markdown under `.sd/`.
- Live event fan-out uses an in-memory ring buffer per channel rather than persisting every transient event.

## Alternatives Considered

| Alternative | Why rejected |
| :--- | :--- |
| PostgreSQL or Redis | Heavy operational overhead for a local single-user tool; breaks offline/local-first simplicity |
| Plain JSON/file state sync | Race-prone, hard to merge deletions, easy to corrupt under concurrent writers |
| Syncing live SQLite files directly | Risk of copying inconsistent WAL state; no integrity/checksum gate |
| Git-based state sync | Binary SQLite conflicts are painful; merges are not entity-aware |
| Remote hosted database | Network dependency, latency, privacy exposure, and availability coupling |

## Consequences

### Positive

- Zero external infrastructure; the tool works offline and starts instantly.
- Versioned snapshots provide rollback and cross-device sync with integrity checks.
- Tombstones prevent the classic "deleted item reappears after sync" failure.
- Atomic index replacement keeps queries safe during re-indexing.
- Bounded caches make memory usage predictable during large-repo searches.

### Negative / Trade-offs

- SQLite is single-writer per database; write bursts rely on WAL, busy timeouts, and short transactions.
- Merge helpers for tombstones/ToDos/skills add code and require tests as schemas evolve.
- Version pruning can discard older snapshots outside the retention window.
- R2 sync is eventually consistent; conflicts are resolved deterministically rather than interactively.
- Tombstone tables need monitoring/compaction strategy in long-lived installations.

## Related

- [Orchestrator Studio](../02_pillars/orchestrator-studio.md)
- [Planner / Codebase Intelligence](../02_pillars/planner-code-intelligence.md)
- [Data and state topology](../03_flows/data-and-state-topology.md)
- [ADR-002: Manual-only MCP gates](ADR-002-manual-only-mcp-gates.md)
