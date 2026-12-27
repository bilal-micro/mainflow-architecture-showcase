# ADR-003 · Read-Only Default Git & SafeGitRunner

- **Status:** Accepted
- **Date:** 2026-12-27
- **Deciders:** MainFlow architecture
- **Scope:** Gitter MCP

## Context

Git is one of the easiest places for an AI agent to cause irreversible or surprising damage: unstaged work can be discarded, history can be reset, branches can be pushed, and commands can be abused for shell/flag/path injection.

At the same time, agents and humans need fast, structured Git and CI inspection. Running an unrestricted shell command for every check is both unsafe and fragile.

## Decision

Make Gitter **stateless, read-only by default, and shell-free**:

### Read-only default

- Always register 10 inspection tools (`git_status`, `git_diff`, `git_changed_files`, `git_log`, `git_show_commit`, `git_commit_diff`, `git_file_timeline`, `git_blame_range`, `get_ci_status`, `get_ci_failure_logs`).
- Register the 6 mutation/sync tools only when `READ_ONLY_MCP=false`.

### SafeGitRunner execution sandbox

- Use `asyncio.create_subprocess_exec`; never invoke a shell.
- Allowlist only `git` and `gh`; reject absolute paths and other binaries.
- Validate refs, file paths, repo paths, and arguments:
  - reject NUL bytes and flag-prefixed refs;
  - reject absolute or escaping file paths and `.git` metadata access;
  - require a repository directory with a non-escaping `.git` entry;
  - use `git`/`gh` argument arrays so shell metacharacters are literal.
- Scrub the child environment and set `GIT_TERMINAL_PROMPT=0` to prevent interactive hangs.
- Apply a per-command timeout and kill the process on expiry.
- Bound large outputs such as commit patches and CI logs.

### Guarded Git workflows

- **Atomic commit/push decision tree:** `local_only`, `no_remote`, `branch_unpublished`, or successful push. Publishing an unpublished branch requires an explicit publish path.
- **Workspace sync with WIP rescue:** dirty worktrees are committed to a timestamped `wip/<host>/<utc>` branch before fetch and fast-forward pull.
- **Structured diffs:** parse unified diffs into hunks with apply-ready patches; include untracked files only in unstaged diffs via `--no-index`.

## Alternatives Considered

| Alternative | Why rejected |
| :--- | :--- |
| Shell execution with string sanitization | Hard to make injection-proof; quoting and platform differences are error-prone |
| Always-on mutation tools | A single mistaken tool call can discard or push work |
| Separate read and write MCP servers | Extra infrastructure and deployment complexity without adding a real boundary |
| Let agents run Git through a general terminal | No structured validation, output caps, timeouts, or read-only default |

## Consequences

### Positive

- Agents get rich Git/CI inspection without mutation risk by default.
- Subprocess attack surface is small and centrally auditable.
- Push behavior is explicit and predictable; agents cannot accidentally publish branches.
- Dirty worktrees survive sync via rescue branches.
- Stateless design means no database or cache to corrupt.

### Negative / Trade-offs

- Enabling mutations requires an explicit restart with `READ_ONLY_MCP=false`.
- Several powerful operations (branch management, hunk apply, revert, publish) remain library-only and not remotely exposed.
- Gitter trusts repository paths supplied by the client within the process/container boundary; isolation depends on OS permissions and mounted volumes.
- Output caps mean very large diffs/logs require follow-up scoped requests.

## Related

- [Gitter pillar](../02_pillars/gitter-git-ci-mcp.md)
- [Security and guardrails](../03_flows/security-and-guardrails.md)
- [End-to-end lifecycle](../03_flows/end-to-end-lifecycle.md)
