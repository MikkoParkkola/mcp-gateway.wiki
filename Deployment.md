# Deployment

## System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| Rust (to build from source) | 1.95+ (edition 2024) on the 4.0 line | Latest stable |
| OS | Linux (x86_64, aarch64), macOS (ARM64) | Linux for production |
| Memory | 64 MB | 256 MB+ (scales with backends) |
| Disk | 100 MB (binary + config) | 300 MB (with capabilities) |

The gateway is a single binary with no runtime dependencies beyond libc. Node.js is only required for stdio backends that use `npx`.

## Docker

> **Requires 3.5.0 or newer.** Earlier releases behave differently.

A container binds `0.0.0.0` — that is what makes it reachable — so the
`gateway.yaml` you mount must keep the tool surface closed to callers without a
credential, or the gateway exits before binding. The usual way is **both** of:

- authentication enabled, **and**
- no `auth.public_paths` entry covering `/mcp`.

mTLS satisfies it too — `mtls.enabled` with either `require_client_cert` or a
non-empty policy list — and so does `agent_auth.enabled`, since neither admits a
caller without a credential.

An `init`-generated config satisfies the first and fails the second, because
`init` writes `public_paths: ["/health", "/mcp"]` for loopback use. Remove the
`/mcp` entry and give your MCP client the credential. Where authentication
terminates in a proxy in front of the gateway, set
`server.allow_unauthenticated_network_bind: true` instead. Full matrix in
[[Troubleshooting]]; the rule itself is in [[Security]].

The single-use dashboard link is printed only when authentication is enabled and
the gateway is bound to loopback, so a container — which binds `0.0.0.0` —
prints no link at all. Open `http://<host>:39400/ui`
instead and paste the admin credential when the page asks for it; the page keeps
it for the session and sends it on every data call.

```bash
docker run -d --name mcp-gateway \
  -p 127.0.0.1:39400:39400 \
  -e MCP_GATEWAY_SERVER__CLEARTEXT_HTTP=host_local_publish \
  -v ./gateway.yaml:/config.yaml:ro \
  -v ./capabilities:/capabilities:ro \
  -e TAVILY_API_KEY=tvly-xxx \
  ghcr.io/mikkoparkkola/mcp-gateway:latest \
  --config /config.yaml --host 0.0.0.0
```

The image's default command binds `127.0.0.1`, which a published port cannot reach,
so pass `--host 0.0.0.0` as above.

> **Changed in 4.0.0 (unreleased).** With authentication on, a `0.0.0.0` bind over plain HTTP
> refuses to start unless `server.cleartext_http` says who protects the traffic (item 38 of the
> [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md)). `host_local_publish` is honest only while every publish
> is on `127.0.0.1:`, as above. To publish on the network, put TLS in front and use
> `tls_terminated_upstream`, or enable `mtls`. See [[Security]].

> **Changed in 4.0.0 (unreleased).** The container runs as UID 1001 and refuses a
> config or env file that other users can read. `chmod 600` the mounted
> `gateway.yaml` and `chown 1001` it; the bind mount keeps the host's mode and
> owner (item 35 of the [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md)).

### Docker Compose

```yaml
services:
  mcp-gateway:
    image: ghcr.io/mikkoparkkola/mcp-gateway:latest
    restart: unless-stopped
    command: ["--config", "/config.yaml", "--host", "0.0.0.0", "--port", "39400"]
    ports: ["127.0.0.1:39400:39400"]
    volumes:
      - ./gateway.yaml:/config.yaml:ro
      - ./capabilities:/capabilities:ro
    environment:
      MCP_GATEWAY_LOG_LEVEL: info
      MCP_GATEWAY_LOG_FORMAT: json
      MCP_GATEWAY_SERVER__CLEARTEXT_HTTP: host_local_publish   # 4.0.0; loopback publish only
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://127.0.0.1:39400/livez"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 5s
    deploy:
      resources:
        limits: { memory: 512M, cpus: "1.0" }
```

The healthcheck reads `/livez` on `127.0.0.1`. `/health` answers 503 whenever any
backend is down, which is no reason to restart the gateway, and on a `0.0.0.0` bind
with no `server.public_url` the Host check refuses `localhost`. `/livez` and
`/readyz` are new in 4.0.0 (unreleased); on 3.x, keep `/health`. Set
`server.public_url` to the URL clients use (for example `http://localhost:39400`)
so requests by hostname pass the Host check.

## Systemd

```ini
# /etc/systemd/system/mcp-gateway.service
[Unit]
Description=MCP Gateway
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=mcp-gateway
Group=mcp-gateway
ExecStart=/usr/local/bin/mcp-gateway --config /etc/mcp-gateway/gateway.yaml
Restart=on-failure
RestartSec=5s
TimeoutStopSec=30s
Environment=MCP_GATEWAY_LOG_LEVEL=info
Environment=MCP_GATEWAY_LOG_FORMAT=json
EnvironmentFile=-/etc/mcp-gateway/env
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadOnlyPaths=/etc/mcp-gateway
LimitNOFILE=65536
MemoryMax=1G

[Install]
WantedBy=multi-user.target
```

