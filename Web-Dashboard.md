# Web Dashboard

The gateway includes an embedded web UI served from the same binary and port. No separate frontend process, no build step.

## Endpoints

| Path | Description |
|------|-------------|
| `/ui` | Single-page dashboard with live status, searchable tool list, server management, control plane, capabilities, config viewer and costs |
| `/ui#costs` | Cost tracking tab: aggregate spend, per-key and per-session breakdowns |
| `/dashboard` | Operator dashboard with backend health, cache hit rate, and top tools |
| `/ui/api/status` | JSON API for programmatic monitoring |
| `/ui/api/costs` | JSON API for cost data (admin-only, requires `cost-governance` feature) |
| `/ui/api/reload` | Trigger config reload (returns `restart_required` for listener changes) |

Both dashboards refresh every 5 seconds. `/ui` is one static page whose script polls the `/ui/api/*` endpoints; `/dashboard` is rendered on the server and reloads itself.

## Main Dashboard (`/ui`)

The main dashboard provides seven views (single page with hash routing):

- **Dashboard**: Gateway version, uptime, total backends, total tools
- **Tools**: Searchable tool list across all backends by name or description
- **Servers**: Per-backend status with circuit breaker state; add, edit, remove and revive backends
- **Control Plane**: Governance state, grants, policies and the governance audit log (read-only in 4.0.0, see below)
- **Capabilities**: Browse, create, edit and delete capability YAML definitions; import an OpenAPI spec
- **Config**: Current gateway configuration (read-only view) and a Hot Reload button
- **Costs** (`/ui#costs`): Totals for sessions, keys, calls, tokens and estimated cost, plus per-key and per-session tables

Access at: [http://localhost:39400/ui](http://localhost:39400/ui)

## Operator Dashboard (`/dashboard`)

The operator dashboard shows:

- **Backend health**: Each backend's status, p50 latency, error rate and tool count
- **Cache hit rate**: Gateway-wide hits and misses
- **Top tools**: The 50 most frequently invoked tools with their call counts
- **Summary**: Active sessions, total calls and average latency

Access at: [http://localhost:39400/dashboard](http://localhost:39400/dashboard)

## JSON API

For programmatic monitoring, use the JSON API:

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:39400/ui/api/status | jq .
```

Without an admin credential the response carries only server counts, uptime and version.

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
| `/ui/api/tools` | GET | Tool list |
| `/ui/api/config` | GET | Current configuration |
| `/ui/api/reload` | POST | Trigger config/capability reload |
| `/ui/api/backends` | POST | Add a backend |
| `/ui/api/backends/{name}` | PATCH/DELETE | Update or remove a backend |
| `/ui/api/backends/{name}/revive` | POST | Revive a failed backend |
| `/ui/api/registry`, `/ui/api/registry/search` | GET | Browse the server registry |
| `/ui/api/capabilities` | GET/POST | List or create capabilities |
| `/ui/api/capabilities/{name}` | GET/PUT/DELETE | Read, replace or delete a capability |
| `/ui/api/import/openapi/preview`, `/ui/api/import/openapi` | POST | Preview or run an OpenAPI import |
| `/ui/api/control-plane` | GET | Control-plane snapshot |
| `/ui/api/control-plane/grants`, `/policies`, `/decisions` | POST | Refused with 409 in 4.0.0 (see below) |

> **Changed in 4.0.0 (unreleased).** The Control Plane page is read-only. Grant, policy and
> decision writes return **409** and write nothing: grants were never enforced from this store.
> Change grants with `mcp-gateway identity grants grant|revoke|list`, and policies under
> `security.sanitize_input` and `security.ssrf_protection` in the config. Leave the existing
> `store/grants.json` and `store/policies.json` files on disk. The store location can be set with
> `control_plane.store_dir`; `GET /ui/api/control-plane` reports `mutation_disabled_reason` and
> `base_source`. See [[Upgrading to 4.0]], items 22 and 25.

## Authentication

> **Requires 3.5.0 or newer.** Earlier releases behave differently.

The dashboard is admin-only. For a caller the gateway cannot identify as the
admin — which is everyone when `auth.enabled: false` — `/dashboard` and the
management endpoints under `/ui/api/` return `403`, and `/ui/api/status` reports
server counts, uptime and version without backend names. See [[Security]] for
why.

Adding `/ui` to `public_paths` is not a way around it. A public path removes the
authentication check, it does not grant admin, and the data endpoints under
`/ui/api/` are gated separately — so the page loads and then shows nothing.

### Opening it in a browser

A browser cannot attach an `Authorization` header to a navigation, so `serve`
prints a link once at startup — when authentication is enabled and the gateway
is bound to loopback. With `auth.enabled: false` there is no admin to let in, so
nothing is printed. On a network bind nothing is printed either, for a different
reason: a single-use link travelling over a network is not the same object as
one printed on the operator's own terminal. Open `/ui` and paste an admin
credential when the page asks for it.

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
