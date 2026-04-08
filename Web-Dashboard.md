# Web Dashboard

The gateway includes an embedded web UI served from the same binary and port. No separate frontend process, no build step.

## Endpoints

| Path | Description |
|------|-------------|
| `/ui` | Single-page dashboard with live status, searchable tool list, server health, and config viewer |
| `/ui#costs` | Cost tracking tab: aggregate spend, per-key and per-session breakdowns |
| `/dashboard` | Operator dashboard with backend health matrix, cache hit rates, and top tools |
| `/ui/api/status` | JSON API for programmatic monitoring |
| `/ui/api/costs` | JSON API for cost data (admin-only, requires `cost-governance` feature) |
| `/ui/api/reload` | Trigger config reload (returns `restart_required` for listener changes) |

Both dashboards auto-refresh every 5 seconds via htmx. The UI is server-rendered HTML -- no JavaScript framework required.

## Main Dashboard (`/ui`)

The main dashboard provides five views (htmx SPA with hash routing):

- **Dashboard**: Gateway version, uptime, total backends, total tools
- **Tools**: Searchable tool list across all backends by name or description
- **Servers**: Per-backend status with circuit breaker state
- **Capabilities**: Browse and search all capability YAML definitions
- **Config**: Current gateway configuration with YAML editor (line numbers)
- **Costs** (`/ui#costs`): Aggregate spend, per-key breakdowns, per-session breakdowns with stat cards and tables

Access at: [http://localhost:39400/ui](http://localhost:39400/ui)

## Operator Dashboard (`/dashboard`)

The operator dashboard shows:

- **Backend health matrix**: All backends with status, transport type, tool count
- **Cache hit rates**: Per-backend cache performance
- **Top tools**: Most frequently invoked tools
- **Request metrics**: Total requests, errors, and latency

Access at: [http://localhost:39400/dashboard](http://localhost:39400/dashboard)

## JSON API

For programmatic monitoring, use the JSON API:

```bash
curl http://localhost:39400/ui/api/status | jq .
```

## Disabling the Dashboard

The dashboard is enabled by default via the `webui` feature flag. To strip it from the binary entirely:

```bash
cargo build --release --no-default-features
```

## Management API

The web UI exposes management endpoints at `/ui/api/*`:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/ui/api/status` | GET | Server status JSON |
| `/ui/api/costs` | GET | Cost governance data (admin-only) |
| `/ui/api/reload` | POST | Trigger config/capability reload |
| `/ui/api/servers` | GET/POST/DELETE | Server management |
| `/ui/api/capabilities` | GET/POST | Capability management |
| `/ui/api/import` | POST | OpenAPI import |

## Authentication

Dashboard access respects the gateway's auth configuration. If auth is enabled, you need to provide credentials. Add `/ui` to `public_paths` if you want unauthenticated dashboard access:

```yaml
auth:
  enabled: true
  public_paths: ["/health", "/ui"]
```

When auth is disabled, the dashboard auto-detects this and shows a green "Auth disabled" status instead of the misleading red indicator.
