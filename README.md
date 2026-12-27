# MainFlow — AI Engineering Control Plane & Verification Architecture

**How I work:** plan, search, edit, verify, and ship with four cooperating local-first systems.

> **Public Architecture & Documentation Showcase**
> This repository contains architecture documentation, diagrams, and sanitized interface contracts only. The production source code is hosted privately. No proprietary source code, secrets, client data, credentials, or Git history are included here.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="showcase/demo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="showcase/demo-light.svg">
    <img alt="MainFlow architecture blueprint showing Orchestrator Studio, Planner Searcher MCP, Gitter MCP, SystemDestructor, and optional companions" src="showcase/demo-light.svg" width="100%">
  </picture>
</p>

## Why I Built MainFlow

AI coding agents are powerful but easy to run unsafely: they can wander outside a scoped task, call tools without consent, edit more than intended, mutate Git history, or claim reliability without proof. MainFlow is the control plane I built around that reality.

It keeps the human in charge while letting agents do deep work:

- **Scoped turns** — every agent turn has an explicit role (`Plan`, `Edit`, `Review`), a provider/model choice, and a bounded tool surface.
- **Grounded code intelligence** — Tree-sitter ASTs plus semantic embeddings index real symbols, files, and call graphs.
- **Safe Git & CI** — a stateless MCP server that defaults to read-only and runs allowlisted `git`/`gh` subprocesses without a shell.
- **Runtime proof** — a deterministic verification engine that stress-tests concurrency, security, and reliability without putting AI in the traffic loop.
- **Local-first state** — SQLite WAL stores, deletion-safe tombstones, and optional versioned Cloudflare R2 snapshots.

## Four Pillars

| Pillar | Role | Default port | Signature capability |
| :--- | :--- | :--- | :--- |
| **Orchestrator Studio** | Local orchestration cockpit | `127.0.0.1:8080` | Multi-provider `Plan` / `Edit` / `Review` turns, MCP permission gate, 3-worker SQLite IPC, optional R2 & Notion sync |
| **Planner / Searcher MCP** | Codebase intelligence | `127.0.0.1:8001` | Tree-sitter parsing for 8 languages, Ollama + `unclemusclez/jina-embeddings-v2-base-code` 768-dim FP32 search, call/import relations |
| **Gitter MCP** | Git & CI orchestration | `127.0.0.1:8002` | Stateless, read-only-by-default tools, no-shell `SafeGitRunner`, atomic commit/push, WIP rescue, CI inspection |
| **SystemDestructor** | White-box verification platform | `:8766` Hub · `:3000` Cockpit | Python control plane + deterministic Go data plane, 5 workload runners, guardrails, HDR telemetry, teardown audit |

### High-Level Topology

```mermaid
flowchart TB
  Dev[Developer] --> OS[Orchestrator Studio<br/>127.0.0.1:8080]

  subgraph Local["Local workstation · loopback by default"]
    OS
    subgraph Tools["MCP tool layer"]
      PL[Planner / Searcher MCP<br/>127.0.0.1:8001]
      GT[Gitter MCP<br/>127.0.0.1:8002]
    end
    subgraph Verify["Verification plane"]
      SD[SystemDestructor Hub<br/>127.0.0.1:8766]
      COCKPIT[Next.js Cockpit<br/>127.0.0.1:3000]
      ENGINE[Go deterministic engine<br/>5 workload runners]
      TARGET[Target under test<br/>HTTP / WebSocket]
    end
  end

  subgraph Optional["Optional companions · explicit opt-in"]
    SSH[ssh_controller MCP<br/>127.0.0.1:8003]
    R2[(Cloudflare R2<br/>versioned snapshots)]
    NOTION[Scoped Notion sync]
  end

  OS -->|semantic & symbol search| PL
  OS -->|status, diffs, CI, commits| GT
  OS -->|approved RunPlan| SD
  COCKPIT -->|REST + WS| SD
  SD --> ENGINE
  ENGINE --> TARGET
  PL -. manual-only sync .-> R2
  OS -. debounced state sync .-> R2
  OS -. optional .-> SSH
  OS -. optional manual sync .-> NOTION

  classDef orch fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b;
  classDef code fill:#e0f2fe,stroke:#0284c7,color:#082f49;
  classDef git fill:#d1fae5,stroke:#059669,color:#064e3b;
  classDef ver fill:#fef3c7,stroke:#d97706,color:#78350f;
  classDef opt fill:#f1f5f9,stroke:#64748b,color:#1e293b;
  class OS,COCKPIT orch;
  class PL code;
  class GT git;
  class SD,ENGINE,TARGET ver;
  class SSH,R2,NOTION opt;
```

## Showcase Plates

