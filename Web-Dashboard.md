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

> **Next release.** The behaviour below is on `main` and is not in 3.4.0.

The dashboard is admin-only. Without a credential — that is, with
`auth.enabled: false` — `/dashboard` and the management endpoints under
`/ui/api/` return `403`, and `/ui/api/status` reports counts without backend
names. See [[Security]] for why.

Adding `/ui` to `public_paths` is not a way around it. A public path removes the
authentication check, it does not grant admin, and the data endpoints under
`/ui/api/` are gated separately — so the page loads and then shows nothing.

### Opening it in a browser

A browser cannot attach an `Authorization` header to a navigation, so `serve`
prints a link once at startup — when authentication is enabled with a credential
set and the gateway is bound to loopback. On a network bind, or with
`auth.enabled: false`, nothing is printed: there is no admin to let in, and a
single-use link travelling over a network is not the same object as one printed
on the operator's own terminal. Adding `/ui` to `public_paths` is not a way
around it — a public path skips the authentication check, it does not make the
caller an admin, so the dashboard stays unusable.

```
DASHBOARD (opens once, then remembered in this browser):
  http://127.0.0.1:39400/dashboard?bootstrap=...
```

Opening it exchanges a single-use value for a session cookie and redirects, so
nothing stays in the address bar. The value in the link is **not** the admin
credential: it works once, dies with the process, and is redeemable only from
this machine — a link left in shell history is already spent. The cookie carries
an opaque handle rather than the credential, and is `HttpOnly`,
`SameSite=Strict`, and `Secure` when the listener speaks TLS.

Locality is established from the connection's peer address, not the `Host`
header, and a request carrying a forwarding header is refused — a reverse proxy
on the same machine also connects from loopback. A proxy that strips those
headers is indistinguishable from a local browser, so treat the printed value as
sensitive.
