# Gitter — Stateless Git & CI Orchestration MCP

**Role in MainFlow:** the repository and CI operator that is safe enough for agents to call. Gitter is **stateless**, **read-only by default**, and executes allowlisted `git` and `gh` subprocesses without a shell.

- **Default bind:** `127.0.0.1:8002`
- **Service / MCP name:** `git-orchestrator`
- **MCP transports:** Streamable HTTP `/mcp` (`stateless_http=True`), SSE `/sse` + `/messages/`
- **Health:** `GET /health` returns status, read-only flag, host, port, and endpoint list
- **Persistence:** none — no database, no session store, no cached repo state

## Tool Surface: 10 Read-Only + 6 Opt-In Mutations

### Always registered (read-only)

| Tool | Capability |
| :--- | :--- |
| `git_status` | Branch, HEAD, remotes, upstream, ahead/behind, staged/unstaged/untracked |
| `git_diff` | Unified diff, staged or working tree, optional file/path range, untracked patches |
| `git_changed_files` | De-duplicated changed file paths |
| `git_log` | Recent commits with SHA, author, date, subject; optional file filter |
| `git_show_commit` | Commit stat and patch (`git show`) |
| `git_commit_diff` | Structured commit metadata plus bounded patch bundle |
| `git_file_timeline` | Per-file commit history |
| `git_blame_range` | Line-range blame |
| `get_ci_status` | GitHub Actions workflow runs via `gh run list` |
| `get_ci_failure_logs` | Failed-step logs via `gh run view --log-failed`, bounded to N lines |

### Registered only when `READ_ONLY_MCP=false`

| Tool | Capability |
| :--- | :--- |
| `git_stage` | Stage all or selected paths |
| `git_checkout_unstaged` | Discard unstaged changes while preserving staged work |
| `git_commit_and_push` | Atomic commit plus guarded push decision tree |
| `git_refresh_gitignore` | Refresh ignore rules and index |
| `git_reset_hard` | Explicit hard reset to a validated SHA |
| `sync_repo_workspace` | Clone or fast-forward sync with dirty-worktree WIP rescue |

Additional library-only capabilities (branch management, hunk apply, unstage, single-file revert, publish repo/branch, structured diff bundles, fingerprints, trace helpers) are available to direct Python callers but not registered as MCP tools.

## Execution Sandbox: SafeGitRunner

```mermaid
flowchart LR
  IN[Tool request] --> VAL[Validate inputs]
  VAL -->|bad ref/path/flag| REJ[Error]
  VAL --> EXEC[create_subprocess_exec<br/>no shell]
  EXEC -->|binary not in git/gh| REJ
  EXEC --> ENV[Scrub env<br/>GIT_TERMINAL_PROMPT=0]
  ENV --> TIMEOUT[Timeout + kill]
  TIMEOUT --> RES[CommandResult]
  RES -->|non-zero| ERR[Contextual error]
  RES -->|zero| OUT[Structured result]
```

Security properties:

- **No shell:** arguments are passed directly to `asyncio.create_subprocess_exec`.
- **Binary allowlist:** only `git` and `gh`; absolute paths and other executables are rejected.
- **Argument hygiene:** rejects NUL bytes and non-string args; refs cannot start with `-` and must match a restricted character set.
- **Path containment:** repository paths must resolve to a directory containing a non-escaping `.git` entry; file paths cannot be absolute, traverse outside the repo, point at `.git`, or escape through symlinks.
- **Environment scrubbing:** disables interactive Git credential prompts; only injects a GitHub token when configured for `gh`.
- **Timeouts:** every command has a timeout; on expiry the process is killed and a synthetic result is returned.
- **Bounded outputs:** diff/commit patches and CI logs are truncated to documented caps.

> **Boundary note:** Gitter intentionally accepts any repository directory accessible to the process as long as its `.git` entry does not escape. In container deployments, the mounted repositories volume is the isolation boundary. Treat repo paths as trusted client input.

## Atomic Commit & Push Decision Tree

`git_commit_and_push` does not force a push. It evaluates the repository state and returns an explicit status:

```mermaid
flowchart TB
  A[Commit and push request] --> B{Staged changes?}
  B -->|no| E1[Return error: empty staging]
  B -->|yes| C[Create commit]
  C --> D{push=false?}
  D -->|yes| S1[local_only]
  D -->|no| F{Remote exists?}
  F -->|no| S2[no_remote]
  F -->|yes| G{Branch published upstream?}
  G -->|no| H{publish flag set?}
  H -->|no| S3[branch_unpublished]
  H -->|yes| P1[push -u origin branch]
  G -->|yes| P2[push]
  P1 --> OK[Return commit + push state]
  P2 --> OK
```

This prevents an agent from accidentally creating a new public branch or failing cryptically on an unpublished branch.

## Workspace Sync with WIP Rescue

`sync_repo_workspace` handles two cases:

1. **Missing repo + remote URL:** clone into the target path.
2. **Existing repo:** if the worktree is dirty, commit the dirty state to a timestamped rescue branch (`wip/<sanitized-host>/<utc-timestamp>`), return to the original branch, then fetch and attempt a fast-forward-only pull. Optional branch selection happens before pull.

**Why WIP rescue:** a human or agent may have uncommitted work in the repo. Sync must never destroy it or force a merge; parking it on a rescue branch keeps the primary branch fast-forwardable and recoverable.

## Structured Diffs and Traceability

- Unified diffs are parsed into structured entries with file status, sections, additions/deletions, hunks, and apply-ready patches.
- Untracked files are included in unstaged diffs via `--no-index`.
- Commit context includes metadata, bounded patch text, and added/removed line counts.
- A repository fingerprint combines HEAD, porcelain status, and dirty-file metadata for staleness detection.
- File timelines and blame support review turns that need to know *when* and *why* a line changed.

## Security and Operational Notes

- `READ_ONLY_MCP` is fixed at server construction time; both HTTP transports share the same tool set.
- `GET /health` is unauthenticated; optional Caddy mTLS is the outer authentication/transport layer for exposed deployments.
- Library-only operations include branch creation/checkout/delete, hunk apply, unstage, single-file revert, commit revert, and repository publishing. These are not remotely exposed by default.
- Non-zero subprocess exits raise contextual errors that preserve stderr/stdout detail.

## Extension Guide

- Add read-only operations and register them with the `readOnlyHint` annotation.
- Gate all mutation or sync tools behind `if not cfg.READ_ONLY_MCP`.
- Always route subprocess execution through the safe runner and reuse existing validators.
- Keep the server stateless: no new database or session cache unless an ADR changes the design.

## Related Reading

- [ADR-003: Read-only default Git & SafeGitRunner](../05_adrs/ADR-003-read-only-default-git.md)
- [Security and guardrails](../03_flows/security-and-guardrails.md)
- [Sanitized interfaces](../04_contracts/sanitized-interfaces.md)
