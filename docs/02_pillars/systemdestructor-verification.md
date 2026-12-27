# SystemDestructor — White-Box Verification Platform

**Role in MainFlow:** answer one question with runtime proof — **"Is the system actually solid, stable, and secure under pressure?"**

SystemDestructor combines an AI **control plane** (`sd-brain`, Python) that plans and analyzes with a deterministic **data plane** (`sd-engine`, Go) that executes high-concurrency traffic. **Zero AI is in the traffic loop.**

- **Hub:** FastAPI REST + WebSocket on `127.0.0.1:8766`
- **Cockpit:** Next.js + React + TypeScript on `:3000`
- **Engine:** spawned Go subprocess with deterministic runners and HDR telemetry
- **Persistence:** SQLite WAL (`.sd/runs.db`, schema v11) plus JSONL logs/reports
- **Demo target:** intentionally vulnerable FastAPI sandbox on `:8080` in its own compose stack

## Capabilities

1. **Strict control/data plane split** — plans compile to structured JSON; the Go engine executes without model calls.
2. **Five deterministic workload families** — HTTP load, barrier races, WebSocket resilience, RBAC matrices, and cooldown memory-leak ramps.
3. **Unified live event hub** — four WebSocket channels feed cockpit, CLI, and chat views.
4. **Defense-in-depth guardrails** — DNS-resolved IP allowlists, pinned dialer and redirect policy, protected IDs, and read-only remote monitoring.
5. **Deterministic verification** — HDR histograms, assertion-based finding classifications, pre-flight fingerprints, rollback ledger, and post-teardown audit.
6. **Reports and diffs** — Markdown reports, scorecards, run-to-run diffs, and verified findings with evidence.
7. **Onboarding pipeline** — project blueprint validation, bootstrap script generation, container gate/repair, auth/reseed, flow cartography, and approval-gated chat plan compilation.

## Runtime Topology

```mermaid
flowchart TB
  subgraph UI["Developer surfaces"]
    COCK[Cockpit · Next.js :3000]
    CLI[sd CLI · Typer]
    CHAT[AGY chat · plan compilation]
  end

  subgraph Control["Control plane · Python"]
    HUB[Hub · FastAPI :8766]
    BROKER[EventHubBroker<br/>4 channels · ring 1000]
    ORCH[Orchestrator + stage pipeline]
    AGENTS[AG1 data · AG2 access · AG3 concurrency planners]
    GW[LLM gateway<br/>agy · opencode · openrouter · ollama · custom]
    STORE[(SQLite WAL .sd/runs.db<br/>schema v11 + artifacts)]
    BRIDGE[EngineBridge<br/>subprocess bridge]
    TEARDOWN[Pre-flight fingerprint · rollback ledger · post-audit]
  end

  subgraph Data["Data plane · Go · zero AI"]
    GUARD[Guardrails<br/>allowlist · pinned dialer · protected IDs]
    RUN[Workload runners<br/>http_load · barrier_race · ws_resilience<br/>rbac_matrix · cooldown_ramp]
    TEL[HDR telemetry · sampler · self-monitor]
    MON[Monitor<br/>local /proc + Docker or read-only SSH]
  end

  TARGET[Target under test<br/>loopback or allowed_ips]

  COCK --> HUB
  CLI --> HUB
  CHAT --> ORCH
  HUB --> BROKER
  HUB --> ORCH
  ORCH --> AGENTS
  ORCH --> GW
  HUB --> STORE
  HUB --> BRIDGE
  BRIDGE -->|approved RunPlan JSON| RUN
  RUN --> GUARD
  GUARD --> TARGET
  RUN --> TEL
  TEL -->|EventEnvelope| HUB
  MON -->|resource samples| TEL
  MON -. read-only .-> TARGET
  TEL --> TEARDOWN
  BROKER --> COCK
```

## Control Plane vs Data Plane

| Concern | Control plane (Python) | Data plane (Go) |
| :--- | :--- | :--- |
| Planning | LLM planners compile `RunPlan` JSON | Not present |
| Traffic execution | Never | Deterministic runners with bounded concurrency |
| Guardrails | Plan validation, approval gates | DNS allowlist, pinned dials, redirect lock, protected IDs |
| Telemetry | Persistence, reporting, WebSocket broadcast | HDR histograms, sampler, self-monitor |
| Teardown | Fingerprint, audit, rollback ledger | Stops workloads, releases state |
| Failure handling | Retry/feedback at planner layer | Stop evaluator halts traffic deterministically |

