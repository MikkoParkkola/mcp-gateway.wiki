# Architecture

## System Diagram

```
                         ┌─────────────────────────────────────────────────┐
                         │              MCP Gateway (:39400)               │
                         │                                                 │
  AI Client              │  ┌──────────────┐    ┌───────────────────┐      │
  (Claude, Cursor, etc.) │  │  HTTP Router  │───>│    Meta-MCP       │      │
          |              │  │  (axum)       │    │  meta-tools       │      │
          |              │  │               │    │  + surfaced tools │      │
   POST /mcp             │  │  /mcp    ─────┼───>│  - list_servers   │      │
   ──────────────────────>  │  /mcp/{id}───┼──┐ │  - list_tools    │      │
          |              │  │  /health ─────┼─┐│ │  - search_tools  │      │
   stdin/stdout          │  │  /ui#costs ───┼┐││ │  - invoke        │      │
   ──────────────────────>  └──────────────┘│││ └───────┬───────────┘      │
          |              │                  │││         │                  │
          |              │  ┌─────────────┐ │││ ┌───────v───────────┐      │
          <──────────────│──│  Streaming   │ │││ │  Backend Registry │      │
   notifications         │  │  (SSE Mux)   │ │││ │  + Capability Sys │      │
                         │  └─────────────┘ │││ │  + Semantic Search │      │
                         │                  │││ └───────┬───────────┘      │
                         │  ┌───────────────┘││ ┌───────v───────────┐      │
                         │  │  Cost Gov +    ││ │    Failsafes      │      │
                         │  │  Dashboard     ││ │  ┌─────────────┐  │      │
                         │  └───────────────┘│ │  │Circuit Break│  │      │
                         │                   │ │  │Retry+Backoff│  │      │
                         │  ┌────────────────┘ │  │Rate Limiter │  │      │
                         │  │  Health          │  └─────────────┘  │      │
                         │  │  Endpoint        └───────┬───────────┘      │
                         │  └────────────────┐         │                  │
                         │                   │ ┌───────v───────────┐      │
                         │  ┌────────────────┘ │  Security Firewall│      │
                         │  │  Direct Access   │  Credential redact│      │
                         │  │  /mcp/{backend}  │  Injection detect │      │
                         │  └────────┬─────────┴───────┬───────────┘      │
                         │           │                  │                  │
                         │  ┌────────v──────────────────v──────────┐      │
                         │  │         Transport Layer              │      │
                         │  │  ┌───────┐ ┌──────┐ ┌─────┐ ┌────┐  │      │
                         │  │  │ stdio │ │ HTTP │ │ SSE │ │ WS │  │      │
                         │  │  │(spawn)│ │(POST)│ │(str)│ │    │  │      │
                         │  │  └───┬───┘ └──┬───┘ └──┬──┘ └─┬──┘  │      │
                         │  └──────┼────────┼────────┼──────┼─────┘      │
                         │         │        │        │      │            │
                         │  ┌──────v──┐ ┌───v────┐ ┌─v──────v───┐       │
                         │  │Response │ │ OAuth  │ │  Secrets   │       │
                         │  │ Cache   │ │ Client │ │ (Keychain) │       │
                         │  └─────────┘ └────────┘ └────────────┘       │
                         └─────────────────────────────────────────────────┘
                                       |          |           |
                        ┌──────────────v──┐ ┌─────v────┐ ┌───v──────┐
                        │  MCP Server A   │ │ MCP Srv B│ │ REST API │
                        │  (stdio)        │ │ (HTTP/WS)│ │ (YAML)   │
                        └─────────────────┘ └──────────┘ └──────────┘
```

## Module Map

Source files live in `src/`. Each module is kept to 800 LOC or fewer.

