# System Boundaries, Ports, and Trust Zones

MainFlow is designed as a set of **local-first services** with narrow, explicit bridges to the outside world. This page records the trust zones, network surfaces, and optional integrations. It intentionally lists only default ports, protocols, and behavioral boundaries—never credentials or environment values.

## Trust Zones

```mermaid
flowchart TB
  subgraph Human["Developer-controlled zone"]
    Dev[Developer browser]
    UI[Orchestrator Studio SPA]
  end

  subgraph Loopback["Loopback-bound services · 127.0.0.1"]
    OS[Orchestrator API :8080]
    PL[Planner MCP :8001]
    GT[Gitter MCP :8002]
    SSH[ssh_controller MCP :8003 optional]
    HUB[SystemDestructor Hub :8766]
    COCK[SystemDestructor Cockpit :3000]
    ENG[Go verification engine]
  end

  subgraph Host["Host filesystem & processes"]
    REPOS[Git repositories under approved roots]
    DB[(SQLite WAL stores)]
    SDSTATE[(.sd runs, logs, reports)]
    PROCS[Allowlisted subprocesses: git, gh, docker, ssh]
  end

  subgraph External["Explicit outbound integrations"]
    LLM[Configured LLM providers]
    GH[GitHub API / Actions via gh]
    R2[(Cloudflare R2 snapshots)]
    NOTION[Scoped Notion pages]
    TARGET[Verification targets: loopback or allowed_ips]
  end

  Dev --> UI
  UI --> OS
  OS --> PL
  OS --> GT
  OS -. optional .-> SSH
  OS --> DB
  OS --> REPOS
  PL --> DB
  GT --> PROCS
  GT --> GH
  HUB --> COCK
  HUB --> ENG
  HUB --> SDSTATE
  ENG --> TARGET
  ENG --> PROCS
  OS --> LLM
  PL --> LLM
  HUB --> LLM
  OS -. opt-in sync .-> R2
  PL -. manual sync .-> R2
  OS -. opt-in .-> NOTION

  classDef local fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b;
  classDef data fill:#e0f2fe,stroke:#0284c7,color:#082f49;
  classDef opt fill:#f1f5f9,stroke:#64748b,color:#1e293b;
  classDef ext fill:#fef3c7,stroke:#d97706,color:#78350f;
  class OS,PL,GT,SSH,HUB,COCK,ENG local;
  class REPOS,DB,SDSTATE,PROCS data;
  class R2 opt;
  class LLM,GH,NOTION,TARGET ext;
```

## Port and Protocol Matrix

| Service | Default bind | Protocol / transports | Primary consumers | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Orchestrator Studio | `127.0.0.1:8080` | HTTP + WebSocket | Developer browser | Single FastAPI app factory; static SPA + API + WS |
| Planner / Searcher MCP | `127.0.0.1:8001` | MCP Streamable HTTP (`/mcp`), SSE (`/sse`, `/messages/`), REST admin | Orchestrator, MCP clients | Also exposes `GET /health`, token-protected admin index/reload |
| Gitter MCP | `127.0.0.1:8002` | MCP Streamable HTTP (`/mcp`), SSE (`/sse`, `/messages/`), `GET /health` | Orchestrator, MCP clients | Stateless; read-only tools by default |
| `ssh_controller` MCP (optional) | `127.0.0.1:8003` | MCP | Orchestrator | Companion integration; disabled unless configured |
| SystemDestructor Hub | `127.0.0.1:8766` | REST + WebSocket (`/ws/live`, `/ws/chat/{id}`) | Cockpit, CLI, engine events | 4-channel Event Hub with ring-buffered broadcast |
| SystemDestructor Cockpit | `127.0.0.1:3000` | Next.js web app | Developer browser | Rewrites `/api/hub/*` to the Hub; live WS clients |
| Go verification engine | Spawned subprocess | JSON over stdio / event frames | Hub `EngineBridge` | No inbound listener by default |
| Verification target | Configurable | HTTP / WebSocket | Go engine | Loopback or explicit `allowed_ips`; demo target defaults to `:8080` in its isolated compose stack |
| Ollama embeddings | `127.0.0.1:11434` | HTTP `/api/embed`, `/api/tags` | Planner, local LLM tasks | Default embedding runtime for Planner |
| Cloudflare R2 (optional) | Outbound HTTPS | S3v4 API via `boto3` | Orchestrator, Planner | Versioned snapshots; manual Planner sync; opt-in Orchestrator sync |
| Notion API (optional) | Outbound HTTPS | REST | Orchestrator | Page-scoped writes; manual sync actions |