## Workload Runners

| Runner | What it stresses | Evidence produced |
| :--- | :--- | :--- |
| `http_load` | Sustained request throughput and latency | HDR latency histograms, status-class counts, error rates |
| `barrier_race` | Synchronized concurrent access to shared state | Race outcomes, duplicate/consistency assertions |
| `ws_resilience` | WebSocket connect/disconnect/storm behavior | Connection success, message delivery, disconnect outcomes |
| `rbac_matrix` | Role × endpoint authorization combinations | Allowed/denied matrix assertions, leaked-access findings |
| `cooldown_ramp` | Memory/resource growth and recovery | Sampled resource trends, leak-detector signals |

## Guardrails and Safety

```mermaid
flowchart LR
  PLAN[RunPlan JSON] --> VALID[Contract validation]
  VALID --> APPROVE{Human approval?}
  APPROVE -->|no| BLOCK[Hold / reject]
  APPROVE -->|yes| ALLOW[DNS-resolved allowlist]
  ALLOW -->|not loopback / allowed_ips| BLOCK
  ALLOW --> PIN[Pinned dialer + redirect lock]
  PIN --> PROT[Protected-ID mutation guard]
  PROT --> EXEC[Execute workload]
  EXEC --> AUDIT[Teardown audit]
```

- **DNS-resolved IP allowlist:** target URLs resolve and must map to loopback or explicitly allowed IPs; the dialer pins validated IPs to prevent rebinding.
- **Host/port pinning & redirect lock:** redirects cannot switch host/port or downgrade HTTPS to HTTP.
- **Protected IDs:** mutating methods (`PUT`, `PATCH`, `DELETE`) touching protected IDs in path, query, or JSON body are rejected by default.
- **Human bootstrap:** generated local bootstrap scripts are not auto-executed; an operator confirms and passes a healthcheck.
- **Chat approval:** compiled chat plans require explicit approval before execution.
- **Read-only SSH monitor:** only allowlisted `/proc`, `docker stats`, and `docker inspect` commands; shell metacharacters are rejected.
- **Context hygiene:** `.sdignore` enforces exclusions; secrets are redacted across API responses, events, reports, and runtime telemetry.

## Live Event Hub

All producers publish `EventEnvelope` frames through one FastAPI Hub over four channels:

| Channel | Payload area |
| :--- | :--- |
| `workers.telemetry` | Worker status, throughput, HDR/resource updates |
| `agents.live` | Planner/worker reasoning status and live progress |
| `paths.execution` | Stage and run-path transitions |
| `feed.global` | Global feed and cross-cutting notifications |

The broker keeps a ring buffer (capacity 1000) so late subscribers can catch recent events. The Cockpit connects over `/ws/live`; chat sessions use `/ws/chat/{id}`.

## Verification and Teardown

- **Pre-flight fingerprint:** captures the target/project state before mutations.
- **Mutation ledger & rollback:** records expected changes and provides recovery actions.
- **Teardown lifecycle:** stops runners, collects final telemetry, runs post-teardown audit, and emits reports.
- **Deterministic verifier:** evaluates assertions into finding classifications; an LLM may summarize but does not replace raw evidence.
- **Reports:** Markdown reports, scorecards, and run diffs highlight regressions and unresolved risk.

## Deployment Modes

- **Local mode:** targets loopback services; bootstrap script generation, local `/proc` and Docker monitoring.
- **Remote mode:** targets restricted to explicit `allowed_ips`; read-only SSH monitoring; dual-mode safety keeps accidental external probing out of the default path.

## Extension Guide

- **New workload runner:** implement in the Go data plane, register in the runner dispatch, emit HDR/event telemetry, and add contract/validation coverage.
- **New planner:** extend the stage pipeline and compile to the same validated `RunPlan` schema; keep all traffic execution in Go.
- **New guardrail:** enforce in both plan validation and the Go boundary where applicable; add negative tests.
- **New report view:** consume stored evidence/events; never bypass secret redaction.

## Related Reading

- [ADR-001: Control vs data plane](../05_adrs/ADR-001-control-vs-data-plane.md)
- [ADR-005: Dual-mode local/remote](../05_adrs/ADR-005-dual-mode-local-remote.md)
- [Showcase plate: SystemDestructor engine](../../showcase/diagrams/02_systemdestructor_engine.svg)
- [Sanitized interfaces](../04_contracts/sanitized-interfaces.md)
