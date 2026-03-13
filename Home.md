# MCP Gateway Wiki

**Give your AI access to every tool it needs -- without burning your context window or building MCP servers.**

MCP Gateway sits between your AI client and your tools. Instead of loading hundreds of tool definitions into every request, the AI gets 4 meta-tools and discovers the right one on demand.

## Quick Links

| Page | Description |
|------|-------------|
| [[Getting Started]] | Installation, first config, client setup |
| [[Configuration]] | Full config reference with all options and defaults |
| [[Capabilities]] | YAML capability system, OpenAPI import, community registry |
| [[Architecture]] | System diagram, module map, data flow |
| [[Security]] | Authentication, tool scopes, session sandboxing, mTLS |
| [[Webhooks]] | Receive events from GitHub, Linear, Stripe, etc. |
| [[Web Dashboard]] | Built-in UI at `/ui` and `/dashboard` |
| [[Deployment]] | Docker, systemd, TLS, reverse proxy, monitoring |
| [[Troubleshooting]] | Common issues and debugging tips |

## Key Numbers

| Metric | Value |
|--------|-------|
| Context token savings | ~97% (4 meta-tools vs hundreds) |
| Gateway overhead | <2ms per request |
| Startup time | ~8ms |
| Binary size | ~7 MB |
| Starter capabilities | 42 (25 zero-config) |

## Resources

- [GitHub Repository](https://github.com/MikkoParkkola/mcp-gateway)
- [Changelog](https://github.com/MikkoParkkola/mcp-gateway/blob/main/CHANGELOG.md)
- [Releases](https://github.com/MikkoParkkola/mcp-gateway/releases)
- [MCP Protocol Specification](https://modelcontextprotocol.io/)
