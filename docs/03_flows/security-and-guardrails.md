# Security and Guardrails — Defense in Depth

MainFlow assumes agents can make mistakes, prompts can be influenced by untrusted content, and network targets can be misconfigured. Controls are layered so no single failure grants broad access.

## Layered Controls

```mermaid
flowchart TB
  subgraph L1["Layer 1 · Human approval"]
    H1[Scoped task + role]
    H2[Per-turn tool consent]
    H3[Plan / push / publish / bootstrap sign-off]
  end
  subgraph L2["Layer 2 · MCP boundaries"]
    M1[Manual-only index and R2 tools]
    M2[Gitter read-only default]
    M3[Folder-scoped tool inputs]
  end
  subgraph L3["Layer 3 · Process isolation"]
    P1[No shell · exec allowlist git/gh]
    P2[Ref / path / NUL validation]
    P3[Timeouts + output caps]
  end
  subgraph L4["Layer 4 · Network guardrails"]
    N1[DNS-resolved IP allowlist]
    N2[Pinned dialer + redirect lock]
    N3[Protected-ID mutation guard]
    N4[Read-only SSH monitor]
  end
  subgraph L5["Layer 5 · Data hygiene"]
    D1[Secret redaction across events/reports]
    D2[.sdignore exclusions]
    D3[LLM prompt sanitization + token budgets]
    D4[No credentials in public showcase]
  end
  L1 --> L2 --> L3 --> L4 --> L5
```

## Control Matrix

| Risk | Control | Where enforced |
| :--- | :--- | :--- |
| Agent silently widens tool access | Explicit per-turn MCP permission gate | Orchestrator |
| Agent triggers expensive re-index or overwrites shared snapshot | Manual-only gates on `index_project`, `configure_r2_sync`, `push_vector_db`, `pull_vector_db` | Planner MCP |
| Remote slim server exposes heavy indexing | `MODE=server` blocks indexing/remap and forces CPU embeddings | Planner MCP |
| Agent mutates Git unexpectedly | Read-only default; 10 inspection tools always on; 6 mutations only when `READ_ONLY_MCP=false` | Gitter MCP |
| Command injection through arguments | No shell; argv passed directly; binary allowlist; NUL and flag checks | Gitter `SafeGitRunner` |
| Path traversal / symlink escape | Resolve and contain paths; reject `.git` access/escape; `.git` symlink check | Gitter validators |
| Interactive credential hang | `GIT_TERMINAL_PROMPT=0`; environment scrub | Gitter runner |
| Runaway subprocess | Per-command timeout with process kill | Gitter runner |
| SSRF / target misconfiguration | DNS-resolve and allowlist loopback + explicit `allowed_ips`; pin validated IP | SystemDestructor Go engine |
| Redirect-based bypass or downgrade | Redirect lock blocks host/port changes and HTTPS→HTTP | SystemDestructor Go engine |
| Accidental mutation of protected records | Protected-ID guard rejects mutating methods on configured IDs | SystemDestructor Go engine |
| Destructive remote monitoring | Read-only SSH command allowlist + shell metacharacter rejection | SystemDestructor monitor |
| Autonomous verification traffic | Explicit approval gate; generated bootstrap requires human confirmation | SystemDestructor Hub/CLI |
| Secret leakage in prompts, events, reports | Redaction registry, `.sdignore`, outbound prompt sanitization, hard token budgets | SystemDestructor + Orchestrator |
| Accidental deletion resurrection during sync | Tombstone merge for repos, ToDos, and SQLite state | Orchestrator sync |
| R2 snapshot corruption | SHA-256, zstd verification, SQLite `integrity_check`, atomic replace | Planner sync |

## MCP Tool Gating Summary

| Service | Default exposure | Extra gate |
| :--- | :--- | :--- |
| Planner search / relations | Allowed | Read-only |
| Planner `remap_files` | Allowed except `MODE=server` | Not manual-gated |
| Planner `index_project` | Allowed in local modes | Manual-only |
| Planner R2 configure/push/pull | Allowed | Manual-only |
| Planner `check_vector_db_version` | Allowed | Read-only |
| Gitter read-only tools (10) | Always on | Read-only annotations |
| Gitter mutation/sync tools (6) | Off | Opt-in via `READ_ONLY_MCP=false` |
| Orchestrator `ssh_controller` | Off unless configured | Optional companion |

## Network and Target Guardrails

- **Loopback by default:** local services bind to `127.0.0.1`; exposure requires explicit configuration.
- **Optional mTLS:** Planner and Gitter can sit behind a reverse proxy with client certificate auth for non-local access.
- **Verification allowlist:** SystemDestructor resolves target DNS and rejects addresses other than loopback or configured `allowed_ips`; the dialer pins the validated address.
- **Redirect policy:** a redirect cannot silently move the request to another host/port or downgrade TLS.
- **Protected IDs:** configured IDs are protected from `PUT`, `PATCH`, and `DELETE` mutations in path, query, or JSON body.
- **Read-only SSH monitor:** only allowlisted read commands; no arbitrary shell.

## Secret and Prompt-Injection Hygiene

- `.sdignore` excludes sensitive files from filesystem/HTTP context providers.
- A redaction registry scrubs secrets from API responses, event streams, reports, and runtime telemetry.
- Untrusted tool responses are wrapped before entering prompt context; outbound LLM requests are sanitized and token-budgeted.
- Notion repo sync runs extraction with MCP disabled, then performs deterministic writes to the bound page.
- Public repository hygiene: this showcase contains no `.env`, no databases, no credentials, no private paths, and no real account/page/bucket IDs.

## Human-in-the-Loop Gates

The following actions are intentionally **not autonomous**:

1. Approving a plan before editing.
2. Granting MCP tools to a turn.
3. Confirming destructive Git operations (`reset --hard`, revert).
4. Committing/pushing/publishing branches or repositories.
5. Running verification traffic and confirming bootstrap/healthchecks.
6. Triggering Planner index/remap or R2 push/pull.
7. Publishing content to Notion or pushing R2 snapshots.
8. Approving compiled chat plans in SystemDestructor.

## Known Boundaries and Residual Risk

- **Trusted repository paths:** Gitter accepts any directory accessible to the process whose `.git` entry does not escape. Container mount boundaries and OS permissions are the isolation layer.
- **Unauthenticated health endpoints:** `/health` is intentionally unauthenticated for liveness checks; mTLS/reverse proxy is the outer protection if exposed.
- **Manual gate is a protocol guard, not cryptographic auth:** it prevents autonomous agent invocation, but a human operator with direct access can still run the tool.
- **LLM output is untrusted input:** plans, edits, and summaries are validated and gated, but code review remains necessary.
- **Optional integrations expand the trust surface:** R2, Notion, and SSH control remain opt-in and should be configured with least-privilege credentials.

## Related Reading

- [System boundaries](../01_overview/system-boundaries.md)
- [Gitter pillar](../02_pillars/gitter-git-ci-mcp.md)
- [SystemDestructor pillar](../02_pillars/systemdestructor-verification.md)
- [ADR-002: Manual-only MCP gates](../05_adrs/ADR-002-manual-only-mcp-gates.md)
- [ADR-003: Read-only default Git](../05_adrs/ADR-003-read-only-default-git.md)
- [ADR-005: Dual-mode local/remote](../05_adrs/ADR-005-dual-mode-local-remote.md)
