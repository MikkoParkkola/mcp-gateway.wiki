# Configuration

Configuration is loaded from three sources. Later sources override earlier ones:

1. **YAML config file** (`--config` or `MCP_GATEWAY_CONFIG` env var)
2. **Environment variables** (`MCP_GATEWAY_` prefix, `__` for nesting)
3. **CLI flags** (`--port`, `--host`, `--no-meta-mcp`)

Config values support `${VAR}` and `${VAR:-default}` expansion. Use `env_files:` to load `.env` files automatically.

## Server

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `host` | string | `127.0.0.1` | Bind address |
| `port` | u16 | `39400` | Listen port |
| `request_timeout` | duration | `30s` | Request timeout |
| `shutdown_timeout` | duration | `30s` | Graceful shutdown timeout |

## Meta-MCP

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Enable Meta-MCP mode (4 discovery tools) |
| `cache_tools` | bool | `true` | Cache tool lists from backends |
| `cache_ttl` | duration | `5m` | Tool cache TTL |

## Failsafe

### Circuit Breaker

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Enable circuit breaker |
| `failure_threshold` | u32 | `5` | Consecutive failures before opening |
| `success_threshold` | u32 | `3` | Successes needed to close from half-open |
| `reset_timeout` | duration | `30s` | Time in open state before testing recovery |

### Retry

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Enable retries |
| `max_attempts` | u32 | `3` | Max retry attempts |
| `initial_backoff` | duration | `100ms` | Initial backoff duration |
| `max_backoff` | duration | `10s` | Max backoff duration |

### Rate Limit

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Enable rate limiting |
| `requests_per_second` | u32 | `100` | Requests per second per backend |
| `burst_size` | u32 | `50` | Burst allowance |

## Backend

Each backend entry requires either `command` (stdio) or `http_url` (HTTP/SSE).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `command` | string | * | Stdio command to spawn |
| `http_url` | string | * | HTTP or SSE endpoint URL |
| `description` | string | No | Human-readable description |
| `enabled` | bool | No | Default: true |
| `timeout` | duration | No | Per-backend request timeout |
| `idle_timeout` | duration | No | Idle hibernation delay |
| `env` | map | No | Environment variables for stdio backends |
| `headers` | map | No | HTTP headers for HTTP/SSE backends |
| `cwd` | string | No | Working directory for stdio backends |

*One of `command` or `http_url` is required per backend.

## Authentication

```yaml
auth:
  enabled: true
  bearer_token: "auto"        # "auto", "env:VAR", or literal
  api_keys:
    - key: "env:CLIENT_KEY"
      name: "Client A"
      rate_limit: 100
      backends: ["tavily"]
      allowed_tools: ["search_*"]
      denied_tools: ["exec_*"]
  public_paths: ["/health", "/metrics"]
```

See [[Security]] for full auth documentation.

## Sandbox

```yaml
sandbox:
  default_profile: strict
  profiles:
    strict:
      max_calls: 50
      max_duration: 1800
      denied_tools: [exec, shell]
      max_payload_bytes: 65536
```

See [[Security]] for details on session sandboxing.

## Webhooks

```yaml
webhooks:
  enabled: true
  base_path: /webhooks
  require_signature: true
  rate_limit: 100
```

See [[Webhooks]] for full webhook configuration.

## Tunnel

```yaml
tunnel:
  tailscale:
    serve_port: 39401
    funnel_enabled: false
    auth_via_identity: true
  pipenet:
    server_url: "https://relay.pipenet.io"
    subdomain: "my-gateway"
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `MCP_GATEWAY_CONFIG` | Config file path |
| `MCP_GATEWAY_PORT` | Override port |
| `MCP_GATEWAY_HOST` | Override host |
| `MCP_GATEWAY_LOG_LEVEL` | Log level (trace/debug/info/warn/error) |
| `MCP_GATEWAY_LOG_FORMAT` | `text` or `json` |

Nested values use double underscores: `MCP_GATEWAY_SERVER__PORT=8080` sets `server.port`.

## Hot Reload

The gateway watches config files and capability directories for changes:

- **Capability YAML files** are reloaded automatically (~500ms). No restart needed.
- **Config file changes** are diff-patched in place. Backend additions/removals/modifications apply live.
- **Server address/port changes** require a manual restart (a warning is logged).
- **Env files** listed in `env_files:` are also watched and re-expanded on change.

## Feature Flags

| Feature | Default | Description |
|---------|---------|-------------|
| `webui` | Yes | Embedded web dashboard at `/ui` and `/dashboard` |
| `metrics` | No | Prometheus metrics endpoint at `/metrics` |

```bash
cargo build --release --features metrics       # Add metrics
cargo build --release --no-default-features    # Minimal (no web UI)
```