| Plate | What it shows |
| :--- | :--- |
| [`showcase/demo-dark.svg`](showcase/demo-dark.svg) · [`showcase/demo-light.svg`](showcase/demo-light.svg) | Full animated MainFlow blueprint (`1600×920`), light and dark |
| [`showcase/diagrams/01_orchestrator_control_plane.svg`](showcase/diagrams/01_orchestrator_control_plane.svg) | Orchestrator Studio: role presets, provider routing, MCP consent, SQLite stores, worker IPC, optional sync |
| [`showcase/diagrams/02_systemdestructor_engine.svg`](showcase/diagrams/02_systemdestructor_engine.svg) | Control plane vs data plane, 4-channel WS hub, guardrails, runners, telemetry, monitor, teardown |
| [`showcase/diagrams/03_end_to_end_sdlc_loop.svg`](showcase/diagrams/03_end_to_end_sdlc_loop.svg) | Seven-stage engineering loop with human gates and a feedback loop |

All SVG plates are self-contained: zero scripts, zero external fonts, zero remote resources, and reduced-motion support. Open them directly in a browser or preview them in GitHub Light/Dark mode.

## Documentation Map

### 01 · Overview

- [How I Work](docs/01_overview/how-i-work.md) — the daily loop, roles, handoffs, and failure recovery
- [System Boundaries](docs/01_overview/system-boundaries.md) — trust boundaries, port/protocol matrix, optional companions

### 02 · Pillars

- [Orchestrator Studio](docs/02_pillars/orchestrator-studio.md) — multi-provider turns, IPC broadcast, R2 & Notion sync
- [Planner / Codebase Intelligence](docs/02_pillars/planner-code-intelligence.md) — AST indexing, Ollama embeddings, hybrid search, R2 versioning
- [Gitter · Git & CI MCP](docs/02_pillars/gitter-git-ci-mcp.md) — stateless tools, SafeGitRunner, atomic Git operations, WIP rescue
- [SystemDestructor](docs/02_pillars/systemdestructor-verification.md) — control/data plane split, guardrails, workload runners, teardown

### 03 · Cross-Cutting Flows

- [End-to-End Lifecycle](docs/03_flows/end-to-end-lifecycle.md) — happy path plus retry, failure, and rollback handling
- [Security & Guardrails](docs/03_flows/security-and-guardrails.md) — defense in depth across MCP, subprocesses, network, and secrets
- [Data & State Topology](docs/03_flows/data-and-state-topology.md) — SQLite WAL stores, tombstones, versioned snapshots, ring buffers

### 04 · Sanitized Contracts

- [Sanitized Interfaces](docs/04_contracts/sanitized-interfaces.md) — illustrative MCP, HTTP, WebSocket `EventEnvelope`, and `RunPlan` shapes

### 05 · Architecture Decision Records

1. [ADR-001 · Control Plane vs Data Plane](docs/05_adrs/ADR-001-control-vs-data-plane.md)
2. [ADR-002 · Manual-Only MCP Gates](docs/05_adrs/ADR-002-manual-only-mcp-gates.md)
3. [ADR-003 · Read-Only Default Git & SafeGitRunner](docs/05_adrs/ADR-003-read-only-default-git.md)
4. [ADR-004 · SQLite WAL, Tombstones & Versioned R2 Snapshots](docs/05_adrs/ADR-004-sqlite-wal-ipc-and-r2.md)
5. [ADR-005 · Dual-Mode Local/Remote & Human Bootstrap](docs/05_adrs/ADR-005-dual-mode-local-remote.md)

## Verified Engineering Highlights

- **Orchestrator Studio** coordinates three Uvicorn workers through a SQLite IPC store; any worker can stream run events to the active client, and role presets resolve effective provider/model configuration per turn.
- **Planner** actively uses **Ollama only** as its embedding runtime. The default model is **`unclemusclez/jina-embeddings-v2-base-code`**, producing **768-dim, L2-normalized FP32** vectors at batch size 64 (configurable; forced to CPU in slim server mode).
- **Gitter** exposes **10 always-on read-only tools** and **6 additional mutation/sync tools** only when `READ_ONLY_MCP=false`.
- **SystemDestructor** enforces DNS-resolved IP allowlists, host/port pinning, redirect downgrade blocking, protected-ID mutation guards, read-only SSH monitoring, and post-teardown auditing.
- **Optional companions** (`ssh_controller`, Cloudflare R2 versioned sync, scoped Notion sync) are disabled unless explicitly configured.

## Public / Private Boundary

| Included here | Not included here |
| :--- | :--- |
| Architecture narratives, diagrams, ADRs, and sanitized illustrative contracts | Application source code (Python, Go, TypeScript, SQL, shell) |
| Public component names, ports, and verified capability counts | Secrets, tokens, credentials, private IPs, real bucket/account/page IDs |
| Sanitized example payloads using placeholder values | Client data, production data, internal `.env` files, SQLite databases |
| Relative documentation links | Private Git history or commit metadata |

## Explore

- Portfolio: [belal-hassan.com](https://belal-hassan.com)
- Profile: [github.com/bilal-micro](https://github.com/bilal-micro)
- Machine-readable showcase metadata: [`showcase/portfolio-meta.json`](showcase/portfolio-meta.json)
