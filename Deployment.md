# Deployment

## System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| Rust | 1.88+ (edition 2024) | Latest stable |
| OS | Linux (x86_64, aarch64), macOS (ARM64) | Linux for production |
| Memory | 64 MB | 256 MB+ (scales with backends) |
| Disk | 100 MB (binary + config) | 300 MB (with capabilities) |

The gateway is a single binary with no runtime dependencies beyond libc. Node.js is only required for stdio backends that use `npx`.

## Docker

> **Next release.** The behaviour below is on `main` and is not in 3.4.0.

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
  -p 39400:39400 \
  -v ./gateway.yaml:/config.yaml:ro \
  -v ./capabilities:/capabilities:ro \
  -e TAVILY_API_KEY=tvly-xxx \
  ghcr.io/mikkoparkkola/mcp-gateway:latest
```

### Docker Compose

```yaml
services:
  mcp-gateway:
    image: ghcr.io/mikkoparkkola/mcp-gateway:latest
    restart: unless-stopped
    ports: ["39400:39400"]
    volumes:
      - ./gateway.yaml:/config.yaml:ro
      - ./capabilities:/capabilities:ro
    environment:
      MCP_GATEWAY_LOG_LEVEL: info
      MCP_GATEWAY_LOG_FORMAT: json
    healthcheck:
      test: ["CMD", "wget", "--spider", "-q", "http://localhost:39400/health"]
      interval: 30s
      timeout: 5s
      retries: 3
    deploy:
      resources:
        limits: { memory: 512M, cpus: "1.0" }
```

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
sudo systemctl daemon-reload
sudo systemctl enable --now mcp-gateway
```

## Reverse Proxy

Bind the gateway to `127.0.0.1` (default) and proxy from the public-facing server. SSE streaming requires disabled response buffering.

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

## Tunnel Mode

Expose the gateway without opening firewall ports:

- **Tailscale**: Private tailnet access via `tailscale serve`, optional public access via `tailscale funnel`. Zero-trust auth via Tailscale identity headers.
- **pipenet**: HTTPS tunnel via relay server for NAT traversal.

See [[Configuration]] for tunnel config options.

## Health Checks

| Endpoint | Auth | Description |
|----------|------|-------------|
| `/health` | No (public) | Backend status, circuit breaker state |
| `/ui/api/status` | Configurable | JSON API for dashboards |

```bash
# Load balancer probe
curl -sf http://localhost:39400/health > /dev/null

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

Build with `--features metrics`, scrape `/metrics`:

- `mcp_gateway_requests_total` -- count per backend/tool
- `mcp_gateway_request_duration_seconds` -- latency histogram
- `mcp_gateway_circuit_breaker_state` -- state gauge
- `mcp_gateway_rate_limiter_rejections_total` -- rejection count
- `mcp_gateway_active_connections` -- current connections

### CLI Stats

```bash
mcp-gateway stats --url http://127.0.0.1:39400 --price 15.0
```

## Scaling

A single instance handles thousands of RPS with sub-2ms routing overhead. For horizontal scaling (organizational isolation), each instance is independent with no shared state. Stdio backends run per-instance; HTTP/SSE backends can be shared.

## Backup and Recovery

The gateway is **stateless**. No database. Redeploy the binary with the same config to restore full functionality. Startup takes ~8ms; backends reconnect automatically.

| Item | Location |
|------|----------|
| Config file | `/etc/mcp-gateway/gateway.yaml` |
| Capabilities | `capabilities/` directory |
| Secrets | `/etc/mcp-gateway/env` |
| TLS certs | `/etc/mcp-gateway/tls/` |
