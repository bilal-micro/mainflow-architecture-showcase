# How I Work — The MainFlow Engineering Loop

MainFlow is how I turn an ambiguous engineering request into a verified, reviewable change without giving an AI agent uncontrolled access to my workstation or repositories. It is a **human-in-the-loop control plane**: agents plan, search, edit, and analyze, while deterministic tools enforce boundaries and produce evidence.

## The Seven Stages

| Stage | System | What happens | Explicit gate |
| :--- | :--- | :--- | :--- |
| 1 · Problem intake | Developer | Clarify constraints, acceptance criteria, repo state, and risk | Human defines "done" |
| 2 · Cartography | Planner / Searcher MCP (`:8001`) | Semantic search, symbol search, call/import graph discovery | Read-only queries only |
| 3 · Plan | Orchestrator Studio (`:8080`) | Scoped `Plan` turn with provider/model role preset | Tool consent per turn |
| 4 · Edit | Orchestrator Studio | Minimal diff in approved files; tests and lint stay green | Scoped file surface |
| 5 · Verify | SystemDestructor (`:8766` Hub, Go engine) | Compile `RunPlan`, run load/race/security suites, collect HDR evidence | Approval before execution; bootstrap confirmation |
| 6 · Commit & CI | Gitter MCP (`:8002`) | Atomic commit/push, CI status and failed-step logs, WIP rescue | Push/publish approval; mutations opt-in |
| 7 · Sync & release | Orchestrator + R2 + Notion | Versioned snapshots, tombstone merge, scoped progress sync | Human review, merge, release |

The loop repeats after a release, a failed verification run, or a rollback. The goal is not "autonomous coding"; it is **fast, observable engineering with low blast radius**.

## Role Model

Orchestrator Studio treats the agent turn as a scoped operation rather than a blank chat:

| Role | Intent | Typical tools | Exit condition |
| :--- | :--- | :--- | :--- |
| **Plan** | Understand the system, choose a slice, write an atomic TODO plan | Planner search, symbol relations, read-only Git status | A reviewable plan with explicit files and verification steps |
| **Edit** | Make a bounded change | Scoped file edits, tests, lint | Minimal diff, tests passing, unrelated code untouched |
| **Review** | Audit a plan or change for risk and drift | Read-only diffs, Git history, CI logs, semantic search | Findings and explicit residual risk |

The active role travels with the turn, so provider/model defaults and tool permissions can be resolved consistently. The composer shows the role; the backend enforces the tool consent gate.

## A Typical Turn, End to End

```mermaid
sequenceDiagram
  actor Dev as Developer
  participant UI as Orchestrator Studio
  participant API as FastAPI routes
  participant RM as Run manager
  participant Gate as MCP permission gate
  participant PL as Planner MCP
  participant PR as Provider adapter
  participant ST as SQLite stores
  participant IPC as 3-worker IPC

  Dev->>UI: Ask a scoped question with role=Plan
  UI->>API: Send chat turn
  API->>RM: Start scoped run
  RM->>Gate: Request per-turn tool consent
  Gate-->>RM: Approved tools (Planner search, Git status)
  RM->>PR: Stream provider request
  PR->>Gate: Tool call: search_code_semantics
  Gate->>PL: Forward allowed call
  PL-->>PR: Grounded symbols and callers/callees
  PR-->>RM: Stream tokens and tool results
  RM->>ST: Persist messages, usage, and trace
  RM->>IPC: Broadcast run events
  IPC-->>UI: Deliver stream on any worker
  RM-->>Dev: Plan grounded in verified paths
```

### Why the tool gate matters

The MCP permission gate is deliberately explicit. A turn gets the tools it was granted; an agent cannot silently widen its own capability surface mid-turn. Planner indexing and R2 synchronization are additionally manual-only: the MCP refuses autonomous agent invocation of destructive or expensive operations even when the tool is listed. Gitter registers mutation tools only when the server is launched with `READ_ONLY_MCP=false`.

## What Happens When Things Go Wrong

- **Search returns weak or no evidence:** the plan stage stops and asks for scope clarification rather than guessing file paths.
- **Provider stream fails or times out:** the run fails visibly, the partial transcript is persisted, and the developer can retry with another provider or role preset.
- **An edit breaks tests or lint:** the edit is corrected or reverted before commit; no automatic history rewrite.
- **Verification exposes a defect:** the `RunPlan` and evidence stay attached to the run; the loop returns to Plan with an evidence-backed finding.
- **Git push is rejected or upstream is unpublished:** Gitter's commit decision tree returns a clear status instead of forcing a push; publish remains explicit.
- **CI fails:** failure logs are fetched by run ID; the loop returns to Edit or Plan with the failing step visible.
- **Remote workspace is dirty during sync:** Gitter rescues the worktree to a timestamped `wip/<host>/<utc>` branch before fetch and fast-forward pull.

## Design Philosophy

1. **Human gates on irreversible actions.** Pushing, publishing, bootstrapping, destructive verification traffic, and remote sync are explicit opt-in moments.
2. **Deterministic execution for anything high-volume.** LLMs plan and summarize; the Go engine executes traffic and assertions.
3. **Local-first by default.** Services bind to loopback, state lives in SQLite WAL files, and remote sync is optional.
4. **Evidence over assertion.** Search results cite symbols and paths; verification produces histograms, fingerprints, and teardown audits.
5. **Small safe surfaces.** No shell in the Git runner, allowlisted monitoring commands, folder-scoped tool inputs, and secret redaction at the boundary.

## Continue Reading

- [System boundaries and port map](system-boundaries.md)
- [Security and guardrails](../03_flows/security-and-guardrails.md)
- [End-to-end lifecycle](../03_flows/end-to-end-lifecycle.md)
- [ADR-002: Manual-only MCP gates](../05_adrs/ADR-002-manual-only-mcp-gates.md)
- [ADR-005: Dual-mode local/remote](../05_adrs/ADR-005-dual-mode-local-remote.md)