| Module | Responsibility |
|--------|----------------|
| **gateway** | Core server: axum router, request handling, session management |
| **backend** | Backend lifecycle: spawn, connect, health tracking, tool caching |
| **transport** | Wire protocols: stdio subprocess I/O, HTTP client, SSE streaming, WebSocket |
| **protocol** | MCP JSON-RPC types, version negotiation (2024-11-05 through 2025-11-25); revision 2026-07-28 on the stateless `POST /mcp` path |
| **config** | YAML + env config loading via figment, `${VAR}` expansion |
| **capability** | REST-to-MCP bridge: load YAML definitions, execute HTTP calls, hot-reload |
| **cache** | Response cache with TTL eviction and per-capability overrides |
| **failsafe** | Circuit breaker, retry with exponential backoff, token-bucket rate limiter |
| **oauth** | OAuth 2.0 client: authorization code flow, token refresh, dynamic registration, per-user isolation (fail-closed default, v3.0.0+, [ADR-008](https://github.com/MikkoParkkola/mcp-gateway/blob/main/docs/adr/ADR-008-multi-user-oauth-isolation.md)) |
| **discovery** | Meta-MCP logic: list, search (ranked), invoke routing |
| **ranking** | Usage-weighted search ranking, frequency persistence |
| **registry** | Capability registry: install, search, list from local and remote sources |
| **secrets** | Keychain integration (macOS/Linux), env var resolution |
| **validator** | Input validation for tool arguments, agent-UX linting |
| **transform** | Response transforms: projection, redaction, renaming, formatting |
| **tunnel** | Tailscale and pipenet remote access tunnels |
| **session_sandbox** | Per-session resource limits and access control |
| **config_reload** | Config and capability hot-reload with diff patching |
| **firewall** | Security firewall: credential redaction, prompt injection detection, shell/SQL/path traversal scanning |
| **cost_governance** | Per-tool, per-key, daily budgets with alert thresholds (log/notify/block) |
| **surfacing** | Intelligent tool surfacing: static pinning and dynamic promotion |
| **tool_profiles** | Usage analytics per tool: latency histograms, error categorization, trends |
| **semantic_search** | TF-IDF ranked search with relevance feedback learning |
| **webhook** | Inbound webhook receiver: HMAC validation, payload transformation, MCP notification broadcast |

## Data Flow

### Tool Discovery (Meta-MCP)

1. Client sends `gateway_search_tools` with a query (e.g. "weather")
2. Gateway runs TF-IDF semantic search across all tool names and descriptions (with synonym expansion across 20 synonym groups)
3. Results are ranked by relevance and usage frequency (persisted in `~/.mcp-gateway/usage.json`)
4. Ranked matches returned with server, tool name, description, and input schema
5. If the query contains a typo, Levenshtein-based "Did You Mean?" suggestions are returned

### Tool Invocation

1. Client sends `gateway_invoke` specifying server, tool, and arguments
2. Gateway resolves the backend from the registry
3. **Cache check**: if a cached response exists, return it immediately
4. **Failsafe pipeline**: circuit breaker check, retry with backoff, rate limiter
5. **Transport**: route to the backend via stdio / HTTP / SSE
6. Response cached, invocation stats recorded, result returned to client

### Capability Execution (REST APIs)

1. Invocation targets a capability backend (e.g. "fulcrum")
2. The YAML definition is loaded and an HTTP request is built (URL, params, auth)
3. Secrets are resolved from `{env.VAR}` or `{keychain.name}`
4. HTTP request is sent, response optionally extracted via `response_path`
5. Transform chain applied (project, redact, rename) before returning

## Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Language | Rust | Sub-10ms startup, <2ms routing, zero-cost abstractions |
| HTTP framework | axum | Tokio-native, tower middleware, streaming support |
| Config format | YAML + figment | Human-readable, env override, dotenv loading |
| Default port | 39400 | Above ephemeral range, unlikely to conflict |
| Meta-MCP default | ON | Core value prop: ~89% token savings |
| Capability format | Custom YAML ("fulcrum") | Simpler than OpenAPI for single-endpoint definitions |
| Cache | In-memory HashMap | Local proxy -- no Redis needed; bounded by max_entries |
| Search ranking | TF-IDF + usage frequency | Semantic relevance with usage weighting, no ML overhead |
| Tool surfacing | Static pin + dynamic promotion | High-value tools in `tools/list` directly; auto-surfacing after successful invoke |
| Security | Layered (firewall + sandbox + auth) | Defense in depth: credential redaction, injection detection, per-session limits |
