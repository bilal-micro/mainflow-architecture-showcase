# Sanitized Interfaces

> **Illustrative contracts only.** The payloads below are sanitized examples that show the shape and intent of MainFlow interfaces. They are not verbatim proprietary schemas, may omit internal fields, and use placeholder identifiers only.

## 1. MCP Tool Call Envelope

All MCP services use standard Model Context Protocol requests over Streamable HTTP (`/mcp`) or SSE (`/sse` + `/messages/`).

### Example: Planner semantic search

```json
{
  "tool": "search_code_semantics",
  "arguments": {
    "project": "example-project",
    "query": "retry backoff policy",
    "top_k": 5
  }
}
```

Illustrative result:

```json
{
  "project": "example-project",
  "query": "retry backoff policy",
  "results": [
    {
      "symbol": "RetryPolicy",
      "file": "src/retry.py",
      "lines": [12, 48],
      "score": 0.87,
      "summary": "Computes exponential backoff with bounded jitter"
    }
  ]
}
```

### Planner tool names

| Allowed by default | Manual-only | Server-mode restriction |
| :--- | :--- | :--- |
| `search_code_semantics` | `index_project` | `index_project`, `remap_files` blocked |
| `search_symbols` | `configure_r2_sync` | |
| `get_symbol_relations` | `push_vector_db` | |
| `check_vector_db_version` | `pull_vector_db` | |
| `remap_files` | | |

Manual-only tools reject autonomous agent calls unless explicitly tagged as manual by an operator.

### Example: Gitter read-only tool

```json
{
  "tool": "git_status",
  "arguments": {
    "repo_path": "example-repo"
  }
}
```

Illustrative status result:

```json
{
  "repo": "example-repo",
  "branch": "feature/example",
  "head_sha": "0000000000000000000000000000000000000000",
  "has_remote": true,
  "upstream": "origin/feature/example",
  "is_published": false,
  "ahead": 1,
  "behind": 0,
  "clean": false,
  "staged": ["src/retry.py"],
  "unstaged": [],
  "untracked": ["notes/todo.md"]
}
```

## 2. Gitter HTTP Contract

### `GET /health`

```json
{
  "status": "ok",
  "read_only": true,
  "host": "127.0.0.1",
  "port": 8002,
  "endpoints": ["/mcp", "/sse", "/messages/", "/health"]
}
```

`/health` is unauthenticated; optional Caddy mTLS protects exposed deployments at the transport layer.

### Atomic commit result

`git_commit_and_push` is available only when `READ_ONLY_MCP=false`. Its decision tree returns an explicit outcome. Illustrative result:

```json
{
  "repo": "example-repo",
  "commit_sha": "1111111111111111111111111111111111111111",
  "branch": "feature/example",
  "remote": "origin",
  "has_remote": true,
  "is_published": false,
  "pushed": false,
  "upstream_set": false,
  "reason": "branch_unpublished",
  "commit_message": "Harden retry backoff",
  "message": "Commit created locally; branch is not published and publish was not requested."
}
```

Illustrative outcome reasons: `local_only`, `no_remote`, `branch_unpublished`, `pushed`.

## 3. Planner Admin Endpoints

Protected endpoints require the configured admin header; the value is never published.

```http
POST /admin/index
X-Admin-Token: <redacted>
Content-Type: application/json

{
  "project": "example-project",
  "repo_path": "example-repo",
  "push": false,
  "device": "auto"
}
```

```http
POST /admin/reload
X-Admin-Token: <redacted>
Content-Type: application/json

{
  "project": "example-project"
}
```

| Status | Meaning |
| :--- | :--- |
| `200` | Operation accepted/completed |
| `400` | Invalid request or project state |
| `401` / `403` | Missing or invalid admin token |
| `404` | Unknown project or path |
| `409` | Conflict (for example, indexing already active) |

`GET /health` reports mode, manual flags, bind address/port, and cached project count.

## 4. Orchestrator Studio Turn Contract

Illustrative HTTP request for a scoped turn:

