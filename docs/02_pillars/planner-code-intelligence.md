# Planner — Codebase Intelligence & Semantic Search MCP

**Role in MainFlow:** the grounding layer. Planner parses repositories into AST-aware symbols and vector embeddings, then serves semantic search, hybrid symbol search, and call/import relations to agents.

- **Default bind:** `127.0.0.1:8001`
- **MCP transports:** Streamable HTTP `/mcp`, SSE `/sse` + `/messages/`
- **HTTP admin:** `GET /health`, token-protected `POST /admin/index` and `POST /admin/reload`
- **Storage:** versioned SQLite WAL databases with NumPy FP32 embedding blobs
- **Embedding runtime:** **Ollama only** (via `/api/embed`); ONNX/FastEmbed was removed
- **Default embedding model:** `unclemusclez/jina-embeddings-v2-base-code`
- **Vector shape:** 768-dim FP32, L2-normalized; batch size 64 default

## Core Capabilities

1. **Multi-language Tree-sitter parsing** for Python, JavaScript, TypeScript, TSX, PHP (including Blade), Go, Java, and Dart (dedicated Dart extractor).
2. **Symbol and edge extraction** — components and `calls` / `imports` edges with scoped resolution.
3. **Ollama embeddings** — description embeddings for semantic code search and name embeddings for symbol retrieval.
4. **Hybrid search** — cosine similarity over normalized matrices plus RapidFuzz `WRatio` name matching, with query keyword splitting.
5. **Relation queries** — callers, callees, and imports by symbol ID or name.
6. **Incremental remap** — re-parse and re-embed only selected files, then checkpoint and republish the versioned database.
7. **Manual-only Cloudflare R2 sync** — push/pull versioned `.sqlite3.zst` snapshots with SHA-256 and integrity verification.

## Runtime Modes

| Mode | Purpose | Index / remap | Embedding device | Typical environment |
| :--- | :--- | :--- | :--- | :--- |
| `hybrid` | Local all-in-one: index, serve, sync | Enabled | `auto`, `gpu`, or `cpu` | Developer workstation |
| `indexer` | Heavy local indexing workflow | Enabled | `auto`, `gpu`, or `cpu` | Batch / local CLI |
| `server` | Slim remote MCP server | `index_project` and `remap_files` blocked | `auto` resolves to CPU | Container / VPS behind mTLS proxy |

The configuration defaults are safety-oriented: manual indexing and manual R2 sync are enabled by default.

## Indexing and Search Pipeline

```mermaid
flowchart TB
  CLI[CLI indexer or manual admin/index] --> PARSE[Tree-sitter parse per file]
  PARSE --> EDGES[Resolve scoped call/import edges]
  EDGES --> DESC[Embed component descriptions via Ollama]
  DESC --> NAME[Embed component names via Ollama]
  NAME --> DB[(Versioned SQLite WAL<br/>components · edges · sync_meta)]
  DB --> CACHE[MatrixLRUCache + store cache]
  DB --> REL[Relation lookups: callers / callees / imports]
  CACHE --> SEM[Semantic search: cosine over embeddings]
  CACHE --> HYB[Hybrid search: cosine + WRatio]
  REL --> OUT[Formatted grounded results]
  SEM --> OUT
  HYB --> OUT
  DB -. manual-only push .-> R2[(R2 versioned snapshot)]
  R2 -. manual-only pull .-> DB
```

### Storage shape

- **`components`** — ID, symbol name, path, symbol type, class name, line span, file hash, description, document, name embedding, description embedding, timestamps.
- **`edges`** — source/target IDs, target name, edge type (`calls` / `imports`), target file hint.
- **`sync_meta`** — indexed commit, embedding model and dimension, build/remap timestamps, version timestamp.

Databases use a timestamped filename convention and keep WAL/SHM sidecars. R2 pulls write a sync-state sidecar so version comparison does not require downloading the database.

### Caching

- **Matrix cache:** per-project normalized vector matrices keyed by database path and column; bounded by a configurable project capacity (default 2).
- **Store cache:** an ordered cache of open SQLite stores, also bounded.
- **Effect:** repeated semantic/hybrid queries avoid re-reading and re-normalizing large matrices while keeping memory predictable.

## MCP Tool Surface

| Tool | Purpose | Server-mode behavior | Manual-only gate |
| :--- | :--- | :--- | :--- |
| `search_code_semantics` | Semantic search over description embeddings | Allowed | No |
| `search_symbols` | Hybrid lexical + name-embedding symbol search | Allowed | No |
| `get_symbol_relations` | Callers, callees, and imports for a symbol | Allowed | No |
| `remap_files` | Incremental re-parse/re-embed of selected files | Blocked in `MODE=server` | No |
| `index_project` | Full repository indexing | Blocked in `MODE=server` | **Yes** |
| `configure_r2_sync` | Update and persist R2 connection settings | Allowed | **Yes** |
| `push_vector_db` | Checkpoint, zstd-compress, upload, prune remote versions | Allowed | **Yes** |
| `pull_vector_db` | Download and verify the latest remote snapshot | Allowed | **Yes** |
| `check_vector_db_version` | Compare local vs R2 snapshot timestamps | Allowed | No (read-only) |

**Manual-only gate behavior:** tools marked manual-only refuse autonomous AI-agent invocation unless the call is explicitly tagged as manual. This prevents an agent from re-indexing a huge repository or overwriting a shared snapshot on impulse.

## R2 Push and Pull Protocol

### Push

1. Verify manual gate, configuration, and absence of an active indexing lock for the project.
2. Evict cached stores and checkpoint the SQLite WAL.
3. Compute SHA-256 and compress with zstd (level 3).
4. Upload to a versioned object key: `<project>/vectordb_<timestamp>.sqlite3.zst`.
5. Prune older remote versions beyond the retained window.
6. Optionally trigger a configured reload hook.

### Pull

1. List remote versions and inspect the newest object metadata against local sync state.
2. Skip if already current (unless forced).
3. Download and decompress; verify SHA-256.
4. Run SQLite `integrity_check`.
5. Remove stale WAL/SHM sidecars and atomically replace the local database.
6. Write sync state and prune old local versions.

Version comparison classifies the relationship as `local`, `r2`, `in_sync`, `neither`, or `unknown`.

## Deployment Posture

- Container image is based on Python 3.12-slim with a modest memory/CPU cap.
- Docker Compose binds the port to loopback.
- Optional Caddy reverse proxy supports mTLS client authentication and SSE flushing.
- Server-only requirement files avoid heavy indexing dependencies.
- Default embedding device in `server` mode is CPU when left on `auto`.

## Extension Guide

- **New language:** add the Tree-sitter grammar dependency, extension mapping, parser logic (or a dedicated extractor), and parser tests.
- **New MCP tool:** register it with the MCP server; check mode restrictions and apply the manual-only gate to any expensive or state-changing operation.
- **New storage/search behavior:** keep it inside the SQLite store layer so the MCP server remains an orchestration/formatting layer.

## Related Reading

- [ADR-002: Manual-only MCP gates](../05_adrs/ADR-002-manual-only-mcp-gates.md)
- [Sanitized interfaces](../04_contracts/sanitized-interfaces.md)
- [Data and state topology](../03_flows/data-and-state-topology.md)
