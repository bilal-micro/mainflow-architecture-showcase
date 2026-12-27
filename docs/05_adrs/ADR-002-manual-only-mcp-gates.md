# ADR-002 · Manual-Only MCP Gates

- **Status:** Accepted
- **Date:** 2026-12-27
- **Deciders:** MainFlow architecture
- **Scope:** Planner / Searcher MCP and agent tool boundaries

## Context

Planner exposes powerful repository operations over MCP: full indexing, incremental remapping, R2 configuration, snapshot upload, and snapshot download. These operations can be expensive (long CPU/GPU embedding runs) or consequential (overwriting shared remote state, changing cloud credentials).

An AI agent connected over MCP might decide to re-index a large repository or push a snapshot as a side effect of a conversation. Prompt instructions alone are not a reliable boundary.

## Decision

Enforce **manual-only gating in the server**, not in the prompt:

- Default configuration enables manual indexing and manual R2 sync.
- `index_project`, `configure_r2_sync`, `push_vector_db`, and `pull_vector_db` refuse autonomous AI-agent invocation unless the call is explicitly tagged as manual.
- Read-only and interactive search tools—`search_code_semantics`, `search_symbols`, `get_symbol_relations`, `check_vector_db_version`—remain available.
- `remap_files` is not manual-gated, but is blocked in `MODE=server`, where heavy indexing is not allowed.
- Admin HTTP endpoints (`POST /admin/index`, `POST /admin/reload`) remain available to human operators with an admin token and constant-time token comparison.
- `MODE=server` blocks `index_project` and `remap_files` and resolves `EMBED_DEVICE=auto` to CPU for predictable container operation.

## Alternatives Considered

| Alternative | Why rejected |
| :--- | :--- |
| Rely on system prompt instructions | Agents can ignore, forget, or be prompted around instructions; no hard boundary |
| Disable expensive tools entirely | Removes the operator MCP path and forces shell/CLI access |
| Separate admin-only server for every operation | More deployment complexity for a local tool |
| Allow calls with rate limits only | A single accidental push/pull can still overwrite or evict state |
| Trust model tool annotations alone | Annotations are metadata; the server must enforce behavior |

## Consequences

### Positive

- Autonomously connected agents cannot trigger expensive or destructive Planner operations.
- Operators retain an explicit path through manual tagging or authenticated admin endpoints.
- Blast radius of a confused agent is limited to search and read-only version checks.
- Slim VPS deployments can safely expose only search while blocking indexing at the mode level.

### Negative / Trade-offs

- Some agent-driven workflows require a human step before indexing or sync.
- The manual-gate behavior must be covered by tests and documented for MCP clients.
- Two operator interfaces exist: manual MCP calls and admin HTTP endpoints; both must stay consistent.
- `remap_files` is a narrower write path without the same gate, relying on mode restrictions and host access boundaries.

## Related

- [Planner / Codebase Intelligence](../02_pillars/planner-code-intelligence.md)
- [Security and guardrails](../03_flows/security-and-guardrails.md)
- [ADR-004: SQLite WAL and versioned R2 snapshots](ADR-004-sqlite-wal-ipc-and-r2.md)
