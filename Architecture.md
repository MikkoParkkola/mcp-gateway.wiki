# Architecture

## System Diagram

```
                         ┌─────────────────────────────────────────────────┐
                         │              MCP Gateway (:39400)               │
                         │                                                 │
  AI Client              │  ┌──────────────┐    ┌───────────────────┐      │
  (Claude, Cursor, etc.) │  │  HTTP Router  │───>│    Meta-MCP       │      │
          |              │  │  (axum)       │    │  4 meta-tools:    │      │
          |              │  │               │    │  - list_servers   │      │
   POST /mcp             │  │  /mcp    ─────┼───>│  - list_tools    │      │
   ──────────────────────>  │  /mcp/{id}───┼──┐ │  - search_tools  │      │
          |              │  │  /health ─────┼─┐│ │  - invoke        │      │
   GET /mcp (SSE)        │  └──────────────┘ ││ └───────┬───────────┘      │
   ──────────────────────>                    ││         │                  │
          |              │  ┌─────────────┐  ││ ┌───────v───────────┐      │
          |              │  │  Streaming   │  ││ │  Backend Registry │      │
          <──────────────│──│  (SSE Mux)   │  ││ │  + Capability Sys │      │
   notifications         │  └─────────────┘  ││ └───────┬───────────┘      │
                         │                   ││         │                  │
                         │  ┌────────────────┘│ ┌───────v───────────┐      │
                         │  │  Health         │ │    Failsafes      │      │
                         │  │  Endpoint       │ │  ┌─────────────┐  │      │
                         │  └────────────────┘│ │  │Circuit Break│  │      │
                         │                    │ │  │Retry+Backoff│  │      │
                         │  ┌─────────────────┘ │  │Rate Limiter │  │      │
                         │  │  Direct Access    │  └─────────────┘  │      │
                         │  │  /mcp/{backend}   └───────┬───────────┘      │
                         │  └────────┬──────────────────┤                  │
                         │           │                  │                  │
                         │  ┌────────v──────────────────v──────────┐      │
                         │  │         Transport Layer              │      │
                         │  │  ┌─────────┐ ┌────────┐ ┌─────────┐ │      │
                         │  │  │  stdio  │ │  HTTP  │ │  SSE    │ │      │
                         │  │  │(spawn)  │ │(POST)  │ │(stream) │ │      │
                         │  │  └────┬────┘ └───┬────┘ └────┬────┘ │      │
                         │  └───────┼──────────┼───────────┼──────┘      │
                         │          │          │           │             │
                         │  ┌───────v──┐ ┌─────v────┐ ┌───v────────┐    │
                         │  │ Response │ │  OAuth   │ │  Secrets   │    │
                         │  │ Cache    │ │  Client  │ │ (Keychain) │    │
                         │  └──────────┘ └──────────┘ └────────────┘    │
                         └─────────────────────────────────────────────────┘
                                        |          |           |
                         ┌──────────────v──┐ ┌─────v────┐ ┌───v──────┐
                         │  MCP Server A   │ │ MCP Srv B│ │ REST API │
                         │  (stdio)        │ │ (HTTP)   │ │ (YAML)   │
                         └─────────────────┘ └──────────┘ └──────────┘
```

## Module Map

Source files live in `src/`. Each module is kept to 800 LOC or fewer.

| Module | Responsibility |
|--------|----------------|
| **gateway** | Core server: axum router, request handling, session management |
| **backend** | Backend lifecycle: spawn, connect, health tracking, tool caching |
| **transport** | Wire protocols: stdio subprocess I/O, HTTP client, SSE streaming |
| **protocol** | MCP JSON-RPC types, version negotiation (2024-10-07 through 2025-11-25) |
| **config** | YAML + env config loading via figment, `${VAR}` expansion |
| **capability** | REST-to-MCP bridge: load YAML definitions, execute HTTP calls, hot-reload |
| **cache** | Response cache with TTL eviction and per-capability overrides |
| **failsafe** | Circuit breaker, retry with exponential backoff, token-bucket rate limiter |
| **oauth** | OAuth 2.0 client: authorization code flow, token refresh, dynamic registration |
| **discovery** | Meta-MCP logic: list, search (ranked), invoke routing |
| **ranking** | Usage-weighted search ranking, frequency persistence |
| **registry** | Capability registry: install, search, list from local and remote sources |
| **secrets** | Keychain integration (macOS/Linux), env var resolution |
| **validator** | Input validation for tool arguments, agent-UX linting |
| **transform** | Response transforms: projection, redaction, renaming, formatting |
| **tunnel** | Tailscale and pipenet remote access tunnels |
| **session_sandbox** | Per-session resource limits and access control |
| **config_reload** | Config and capability hot-reload with diff patching |

## Data Flow

### Tool Discovery (Meta-MCP)

1. Client sends `gateway_search_tools` with a query (e.g. "weather")
2. Gateway iterates all backends, matching tools by name and description
3. Results are ranked by usage frequency (persisted in `~/.mcp-gateway/usage.json`)
4. Ranked matches returned with server, tool name, description, and input schema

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
| Meta-MCP default | ON | Core value prop: 97% token savings |
| Capability format | Custom YAML ("fulcrum") | Simpler than OpenAPI for single-endpoint definitions |
| Cache | In-memory HashMap | Local proxy -- no Redis needed; bounded by max_entries |
| Search ranking | Usage frequency | Simple, effective, persisted, no ML overhead |
