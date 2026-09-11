# Configuration

Configuration is loaded from three sources. Later sources override earlier ones:

1. **YAML config file** (`--config` or `MCP_GATEWAY_CONFIG` env var)
2. **Environment variables** (`MCP_GATEWAY_` prefix, `__` for nesting)
3. **CLI flags** (`--port`, `--host`, `--no-meta-mcp`)

Config values support `${VAR}` and `${VAR:-default}` expansion. Use `env_files:` to load `.env` files automatically.

> **Changed in 4.0.0 (unreleased).** A line that cannot be parsed in a file listed under
> `env_files:` refuses the start and names the file and line number. Earlier releases skipped it
> with a warning, so a typo cost one missing variable and usually surfaced later somewhere
> unrelated. The offending text is deliberately withheld from the error, because env files carry
> secrets. Before upgrading a production gateway, start it once against your real env files in a
> throwaway environment -- see the [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/main/docs/UPGRADING-4.0.md).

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

> **Changed in 4.0.0 (unreleased).** Rate-limited backend responses -- HTTP 429 and its equivalents
> -- no longer count toward `failure_threshold` or the error budgets
> ([#475](https://github.com/MikkoParkkola/mcp-gateway/issues/475)). A backend applying backpressure
> correctly is no longer tripped open and taken out of rotation. The other side of that trade: a
> genuinely broken backend that happens to answer 429 now stays in rotation longer.
>
> "Equivalents" is matched on the backend's own wording as well as the status code, and the
> boundary is deliberate: a capacity failure phrased as a throttle -- for example `request
> throttled: upstream out of capacity` -- is still treated as rate limiting and is therefore
> still exempt. Narrowing that needs a separate rate-limit signal and is not in 4.0.0 ([4.0
> upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/main/docs/UPGRADING-4.0.md)).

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

> **Requires 3.5.0 or newer.** Earlier releases behave differently.

`mcp-gateway init` no longer writes an unauthenticated config. It generates an
admin credential and writes a smaller auth block than the example above:
`enabled: true`, a literal `bearer_token`, `single_user: true`, and
`public_paths: ["/health", "/mcp"]`.

That `/mcp` entry is for a **loopback-only** gateway. Enabling authentication
gates every path, so without it your existing MCP client starts failing. On a
gateway reachable from the network, leave `/mcp` out and give the client the
credential — a public `/mcp` on a reachable gateway stops the gateway from
starting at all. See [[Security]].

Config files are written `0600` on Unix by every path that writes one — `init`,
the dashboard's edits, and `config export`. An existing file is reported at
startup rather than re-permissioned, with the `chmod` to fix it. Windows has no
equivalent; the file inherits the directory's permissions.

See [[Security]] for full auth documentation, including the two conditions that
make the gateway refuse to start.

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
- **Config file changes** are diff-patched in place. Backend additions/removals/modifications, routing profiles, and surfaced tools apply live.
- **Reload triggers**: file watcher, `gateway_reload_config` meta-tool call, or `POST /ui/api/reload`.
- **Reload outcomes**: `gateway_reload_config` and `/ui/api/reload` return `restart_required` for listener changes (e.g. `server.host` / `server.port`).
- **Env files** listed in `env_files:` are watched; edits to the `env_files` list itself are startup-only and take effect after restart.

### Config Discovery

When `--config` is omitted, the gateway auto-finds `gateway.yaml` or `config.yaml` in:
1. Current working directory
2. `~/.config/mcp-gateway/`
3. `/etc/mcp-gateway/`

## Cost Governance

```yaml
cost_governance:
  enabled: true
  budgets:
    global:
      daily_limit: 50.00
      alert_threshold: 0.8    # 80% triggers alert
      action: block            # log | notify | block
    per_key:
      "Client A":
        daily_limit: 10.00
        action: notify
    per_tool:
      "tavily_search":
        daily_limit: 5.00
        action: block
```

See [[Cost Governance]] for full documentation.

## Surfaced Tools

Pin high-value backend tools directly in `tools/list` for one-hop invocation:

```yaml
surfaced_tools:
  - backend: tavily
    tool: search
  - backend: context7
    tool: resolve-library-id
```

Surfaced tools respect routing profiles -- blocked backends never leak through surfacing. Collision detection prevents surfaced tool names from shadowing meta-tools.

## Tool Profiles

```yaml
tool_profiles:
  enabled: true
  persist_path: "~/.mcp-gateway/profiles.json"
```

Tracks per-tool usage analytics: invocation count, latency histograms, error categorization, and usage trends. Data is persisted to disk and exposed via the web dashboard.

## Feature Flags

All 9 features are compile-time gated with `#[cfg(feature)]`. Disable any with `--no-default-features`.

| Feature | Default | Description |
|---------|---------|-------------|
| `webui` | Yes | Embedded web dashboard at `/ui` and `/dashboard` |
| `config-export` | Yes | `mcp-gateway config export` command |
| `cost-governance` | Yes | Per-tool, per-key, daily budgets. Dashboard at `/ui#costs` |
| `firewall` | Yes | Security firewall: credential redaction, injection detection |
| `discovery` | Yes | Auto-discover MCP servers from client configs and running processes |
| `semantic-search` | Yes | TF-IDF ranked tool search |
| `tool-profiles` | Yes | Usage analytics per tool |
| `metrics` | Yes | Prometheus metrics endpoint at `/metrics` |
| `spec-preview` | No | SEP-1821 filtered `tools/list`, SEP-1862 `tools/resolve`, dynamic promotion |

```bash
cargo build --release --features metrics       # Add metrics
cargo build --release --no-default-features    # Minimal (no web UI, no firewall, etc.)
```