```http
POST /api/chats/{chat_id}/messages
Content-Type: application/json

{
  "role": "edit",
  "provider": "opencode",
  "model": "example-model",
  "message": "Implement the approved change in src/retry.py"
}
```

Illustrative streamed event kinds (sent over the response stream or WebSocket):

```json
{
  "type": "run.started",
  "run_id": "run_example_001",
  "role": "edit"
}
```

```json
{
  "type": "tool.call",
  "tool": "git_diff",
  "status": "approved"
}
```

```json
{
  "type": "usage",
  "input_tokens": 1200,
  "output_tokens": 340,
  "estimated": false
}
```

```json
{
  "type": "run.completed",
  "run_id": "run_example_001",
  "status": "ok"
}
```

Tool calls are permitted only when granted by the per-turn MCP permission gate. Any worker process can deliver events to a connected client via the shared IPC broadcast.

## 5. SystemDestructor Contracts

### `RunPlan` high-level shape

A compiled plan is validated and approved before the Go engine executes it. Illustrative minimal shape:

```json
{
  "schema": "run_plan.v1",
  "run_id": "run_example_001",
  "target": {
    "base_url": "http://127.0.0.1:8080",
    "mode": "local"
  },
  "workloads": [
    {
      "name": "http_load",
      "workers": 8,
      "duration_seconds": 30
    },
    {
      "name": "rbac_matrix",
      "roles": ["guest", "member", "admin"]
    }
  ],
  "safety": {
    "allowed_ips": ["127.0.0.1"],
    "protected_ids": ["protected-example-id"],
    "approval_required": true
  },
  "approval": {
    "approved": false
  }
}
```

Contract schemas cover run plans, entry profiles, blueprints, roles, config, event envelopes, pre-run fingerprints, and teardown reports.

### `EventEnvelope` channels

All live events share one envelope shape delivered through the Hub. Illustrative frames:

```json
{
  "schema": "event_envelope.v1",
  "channel": "workers.telemetry",
  "run_id": "run_example_001",
  "sequence": 42,
  "timestamp": "2026-01-01T00:00:00Z",
  "payload": {
    "worker": "http_load",
    "status": "running",
    "metrics": {
      "requests": 1000,
      "p95_ms": 84.2
    }
  }
}
```

```json
{
  "schema": "event_envelope.v1",
  "channel": "agents.live",
  "run_id": "run_example_001",
  "sequence": 43,
  "timestamp": "2026-01-01T00:00:01Z",
  "payload": {
    "agent": "AG2AccessPlanner",
    "state": "compiled",
    "summary": "RBAC matrix plan validated"
  }
}
```

| Channel | Purpose |
| :--- | :--- |
| `workers.telemetry` | Worker throughput, latency, resource and status samples |
| `agents.live` | Planner/worker live progress and reasoning status |
| `paths.execution` | Execution path and stage transitions |
| `feed.global` | Cross-cutting global feed/notifications |

### WebSocket endpoints

| Endpoint | Consumer | Purpose |
| :--- | :--- | :--- |
| `/ws/live` | Cockpit / CLI | Live run events and telemetry |
| `/ws/chat/{id}` | Chat UI | Interactive plan compilation session |

The broker retains a ring buffer of 1000 events per channel for late subscribers.

### Safety responses

| Situation | Expected behavior |
| :--- | :--- |
| Target IP not loopback or `allowed_ips` | Reject before dialing |
| Redirect changes host/port or downgrades HTTPS | Block request |
| Mutating method on protected ID | Reject request |
| Unapproved chat plan | Hold execution until explicit approval |
| Bootstrap not confirmed | Do not start local bootstrap/traffic |
| Disallowed SSH monitor command | Reject before execution |
| Secret detected in outbound/event/report content | Redact before emission |

## 6. Sanitization Rules Used Here

- Placeholder repository/project names only (`example-project`, `example-repo`).
- Placeholder IDs, runs, tokens, and timestamps only.
- Loopback example targets only (`127.0.0.1`).
- No real credentials, bucket names, account IDs, Notion page IDs, private host paths, or client data.