Setup:

```bash
sudo useradd -r -s /usr/sbin/nologin mcp-gateway
sudo cp target/release/mcp-gateway /usr/local/bin/
sudo mkdir -p /etc/mcp-gateway
sudo cp gateway.yaml /etc/mcp-gateway/
sudo chown -R mcp-gateway:mcp-gateway /etc/mcp-gateway
sudo chmod 600 /etc/mcp-gateway/gateway.yaml   # 4.0 refuses a file others can read
sudo systemctl daemon-reload
sudo systemctl enable --now mcp-gateway
```

## Reverse Proxy

Bind the gateway to `127.0.0.1` (default) and proxy from the public-facing server. SSE streaming requires disabled response buffering.

If the gateway binds a non-loopback address, or `server.public_url` names a non-loopback host, and the proxy terminates TLS, set `server.cleartext_http: tls_terminated_upstream` (4.0.0, unreleased; item 38). Keep the plain-HTTP port reachable only from the proxy.

### Nginx

```nginx
upstream mcp_gateway {
    server 127.0.0.1:39400;
    keepalive 32;
}
server {
    listen 443 ssl http2;
    server_name gateway.example.com;

    location /mcp {
        proxy_pass http://mcp_gateway;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_buffering off;          # Required for SSE
        proxy_cache off;
        proxy_read_timeout 300s;
    }
    location /health  { proxy_pass http://mcp_gateway; }
    location /ui      { proxy_pass http://mcp_gateway; }
    # /metrics checks its own bearer (server.metrics_token); pass the
    # Authorization header through. The allow-list is defence in depth.
    location /metrics {
        allow 10.0.0.0/8; deny all;
        proxy_pass http://mcp_gateway;
    }
}
```

### Caddy

```
gateway.example.com {
    reverse_proxy 127.0.0.1:39400 {
        flush_interval -1
    }
}
```

Caddy auto-provisions TLS via Let's Encrypt. `flush_interval -1` disables buffering for SSE.

## Tunnels

The gateway has no built-in tunnel and no `tunnel:` config key (from 4.0.0,
unreleased, such a block fails the load). To expose it without opening firewall
ports, run a tunnel in front of it, such as `tailscale serve` or `cloudflared`, and
treat that tunnel as the reverse proxy above. To take caller identity from the
proxy, configure `security.caller_identity` (see [[Security]]).

## Health Checks

| Endpoint | Auth | Description |
|----------|------|-------------|
| `/livez` | Same as `/health` | 200 while the process serves; never reads backend health. Liveness probes and container healthchecks. **4.0.0 (unreleased)** |
| `/readyz` | Same as `/health` | 200 once the config is loaded and the listener is up; never reads backend health. Readiness and startup probes. **4.0.0 (unreleased)** |
| `/health` | No (public by default) | `status` and `version`; authenticated admin callers also see backend status and circuit breaker state |
| `/ui/api/status` | Redacted unless admin | JSON API for dashboards |

> **Changed in 4.0.0 (unreleased).** Point probes and load balancer checks at
> `/livez` and `/readyz`. `/health` answers 503 when any backend is down, so a probe
> on it takes the whole gateway out for one bad upstream. `/health` stays the place
> to read backend state. A non-admin `/health` returns `status` and `version` only
> (items 10 and 15).

```bash
# Load balancer probe
curl -sf http://127.0.0.1:39400/readyz > /dev/null

# Alert on broken backends
curl -s http://localhost:39400/health | jq '.backends | to_entries[] | select(.value.circuit_state != "Closed")'
```

## Monitoring

### Structured Logging

```bash
MCP_GATEWAY_LOG_FORMAT=json MCP_GATEWAY_LOG_LEVEL=info mcp-gateway --config gateway.yaml
```

Includes: timestamp, level, span context, backend name, request ID, latency, circuit breaker transitions.

### Prometheus Metrics

Included in a default build (`metrics` feature).

