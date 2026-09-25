# Configuration

Configuration is loaded from three sources. Later sources override earlier ones:

1. **YAML config file** (`--config` or `MCP_GATEWAY_CONFIG` env var)
2. **Environment variables** (`MCP_GATEWAY_` prefix, `__` for nesting)
3. **CLI flags** (`--port`, `--host`, `--no-meta-mcp`)

Config values support `${VAR}` and `${VAR:-default}` expansion. Use `env_files:` to load `.env` files automatically.

> **Changed in 4.0.0 (unreleased).** A secret reference that resolves to nothing fails the load
> instead of becoming an empty credential:
>
> - `${VAR}` with no default, in an enabled backend's `headers` or `env` or in
>   `capabilities.directories`, must be set and non-empty. `${VAR:-text}` now falls back to
>   `text` when `VAR` is unset **or empty** (3.x used it only when unset). Write `${VAR:-}`
>   where empty is intended. A `${` that is not a valid `${NAME}` reference is refused.
> - `auth.bearer_token`, `auth.api_keys[].key`, `agent_auth.agents[].hs256_secret` and
>   `key_server.admin_token` are refused when empty, whether literal or `env:NAME`.
> - A disabled backend is not expanded, so a variable only it needs does not block startup.
> - One load reports every unresolved reference, and names env files that are listed but
>   missing. `server.metrics_token` is the exception: unset or empty still starts, with
>   `/metrics` closed.
>
> See item 40 of the [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md).

> **Changed in 4.0.0 (unreleased).** A line that cannot be parsed in a file listed under
> `env_files:` refuses the start and names the file and line number. Earlier releases skipped it
> with a warning, so a typo cost one missing variable and usually surfaced later somewhere
> unrelated. The offending text is deliberately withheld from the error, because env files carry
> secrets. Before upgrading a production gateway, start it once against your real env files in a
> throwaway environment -- see [[Upgrading to 4.0]].

> **Changed in 4.0.0 (unreleased).** Every key in the config file must be one the gateway reads.
> A misspelt or unknown key -- including a whole section the gateway has no setting for -- fails the
> load, and the error lists each offending key as a dotted path. Earlier releases ignored such keys
> silently. Environment variables are not checked. See item 29 of the
> [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md).
>
> **Changed in 4.0.0 (unreleased).** On Unix, a config file or `env_files` entry that other users
> can read fails the load; `chmod 600` it (item 35).

## Server

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `host` | string | `127.0.0.1` | Bind address |
| `port` | u16 | `39400` | Listen port |
| `shutdown_timeout` | duration | `30s` | Graceful shutdown timeout |
| `public_url` | string | unset | Externally reachable base URL, for a gateway behind a TLS-terminating proxy |
| `metrics_token` | string | unset | Bearer token for `/metrics`: a literal or `env:VAR`. **4.0.0 (unreleased).** Until set, `/metrics` answers 401 |
| `idempotency_key` | `optional` or `required` | `optional` | Whether a modern `tools/call` must carry an idempotency key. **4.0.0 (unreleased)** |
| `replicas` | u32 | `1` | How many gateway processes you run. Above 1, startup is refused while the key server, accounts or `modern_protocol` is on. **4.0.0 (unreleased)** (item 37; see [[Deployment]]) |
| `cleartext_http` | `refuse`, `tls_terminated_upstream`, `cluster_internal`, `host_local_publish` | `refuse` | Who protects credentials sent over plain HTTP on a network bind. **4.0.0 (unreleased)** (item 38; see [[Security]]) |
| `cluster_domain` | string | unset (`cluster.local`) | Cluster domain that `cleartext_http: cluster_internal` accepts in `public_url`. **4.0.0 (unreleased)** |
| `max_body_size` | bytes | `10485760` (10 MiB) | Largest request body on every route, webhooks included. **Enforced from 4.0.0 (unreleased)**; an oversize body on `/mcp` gets HTTP 413 with JSON-RPC `-32600`, and `0` fails the load (item 39) |
| ~~`request_timeout`~~ | duration | -- | **Removed in 4.0.0 (unreleased).** It never had an effect, and setting it now fails the load. Bound calls with the per-backend `timeout` (item 39) |
| ~~`ws_port`~~ | u16 | -- | **Removed in 4.0.0 (unreleased).** The WebSocket listener only echoed frames and never served MCP; the key now fails the load (item 34) |

Changes to the `server` section take effect on restart, not on reload.

## Meta-MCP

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Enable Meta-MCP mode (expose discovery meta-tools instead of every backend tool) |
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
> still exempt. Narrowing that needs a separate rate-limit signal and is not in 4.0.0 (4.0 upgrade guide (`docs/UPGRADING-4.0.md`)).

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

Each backend entry requires exactly one of `command` (stdio) or `http_url` (HTTP/SSE).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `command` | string | * | Stdio command to spawn |
| `http_url` | string | * | HTTP or SSE endpoint URL |
| `description` | string | No | Human-readable description |
| `enabled` | bool | No | Default: true |
| `timeout` | duration | No | Per-backend request timeout |
| `stop_when_idle_for` | duration | No | Stop a `command` backend after this idle time |
| `env` | map | No | Environment variables for stdio backends |
| `headers` | map | No | HTTP headers for HTTP/SSE backends |
| `cwd` | string | No | Working directory for stdio backends |

*One of `command` or `http_url` is required per backend.

> **Changed in 4.0.0 (unreleased).** A backend that sets both `command` and `http_url` fails the
> load; earlier releases ran it as stdio and ignored `http_url`. `backends.<name>.idle_timeout`
> (never implemented) and a per-backend `circuit_breaker` block (never read) also fail the load.
> Use `stop_when_idle_for` and `failsafe.circuit_breaker` instead (item 29).

