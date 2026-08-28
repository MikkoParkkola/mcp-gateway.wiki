# Getting Started

## Installation

Choose one method:

**Homebrew (macOS/Linux):**
```bash
brew tap MikkoParkkola/tap
brew install mcp-gateway
```

**Cargo:**
```bash
cargo install mcp-gateway
```

**Docker:**
```bash
docker run -v /path/to/servers.yaml:/config.yaml \
  ghcr.io/mikkoparkkola/mcp-gateway:latest \
  --config /config.yaml
```

**Binary (from GitHub Releases):**
```bash
# macOS ARM64
curl -L https://github.com/MikkoParkkola/mcp-gateway/releases/latest/download/mcp-gateway-darwin-arm64 -o mcp-gateway
chmod +x mcp-gateway
```

## Create a Configuration File

Create `servers.yaml`:

```yaml
server:
  port: 39400

meta_mcp:
  enabled: true

failsafe:
  circuit_breaker:
    enabled: true
    failure_threshold: 5
  retry:
    enabled: true
    max_attempts: 3

backends:
  tavily:
    command: "npx -y @anthropic/mcp-server-tavily"
    description: "Web search"
    env:
      TAVILY_API_KEY: "${TAVILY_API_KEY}"

  context7:
    http_url: "http://localhost:8080/mcp"
    description: "Documentation lookup"
```

Or generate one automatically:

```bash
mcp-gateway init --output gateway.yaml
```

## Start the Gateway

```bash
# Basic start
mcp-gateway --config servers.yaml

# With a custom port
mcp-gateway --config servers.yaml --port 8080

# With debug logging
mcp-gateway --config servers.yaml --log-level debug
```

## Connect Your AI Client

Point your MCP client to the gateway endpoint:

```json
{
  "mcpServers": {
    "gateway": {
      "type": "http",
      "url": "http://localhost:39400/mcp"
    }
  }
}
```

The AI now sees a compact Meta-MCP surface (14 tools minimum, 16 in the benchmark scenario). The core discovery tools you will use most:

| Meta-Tool | Purpose |
|-----------|---------|
| `gateway_list_servers` | List available backends |
| `gateway_list_tools` | List tools from a specific backend |
| `gateway_search_tools` | Search tools by keyword across all backends |
| `gateway_invoke` | Invoke any tool on any backend |

## Verify It Works

Check the health endpoint:

```bash
curl http://localhost:39400/health | jq .
```

> **Next release.** The behaviour below is on `main` and is not in 3.4.0.

Open the web dashboard using the link `serve` prints once at startup:

```
DASHBOARD (opens once, then remembered in this browser):
  http://127.0.0.1:39400/dashboard?bootstrap=...
```

The dashboard is admin-only, and a browser cannot send an `Authorization` header
on a navigation — that link is how you get in. See [[Web Dashboard]].

The link is printed only when authentication is enabled with a credential set
**and** the gateway is bound to loopback. A config from `mcp-gateway init`
satisfies both. With `auth.enabled: false`, or on a bind reachable from the
network, no link appears — see [[Web Dashboard]] for what to do then.

`/ui` and `/dashboard` are both live and do different jobs. `/ui` serves the
page itself, and its scripts send the credential on each data call. `/dashboard`
is the admin-only entry the link above uses: it redeems the one-time value for a
session cookie. Navigating to `/dashboard` without that cookie returns a page
saying admin is required and pointing at `/ui`.

## Native stdio Mode

The gateway can also run as a stdio subprocess (v2.9.0+), useful for direct integration with Claude Code or other MCP clients that prefer stdio transport:

```bash
mcp-gateway serve --stdio
```

In stdio mode, the gateway reads newline-delimited JSON-RPC from stdin and writes responses to stdout. All MCP methods are supported.

## Next Steps

- [[Configuration]] -- Full config reference
- [[Capabilities]] -- Add REST APIs as tools via YAML
- [[Knowledge Capabilities]] -- The `knowledge/` category
- [[Cost Governance]] -- Set up budgets and spend tracking
- [[Security]] -- Set up authentication and the security firewall
- [[Deployment]] -- Production deployment guide