> Ports are defaults and configurable. The demo sandbox target in SystemDestructor defaults to `:8080` inside its own compose network; when running locally alongside Orchestrator, assign a non-conflicting port.

## Zone-by-Zone Boundaries

### 1. Browser to local services

The SPA talks only to its own origin. In development and default operation, Orchestrator, Planner, Gitter, the Hub, and the Cockpit bind to loopback. Browser sessions can open WebSockets for streaming turns and live verification events.

### 2. Orchestrator to MCP services

MCP calls pass through the per-turn permission gate. Tool inputs are scoped to a named project or repository path, and destructive or expensive Planner operations refuse autonomous agent calls. Optional `ssh_controller` is a separate companion and is not required for the core loop.

### 3. Gitter to host repositories and GitHub

Gitter never invokes a shell. It executes allowlisted binaries (`git`, `gh`) via `asyncio.create_subprocess_exec`, validates refs and paths, scrubs prompt-related environment variables, applies per-command timeouts, and runs operations inside the mounted repositories volume. In container deployments, that mount is the practical boundary for accessible repositories.

### 4. Planner to host repositories and Ollama

Planner reads source files under the provided repo path, parses supported languages with Tree-sitter, and calls Ollama for embeddings. It writes only its own SQLite databases and sync-state sidecars under its data directory, plus optional R2 uploads when an operator explicitly triggers them.

### 5. SystemDestructor control plane to data plane

The Python control plane handles projects, plans, approvals, chat, storage, and reporting. The Go engine executes high-volume traffic, concurrency bursts, WebSocket storms, RBAC probes, and cooldown ramps. Traffic targets are restricted by a DNS-resolved allowlist: loopback plus explicit `allowed_ips`. The pinned HTTP client blocks redirects that change host/port or downgrade HTTPS to HTTP, and protected IDs cannot be mutated by default methods.

### 6. SystemDestructor to targets and monitoring sources

Local mode monitors `/proc` and the Docker socket. Remote mode uses a **read-only SSH monitor** with an allowlisted command set, shell-metacharacter rejection, and no mutating remote commands. Bootstrap scripts are generated but not auto-executed; the human must confirm.

### 7. Optional outbound integrations

- **Cloudflare R2**: versioned snapshots with zstd compression and checksum verification. Planner push/pull is manual-only; Orchestrator state sync is debounced and tombstone-aware.
- **Notion**: page-scoped manual repo git-diff sync and plan/progress sync. The extraction step runs a one-shot model call with MCP disabled, then performs deterministic writes.
- **`ssh_controller`**: optional remote control companion; not required for the primary workflow.

## Input and Artifact Hygiene

- **`.sdignore`** is enforced for verification projects so sensitive paths are excluded from context and artifacts.
- **Secret redaction** runs across API responses, events, reports, and runtime telemetry; LLM outbound prompts are sanitized and token budgets are hard-capped.
- **Sanitized examples:** this public showcase contains synthetic placeholders only. No real host paths, account IDs, page IDs, tokens, emails, or client data are published.

## Related Reading

- [Security and guardrails](../03_flows/security-and-guardrails.md)
- [Data and state topology](../03_flows/data-and-state-topology.md)
- [ADR-002: Manual-only MCP gates](../05_adrs/ADR-002-manual-only-mcp-gates.md)
- [ADR-003: Read-only default Git](../05_adrs/ADR-003-read-only-default-git.md)
- [ADR-005: Dual-mode local/remote](../05_adrs/ADR-005-dual-mode-local-remote.md)
