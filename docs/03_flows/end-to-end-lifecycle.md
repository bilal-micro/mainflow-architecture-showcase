# End-to-End Lifecycle — Happy Path, Failure, Retry, and Rollback

This page traces a complete MainFlow iteration across all four pillars and documents what happens when a step fails. The invariant is simple: **no irreversible action happens without an explicit gate, and no failure is silently swallowed.**

## Happy Path

```mermaid
flowchart LR
  A["1 · Intake<br/>clarify scope + done"] --> B["2 · Planner cartography<br/>semantic + symbol + call graph"]
  B --> C{"Evidence sufficient?"}
  C -->|no| A
  C -->|yes| D["3 · Orchestrator /plan<br/>role preset + tool consent"]
  D --> E{"Plan approved?"}
  E -->|no| D
  E -->|yes| F["4 · Scoped Edit<br/>minimal diff + tests/lint"]
  F --> G["5 · SystemDestructor proof<br/>RunPlan approval + Go engine"]
  G --> H{"Verification passes?"}
  H -->|no| D
  H -->|yes| I["6 · Gitter commit + CI<br/>atomic commit/push + gh checks"]
  I --> J{"CI green?"}
  J -->|no| F
  J -->|yes| K["7 · Sync + release<br/>R2 merge · Notion progress · human merge"]
  K --> L["Human release / deploy"]

  classDef plan fill:#eef2ff,stroke:#4f46e5,color:#1e1b4b;
  classDef search fill:#e0f2fe,stroke:#0284c7,color:#082f49;
  classDef verify fill:#fef3c7,stroke:#d97706,color:#78350f;
  classDef git fill:#d1fae5,stroke:#059669,color:#064e3b;
  classDef gate fill:#ffe4e6,stroke:#be123c,color:#881337;
  class A,D,E,F plan;
  class B,C search;
  class G,H verify;
  class I,J,K git;
  class L gate;
```

### Step-by-step trace

1. **Intake (human).** Define the problem, acceptance criteria, constraints, and which repository is active. No agent turn starts until the goal is scoped.
2. **Cartography (Planner).** Query semantic search for behavior, hybrid symbol search for names, and relation lookup for callers/callees/imports. Results cite file paths and symbols; the plan is grounded in those results.
3. **Plan turn (Orchestrator).** Start a `Plan` turn with an explicit provider/model/level preset. The MCP gate grants only the tools needed for this turn. Output is an atomic TODO plan with file list and verification steps.
4. **Scoped Edit (Orchestrator).** Execute the plan in small slices. The diff surface is bounded; tests and lint run after each slice. Unrelated refactors are rejected in review.
5. **Verification (SystemDestructor).** Compile a structured `RunPlan` (target, workloads, safety profile, assertions). Approve it, confirm bootstrap/healthcheck when needed, and let the Go engine run deterministic traffic. Evidence includes HDR histograms, pre-flight fingerprint, findings, and teardown audit.
6. **Commit & CI (Gitter).** Stage intended files, commit, and push through the guarded decision tree. Inspect CI status; if a run fails, fetch failed-step logs for the exact run ID.
7. **Sync & release (Orchestrator + optional R2/Notion).** Debounced R2 state sync merges tombstones safely; Notion sync updates page-scoped plan/progress state when triggered. Human reviews and merges the final change.

## Failure, Retry, and Rollback Matrix

| Failure point | Detection | Recovery path | Rollback / safety net |
| :--- | :--- | :--- | :--- |
| Planner index missing or stale | Search returns no/weak matches; version check reports mismatch | Run manual index or incremental remap; pull newer snapshot from R2 if newer | Old versioned DB remains until atomic replace succeeds |
| Agent requests a disallowed/ungated tool | MCP permission gate denies or tool refuses manual-only call | Re-plan with the approved tool set or ask the human to run the manual action | No side effect occurred |
| Provider stream fails/timeouts | Run manager marks run failed; partial transcript persisted | Retry with same preset or switch provider/model | No repository mutation until an edit tool succeeds |
| Edit breaks tests/lint | Test runner / lint output | Fix or revert the slice; re-run | Unstaged changes can be discarded through Gitter or local Git; commit not created |
| Verification exposes defect | Deterministic verifier classification + findings | Loop back to Plan with evidence attached | Verification teardown audit runs; mutation ledger identifies rollback actions |
| Verification bootstrap/healthcheck fails | Human confirmation or healthcheck failure | Repair bootstrap/container gate, retry | No traffic starts until confirmation |
| CI run fails | `get_ci_status` shows failed conclusion; `get_ci_failure_logs` provides failing step | Fix on a follow-up commit or revert commit; re-run CI | Revert is explicit; no force push |
| Push denied / branch unpublished | Commit decision tree returns `branch_unpublished` or `no_remote` | Create/publish branch explicitly or commit locally (`local_only`) | Existing history is untouched |
| Sync sees dirty worktree | Gitter `sync_repo_workspace` detects dirty state | Worktree committed to timestamped `wip/<host>/<utc>` branch, then fetch + fast-forward pull | Dirty work is preserved, not discarded |
| R2 merge conflict with deleted entity | Tombstone merge detects deleted markers | Deletion-safe merge keeps tombstone; older snapshot cannot resurrect entity | Versioned snapshots remain available |
| Notion sync parse/write failure | Sync lock/response error | Re-run manual sync; deterministic writer is idempotent per page/container | Page-scoped writes only; extraction has MCP disabled |

## Failure Handling Sequence

```mermaid
sequenceDiagram
  actor Dev as Developer
  participant OS as Orchestrator
  participant PL as Planner
  participant SD as SystemDestructor
  participant GT as Gitter
  participant CI as GitHub Actions

  Dev->>OS: Start Edit turn
  OS->>PL: Grounding query
  PL-->>OS: Symbols + call graph
  OS->>OS: Apply scoped edit
  OS->>SD: Submit RunPlan for verification
  SD-->>OS: Finding + evidence
  OS-->>Dev: Verification failed — retry planning
  Dev->>OS: Approve revised plan
  OS->>OS: Apply corrected edit
  SD-->>OS: Verification passed + teardown audit
  OS->>GT: git_commit_and_push
  GT-->>OS: Commit + push status
  GT->>CI: CI runs
  CI-->>GT: Failed run
  GT-->>OS: CI failure logs
  OS-->>Dev: Show failing step
  Dev->>OS: Request revert slice
  OS->>GT: Scoped revert (explicit)
  GT-->>OS: New corrective commit
```

## Rollback Policy

1. **Before commit:** discard unstaged edits or restore selected files through explicit operations; staged work can be preserved while unstaged work is discarded.
2. **After commit:** revert with a new commit (file, commit-file, or full commit) rather than rewriting shared history.
3. **Hard reset:** available as an explicit, validated operation; never automatic.
4. **Verification side effects:** the mutation ledger and teardown executor recover from runs; the post-teardown audit verifies cleanup.
5. **Sync conflicts:** tombstones are authoritative for deletions; snapshots are immutable versions, so recovery is simply pulling/restoring an earlier version when appropriate.
6. **No autonomous force push, no autonomous publish, no autonomous index/R2 push from an AI agent.**

## Related Reading

- [Security and guardrails](security-and-guardrails.md)
- [Data and state topology](data-and-state-topology.md)
- [Showcase plate: end-to-end SDLC loop](../../showcase/diagrams/03_end_to_end_sdlc_loop.svg)