> **Changed in 4.0.0 (unreleased).** `/metrics` needs its own scrape token. In 3.x it
> answered anyone who could reach the port. It now answers only
> `Authorization: Bearer <server.metrics_token>` and returns 401 until the token is
> set. The admin bearer is refused, and the scrape token opens nothing else. The
> token is read at startup, so a change needs a restart (item 33 of the
> [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md#33-metrics-requires-its-own-scrape-token)).

```yaml
server:
  metrics_token: env:MCP_GATEWAY_METRICS_TOKEN
```

A missing or empty `env:` variable does not stop startup: the gateway logs a
warning and `/metrics` answers 401. Give Prometheus the token in a **dedicated**
scrape job:

```yaml
scrape_configs:
  - job_name: mcp-gateway
    authorization:
      type: Bearer
      credentials_file: /etc/prometheus/mcp-gateway-metrics-token
    static_configs:
      - targets: ["mcp-gateway:39400"]
```

Do not add the token to a generic annotation-driven `kubernetes-pods` job; that
job would send it to every annotated pod in the cluster. With the Helm chart, set
`metrics.existingSecret` (key `metrics.secretKey`, default `token`) to the Secret
holding the token. The chart then renders `server.metrics_token` and the
`prometheus.io/*` annotations; without it the chart renders no annotations.
`metrics.serviceMonitor.enabled: true` renders a prometheus-operator
ServiceMonitor that sends the token through `bearerTokenSecret`.

Useful series:

- `mcp_backend_requests_total` -- requests per backend
- `mcp_backend_request_duration_seconds` -- backend latency histogram
- `mcp_backend_circuit_state` -- circuit breaker state per backend
- `mcp_circuit_breaker_opened_total` -- breaker trips
- `mcp_tool_invocations_total`, `mcp_tool_invocation_duration_seconds` -- per-tool calls and latency
- `mcp_cache_hits_total` -- response cache hits
- `mcp_jsonrpc_requests_total` -- JSON-RPC requests by method

### CLI Stats

```bash
mcp-gateway stats --url http://127.0.0.1:39400
```

> **Changed in 4.0.0 (unreleased).** `--price` and the savings estimates are gone;
> compute cost from `total_cached_tokens` yourself (item 9). `gateway_get_stats` is
> admin-only, and `mcp-gateway stats` sends no credential, so against an
> authenticated gateway call the tool with an admin key instead (item 15).

## Scaling

Instances share no state. Stdio backends run per instance; HTTP/SSE backends can be shared. Key-server tokens, managed accounts and task records each live in one process's memory, so behind a load balancer without session affinity a token minted on one replica is a 401 on another, and a task created on one replica is not found on another.

> **Changed in 4.0.0 (unreleased).** New `server.replicas` (default `1`) declares how many
> gateway processes you run. Above 1, startup is refused while any per-process state is on:
> `key_server.enabled`, enabled `accounts`, or `server.modern_protocol` (on by default, because
> it serves the tasks extension). To run more than one replica, turn all three off.
>
> - The setting is a declaration, not a detection. Without the Helm chart, set it to the real
>   process count; a multi-replica deployment left at `1` is never refused.
> - `kubectl scale` and a HorizontalPodAutoscaler bypass the check, because they change the pod
>   count without the declaration. The repository's
>   [`docs/DEPLOYMENT.md`](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/DEPLOYMENT.md#replica-count-and-per-process-state) has an example
>   admission policy that blocks this.
>
> See item 37 of the [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md).

## Kubernetes (Helm)

> **Changed in 4.0.0 (unreleased).** Earlier chart releases could not start a pod.
> The 4.0 chart starts, with these defaults to know about (items 21 and 35):
>
> - `config.backends` is a map (`{}`), not a list.
> - `podSecurityContext.fsGroup: 1001` and `configVolume.defaultMode: 288` (octal
>   `0440`) make the projected config pass the file-permission check. Override both
>   together if you run another UID.
> - Probes use `/livez` and `/readyz`.
> - Task records live in an `emptyDir` and do not survive a pod replacement.
> - With authentication on, the chart renders `server.cleartext_http` from
>   `server.cleartextHttp` (default `cluster_internal`) and an ingress-only NetworkPolicy.
>   The render fails if `cluster_internal` meets a `service.type` other than `ClusterIP`, or a
>   `config.server.public_url` other than the release's own Service name. Behind an ingress
>   that terminates TLS, set `server.cleartextHttp=tls_terminated_upstream` (item 38).
> - `replicaCount` defaults to `1` (it was `2`), and the chart writes `server.replicas` from it.
>   The render fails above 1 while the key server, accounts or the modern protocol is on, and
>   when a `config.server.replicas` you set disagrees. A `helm upgrade` that carried
>   `replicaCount: 2` fails until you choose (item 37 and the Scaling section).
> - While any of those three is on (a default install included), the Deployment uses
>   `strategy: Recreate`, so an upgrade has a brief outage. With all three off it keeps
>   `RollingUpdate`.
> - `/metrics` is scraped only once `metrics.existingSecret` is set (see above).

## Backup and Recovery

The gateway has no database. Redeploy the binary with the same config to restore
routing; backends reconnect automatically. It does keep some local state that a
redeploy loses unless you keep it: OAuth tokens and other data under
`~/.mcp-gateway/`, the task store, and the governance audit log (next to the
config, or under `control_plane.store_dir`). OAuth backends re-authorize once if
their tokens are lost.

| Item | Location |
|------|----------|
| Config file | `/etc/mcp-gateway/gateway.yaml` |
| Capabilities | `capabilities/` directory |
| Secrets | `/etc/mcp-gateway/env` |
| TLS certs | `/etc/mcp-gateway/tls/` |
| OAuth tokens and local state | `~/.mcp-gateway/` of the gateway's user |