## Authentication

```yaml
auth:
  enabled: true
  bearer_token: "auto"        # "auto", "env:VAR", or literal
  api_keys:
    - key: "env:CLIENT_KEY"
      name: "Client A"
      rate_limit: 100
      backends: ["tavily"]            # ["*"] for every backend
      allowed_tools: ["search_*"]
      denied_tools: ["exec_*"]
  public_paths: ["/health"]
```

> **Changed in 4.0.0 (unreleased).** API key names must be non-empty and unique (item 12). A key
> with no `backends` reaches no backend; write `backends: ["*"]` for all of them (item 32).
> `/metrics` no longer follows `public_paths` or the admin bearer: it answers only
> `server.metrics_token` (item 33).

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
the dashboard's edits, and `config export`. An existing file is never
re-permissioned. In 3.x a loose file drew a startup warning; from 4.0.0
(unreleased) a config or env file that other users can read fails the load with
the `chmod` to fix it (item 35). Windows is not checked; the file inherits the
directory's permissions.

See [[Security]] for full auth documentation, including the two conditions that
make the gateway refuse to start.

## Session Sandbox

Session sandbox limits are not set from `gateway.yaml`. There is no top-level
`sandbox:` key, and from 4.0.0 (unreleased) such a block fails the load. See
[[Security]] for how session sandboxing works.

## Webhooks

```yaml
webhooks:
  enabled: true
  base_path: /webhooks
  require_signature: true
  rate_limit: 100
```

See [[Webhooks]] for full webhook configuration.

## Environment Variables

| Variable | Description |
|----------|-------------|
| `MCP_GATEWAY_CONFIG` | Config file path |
| `MCP_GATEWAY_PORT` | Override port |
| `MCP_GATEWAY_HOST` | Override host |
| `MCP_GATEWAY_LOG_LEVEL` | Log level (trace/debug/info/warn/error) |
| `MCP_GATEWAY_LOG_FORMAT` | `text` or `json` |
| `GATEWAY_ATTESTATION_MODE` | `off` (the 4.0.0 default, unreleased) or `observe`. From 4.0.0, `enforce` and unknown values fail startup (item 30) |

Nested values use double underscores: `MCP_GATEWAY_SERVER__PORT=8080` sets `server.port`.
Unlike file keys, a misspelt `MCP_GATEWAY_*` variable is ignored without a warning.

## Hot Reload

The gateway watches config files and capability directories for changes:

- **Capability YAML files** are reloaded automatically (~500ms). No restart needed.
- **Config file changes** are diff-patched in place. Backend additions/removals/modifications, routing profiles, and surfaced tools apply live.
- **Reload triggers**: file watcher, `gateway_reload_config` meta-tool call, or `POST /ui/api/reload`.
- **Reload outcomes**: `gateway_reload_config` and `/ui/api/reload` return `restart_required` for listener changes (e.g. `server.host` / `server.port`).
- **Env files** listed in `env_files:` are watched; edits to the `env_files` list itself are startup-only and take effect after restart.

### Config Discovery

When `--config` is omitted, the gateway uses the first file that exists:
1. `./gateway.yaml`
2. `./config.yaml`
3. `~/.config/mcp-gateway/gateway.yaml`
4. `/etc/mcp-gateway/gateway.yaml`

## Cost Governance

```yaml
cost_governance:
  enabled: true
  budgets:
    daily: 50.00              # USD across all tool calls; omit for unlimited
    per_key:
      "Client A": 10.00
    per_tool:
      "tavily_search": 5.00
  alerts:                     # default: 50% log, 80% notify, 100% block
    - at_percent: 80
      action: notify          # log | notify | block
    - at_percent: 100
      action: block
```

See [[Cost Governance]] for full documentation.

## Surfaced Tools

Pin high-value backend tools directly in `tools/list` for one-hop invocation. The list lives
under `meta_mcp`, and each entry names the backend with `server`:

```yaml
meta_mcp:
  surfaced_tools:
    - server: tavily
      tool: search
    - server: context7
      tool: resolve-library-id
```

Surfaced tools respect routing profiles -- blocked backends never leak through surfacing. Collision detection prevents surfaced tool names from shadowing meta-tools.

## Tool Profiles

Per-tool usage analytics (invocation count, latency, error categories, trends) are built in with
the `tool-profiles` feature and shown in the web dashboard. There is no `tool_profiles:` config
key; from 4.0.0 (unreleased) such a block fails the load.

## Feature Flags

Features are compile-time gated with `#[cfg(feature)]`. The eight marked Yes below, plus `a2a` (A2A agents as backends), are on by default; `spec-preview` is opt-in. Disable the defaults with `--no-default-features`.

| Feature | Default | Description |
|---------|---------|-------------|
| `webui` | Yes | Embedded web dashboard at `/ui` and `/dashboard` |
| `config-export` | Yes | `mcp-gateway config export` command |
| `cost-governance` | Yes | Per-tool, per-key, daily budgets. Dashboard at `/ui#costs` |
| `firewall` | Yes | Security firewall: credential redaction, injection detection |
| `discovery` | Yes | Auto-discover MCP servers from client configs and running processes |
| `semantic-search` | Yes | TF-IDF ranked tool search |
| `tool-profiles` | Yes | Usage analytics per tool |
| `metrics` | Yes | Prometheus metrics endpoint at `/metrics`, behind its own scrape token (`server.metrics_token`) |
| `spec-preview` | No | SEP-1821 filtered `tools/list`, SEP-1862 `tools/resolve`, dynamic promotion |

```bash
cargo build --release --features spec-preview                    # Add the opt-in preview
cargo build --release --no-default-features --features metrics   # Minimal, keeping metrics
```
