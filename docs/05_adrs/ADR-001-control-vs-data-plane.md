# ADR-001 · Control Plane vs Data Plane

- **Status:** Accepted
- **Date:** 2026-12-27
- **Deciders:** MainFlow architecture
- **Scope:** SystemDestructor and the broader MainFlow workflow

## Context

SystemDestructor needs to answer whether a target is reliable, stable, and secure under pressure. That requires high-concurrency HTTP load, synchronized race bursts, WebSocket storms, RBAC matrices, and long cooldown ramps.

LLM agents are useful for understanding a codebase, proposing workloads, interpreting results, and writing explanations. They are a poor fit for executing high-volume traffic:

- Model calls introduce latency, cost, and non-determinism into the hot loop.
- Reproducibility suffers when every request is influenced by a prompt.
- Safety checks must be deterministic and impossible for a model to talk its way around.
- Throughput and memory behavior must be measured without the measurement harness becoming the bottleneck.

## Decision

Split execution into two planes:

1. **Control plane (Python):** projects, blueprints, planner agents (`AG1` data, `AG2` access, `AG3` concurrency), LLM gateway, chat plan compilation, approval gates, persistence, reporting, and teardown orchestration.
2. **Data plane (Go):** deterministic workload runners, guardrails, HDR telemetry, resource monitoring, and stop evaluation.

The control plane compiles a validated **`RunPlan` JSON** document. After explicit human approval, `EngineBridge` spawns the Go engine with the plan. **Zero AI runs in the traffic loop.**

## Alternatives Considered

| Alternative | Why rejected |
| :--- | :--- |
| All-Python execution engine | GIL/event-loop overhead and harder tail-latency control for high concurrency; weaker resource isolation from the control plane |
| LLM decides each request or step in the traffic loop | Non-deterministic, slow, expensive, and impossible to reproduce reliably |
| External SaaS load-testing service | Sends target details and telemetry off-host; weaker white-box integration and local allowlist control |
| Single process mixing control and data concerns | Couples planning failures to traffic execution and complicates safety enforcement |
| Shell-driven external tools | Adds injection surface and inconsistent contracts |

## Consequences

### Positive

- Verification runs are reproducible: same plan + same target state yields comparable evidence.
- Guardrails are enforced in one deterministic boundary (Go engine) in addition to plan validation.
- Reports can cite raw HDR histograms, fingerprints, and teardown audits rather than model narration.
- Control-plane iteration speed and data-plane performance can evolve independently.
- The contract between planes is a small, testable JSON boundary.

### Negative / Trade-offs

- Two languages and toolchains must be maintained.
- The `RunPlan` contract becomes a critical versioned interface requiring schema validation and contract tests.
- Adding a new workload requires Go implementation plus contract and safety coverage.
- Approval adds human latency before execution starts; this is intentional.

## Related

- [SystemDestructor pillar](../02_pillars/systemdestructor-verification.md)
- [Sanitized interfaces](../04_contracts/sanitized-interfaces.md)
- [ADR-005: Dual-mode local/remote](ADR-005-dual-mode-local-remote.md)
