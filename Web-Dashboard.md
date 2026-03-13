# Web Dashboard

The gateway includes an embedded web UI served from the same binary and port. No separate frontend process, no build step.

## Endpoints

| Path | Description |
|------|-------------|
| `/ui` | Single-page dashboard with live status, searchable tool list, server health, and config viewer |
| `/dashboard` | Operator dashboard with backend health matrix, cache hit rates, and top tools |
| `/ui/api/status` | JSON API for programmatic monitoring |

Both dashboards auto-refresh every 5 seconds via htmx. The UI is server-rendered HTML -- no JavaScript framework required.

## Main Dashboard (`/ui`)

The main dashboard provides:

- **Live status**: Gateway version, uptime, total backends, total tools
- **Searchable tool list**: Filter tools across all backends by name or description
- **Server health**: Per-backend status with circuit breaker state
- **Config viewer**: Current gateway configuration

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

## Authentication

Dashboard access respects the gateway's auth configuration. If auth is enabled, you need to provide credentials. Add `/ui` to `public_paths` if you want unauthenticated dashboard access:

```yaml
auth:
  enabled: true
  public_paths: ["/health", "/ui"]
```
