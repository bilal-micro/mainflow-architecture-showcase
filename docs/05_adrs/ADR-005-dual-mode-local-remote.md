# ADR-005 · Dual-Mode Local/Remote Execution & Human Bootstrap

- **Status:** Accepted
- **Date:** 2026-12-27
- **Deciders:** MainFlow architecture
- **Scope:** SystemDestructor and verification safety model

## Context

Verification can target a local development stack (fast, disposable, loopback) or a remote environment (needs monitoring and stricter network boundaries). Automatically generating and executing setup/bootstrap scripts or allowing arbitrary target URLs creates real risk:

- a misconfigured target could receive destructive traffic;
- automatic bootstrap could mutate a developer's environment without consent;
- remote monitoring with broad SSH access is dangerous;
- unrestricted URL targeting enables SSRF and accidental probing of production.

## Decision

Support explicit **local** and **remote** modes with human-in-the-loop safety:

1. **Local mode:** targets loopback services. The Hub may generate a bootstrap script (`sd_bootstrap_local.sh`), but **does not auto-execute it**. Execution waits for explicit human confirmation and a healthcheck.
2. **Remote mode:** targets are restricted to an explicit `allowed_ips` allowlist. Monitoring uses a **read-only SSH monitor** with an allowlisted command set (`/proc`, `docker stats`, `docker inspect`) and shell-metacharacter rejection.
3. **Network guardrails in the Go data plane:**
   - resolve target DNS and reject any IP other than loopback or explicit `allowed_ips`;
   - pin the validated IP in the dialer;
   - block redirects that change host/port or downgrade HTTPS to HTTP;
   - reject mutating methods on protected IDs.
4. **Approval gates:** compiled chat plans and verification runs require explicit approval; bootstrap confirmation is separate from plan approval.
5. **Teardown discipline:** capture a pre-flight fingerprint, maintain a mutation ledger with rollback actions, and run a post-teardown audit.

## Alternatives Considered

| Alternative | Why rejected |
| :--- | :--- |
| Auto-execute generated bootstrap scripts | Convenient but too risky; mutates the host without human awareness |
| Allow arbitrary target URLs | SSRF, accidental production probing, and uncontrolled blast radius |
| Full SSH access for monitoring | Broad remote power for a read-only need; hard to audit safely |
| Cloud-only isolated target environment | Higher cost/setup and does not cover the developer's local stack |
| Rely on plan-level validation only | Network-layer bypasses (DNS rebinding, redirects) need enforcement at dial time |

## Consequences

### Positive

- Verification traffic cannot silently reach unapproved IPs.
- A local bootstrap step is transparent and confirmable; healthchecks gate traffic start.
- Remote monitoring stays read-only with a small, auditable command allowlist.
- Redirect and DNS-rebinding style bypasses are blocked at the pinned dialer.
- Every run has an evidence trail and cleanup audit.

### Negative / Trade-offs

- More manual steps up front: approval, bootstrap confirmation, remote allowlist configuration.
- Remote mode requires pre-configuring `allowed_ips`; dynamic targets need explicit updates.
- Read-only SSH monitoring is intentionally limited compared to a full shell.
- Guardrails must be duplicated conceptually at plan validation and in the Go engine, requiring contract tests.
- Local mode still relies on the operator trusting the generated bootstrap script before running it.

## Related

- [SystemDestructor pillar](../02_pillars/systemdestructor-verification.md)
- [Security and guardrails](../03_flows/security-and-guardrails.md)
- [System boundaries](../01_overview/system-boundaries.md)
- [ADR-001: Control vs data plane](ADR-001-control-vs-data-plane.md)
