# Orchestrator Studio — Local Multi-Provider Control Plane

**Role in MainFlow:** the cockpit where a developer opens a repository, selects a scoped role, runs multi-provider AI turns, inspects diffs and commits, and coordinates the MCP services.

- **Default bind:** `127.0.0.1:8080`
- **Backend:** Python 3.11+, FastAPI/Starlette, Uvicorn
- **Frontend:** vanilla ES modules and modular CSS; no bundler
- **Persistence:** SQLite with WAL and hardened PRAGMAs
- **Worker topology:** designed around a 3-worker process model coordinated through a SQLite IPC store (configurable; launch scripts default to 3, environment default is 1)

## Responsibilities

1. **Scoped role turns** — resolve `Plan` / `Edit` / `Review` presets to a provider, model, and level.
2. **Provider routing** — adapters for `agy`, `opencode`, `cursor`, and `openrouter`, including streaming output and usage accounting.
3. **MCP permission gate** — explicit per-turn consent for tool access to Planner, Gitter, and optional `ssh_controller`.
4. **Repository workspace** — create/clone/open repos, browse files, inspect diffs, multi-commit and batch revert, worktree operations, remote configuration.
5. **Project state** — chats, messages, usage, Git trace, ToDos, plans, settings, and tombstones in local SQLite.
6. **Sync** — optional debounced Cloudflare R2 state snapshots with deletion-safe merges; optional manual Notion sync.
7. **Live fan-out** — any of the worker processes can stream run events to a connected client.

## Runtime Topology

```mermaid
flowchart LR
  subgraph Browser["Developer browser"]
    SPA[Studio SPA<br/>vanilla ES modules]
  end

  subgraph Server["Orchestrator process group"]
    API[FastAPI app factory]
    RUN[Run manager & role presets]
    GATE[MCP permission gate]
    PROV[Provider adapters<br/>agy · opencode · cursor · openrouter]
    IPC[Worker IPC store<br/>leases + event broadcast]
    STORES[(SQLite WAL stores)]
  end

  subgraph MCP["Companion MCP services"]
    PL[Planner :8001]
    GT[Gitter :8002]
    SSH[ssh_controller :8003 optional]
  end

  SPA -->|HTTP + WS| API
  API --> RUN
  RUN --> GATE
  RUN --> PROV
  RUN --> STORES
  RUN --> IPC
  IPC -->|run events| SPA
  GATE --> PL
  GATE --> GT
  GATE -. optional .-> SSH
```

## Chat Turn Lifecycle

1. The composer sends the chat input together with the active role and selected provider/model/level preset.
2. The API creates or resumes a run in the run manager and resolves the effective configuration from the authoritative role profile.
3. MCP calls requested by the agent pass through the permission gate; approved tools are forwarded to Planner or Gitter with explicit parameters.
4. Provider output streams back as parsed events (text, tool calls, tool diffs, usage).
5. Messages, token usage, file touches, and commit references are persisted.
6. Run events are published to the worker IPC store; the worker runtime broadcasts them so the client receives the stream even if its WebSocket lands on another worker.
7. The SPA hydrates the chat, diff panel, usage view, and ToDo/plan views from persisted state.

## Multi-Worker Synchronization

Orchestrator separates HTTP handling from run streaming across multiple Uvicorn workers. A small **SQLite IPC store** coordinates active worker leases and event publication; a worker runtime ticks leases and delivers events to connected clients.

- **Why IPC instead of sticky sessions:** a browser reconnect or load-balancer choice can hit a different worker without losing a live stream.
- **Why SQLite instead of an external broker:** zero extra infrastructure for a local-first tool; WAL and busy timeouts make short-lived coordination reliable.
- **Failure behavior:** stale leases expire; persisted messages remain in the primary stores even if an in-memory stream is interrupted.

## Provider Adapters and Roles

| Provider family | Integration style | Typical use |
| :--- | :--- | :--- |
| `agy` | Local CLI adapter with streaming output | Default local agent workflows, one-shot extraction |
| `opencode` | CLI/provider adapter | Alternative coding-agent backend |
| `cursor` | CLI/provider adapter | Cursor-backed turns |
| `openrouter` | HTTP provider adapter | Hosted model access through one gateway |

Roles are presets, not hard-coded prompts: the active role influences the default provider/model/level and the intended workflow (`Plan` to design, `Edit` for bounded changes, `Review` for audits). The server resolves the truth; the browser displays it.

## Persistence Model (Summary)

| Store area | What it keeps | Why it matters |
| :--- | :--- | :--- |
| Chats & messages | Conversations, roles, provider/model/level, composed prompts, per-turn token usage | Reproducible turn context and handoff |
| Repos & settings | Repo config, role presets, skills, notes, pins, Notion bindings | Stable workspace identity across sessions |
| Git trace | Per-chat file touches and commits | Connects a conversation to the exact diff/commit |
| ToDos & plans | Hierarchical project ToDo tree, soft deletes, plan mappings | Team-style planning inside a local tool |
| Usage | Token/quota accounting, estimated flags | Cost and capacity visibility |
| Tombstones | Deleted repo/dismissed repo markers | Prevents deleted entities from resurrecting on merge |

All stores share hardened connection settings (WAL, busy timeout) and idempotent schema additions.

## Optional Cloudflare R2 Sync

When configured, `R2StateSync` schedules a **debounced push after mutations** and stores versioned snapshots. Pull/merge uses deletion-safe tombstone merges across SQLite state, project ToDos, and related metadata.

- **Deletion safety:** a deleted entity becomes a tombstone; merging an older snapshot cannot resurrect it.
- **Conflict handling:** deterministic merge helpers operate on structured records rather than replacing whole databases blindly.
- **Local-first:** sync is an enhancement; the app remains fully usable offline.

## Optional Notion Sync

Notion integration is **manual and page-scoped**:

- **Repository sync:** builds a local Git-diff snapshot, runs a one-shot `agy` extraction with MCP disabled, parses the result, and writes deterministic blocks to the bound Notion page.
- **Progress plan sync:** syncs plans in `direct` or `with_tasks` modes and supports bulk completion of project plans with fence-safe updates.
- **Safety defaults:** automatic background logging is disabled by default; page bindings and token/model status are explicit; shared-page tasks use per-repo headings.

## Extending Orchestrator Studio

- Add a route module and register it in the app factory.
- Add a provider adapter and register it in the provider registry.
- Add a store with hardened PRAGMA setup and migration-safe schema additions.
- Add a frontend ES module imported from the main entry and a new numbered CSS file using existing tokens.
- Keep modules concise (under 600 lines) and keep role/config resolution server-authoritative.

## Related Reading

- [ADR-004: SQLite WAL, tombstones, and versioned R2 snapshots](../05_adrs/ADR-004-sqlite-wal-ipc-and-r2.md)
- [Data and state topology](../03_flows/data-and-state-topology.md)
- [Sanitized interfaces](../04_contracts/sanitized-interfaces.md)
- [Showcase plate: Orchestrator control plane](../../showcase/diagrams/01_orchestrator_control_plane.svg)
