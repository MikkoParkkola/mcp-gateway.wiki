# MCP Gateway Wiki

[![Capabilities](https://img.shields.io/badge/REST%20capabilities-100%2B-purple.svg)](https://github.com/MikkoParkkola/mcp-gateway/tree/main/capabilities)
[![Glama](https://glama.ai/mcp/servers/MikkoParkkola/mcp-gateway/badge)](https://glama.ai/mcp/servers/MikkoParkkola/mcp-gateway)
[![Quality Score](https://glama.ai/mcp/servers/MikkoParkkola/mcp-gateway/badges/score.svg)](https://glama.ai/mcp/servers/MikkoParkkola/mcp-gateway)

**Connect unlimited MCP servers, tools and APIs to your AI at a fixed context cost.**

MCP Gateway is a single self-hosted Rust binary between an AI client and its tools. It works as a Model Context Protocol proxy, an MCP server aggregator and an MCP protocol version bridge behind one endpoint. Connect as many MCP servers and REST APIs as you like. The client still sees a small fixed set of meta-tools (9 minimum, 11 in the README benchmark scenario, counted for an administrator) and finds backend tools on demand, so the tool list stays the same size when the catalog behind it grows.

The arithmetic is the point. A tool definition costs roughly 150 tokens of context in every request, so 100 tools loaded up front cost about 15,000 tokens before the conversation starts, and the bill grows with every server you add. The gateway surface costs about 1,100 schema tokens on the first request whether it fronts ten tools or ten thousand. Those two numbers come from the script `benchmarks/token_savings.py --scenario readme` in the repository, and [Benchmarks](https://github.com/MikkoParkkola/mcp-gateway/blob/main/docs/BENCHMARKS.md) shows its working. What a completed task costs end to end is a separate measurement, covered in the FAQ below.

## Quick Links

| Page | Description |
|------|-------------|
| [[Getting Started]] | Installation, first config, client setup |
| [[Configuration]] | Full config reference with all options and defaults |
| [[Capabilities]] | YAML capability system, OpenAPI import, community registry |
| [[Knowledge Capabilities]] | The `knowledge/` category: weather, academic, reference data |
| [[Architecture]] | System diagram, module map, data flow |
| [[Security]] | Authentication, firewall, tool scopes, session sandboxing, mTLS |
| [[Cost Governance]] | Per-tool, per-key, daily budgets with alert thresholds |
| [[Webhooks]] | Receive events from GitHub, Linear, Stripe, etc. |
| [[Web Dashboard]] | Built-in UI at `/ui`, `/dashboard`, and `/ui#costs` |
| [[Deployment]] | Docker, systemd, TLS, reverse proxy, monitoring |
| [[Troubleshooting]] | Common issues and debugging tips |
| [[Upgrading to 4.0]] | Breaking changes in 4.0.0 (unreleased) and what to do about each |

## Key Numbers

| Metric | Value |
|--------|-------|
| Built-in capabilities | 100+ across 16 categories |
| Tool schemas in context | ~1,100 tokens for 11 meta-tools vs ~15,000 for 100 tool definitions (modeled, before discovery; not the cost of a completed task) |
| Startup time | ~8ms |
| Binary size | ~12-13 MB |
| Feature flags | 9 on by default, plus opt-in `spec-preview` and `runtime-substrate` (all compile-time gated) |
| MCP protocol version | negotiates up to 2025-11-25; 2026-07-28 on stateless `POST /mcp` |

## What's New (since March 2026)

- **v4.0.0 (unreleased): breaking changes on upgrade.** The upgrade guide lists more than thirty items. Several refuse a config that 3.x accepted: a config key the gateway does not read, `server.ws_port` (the inbound WebSocket listener is gone), an API key without a unique name, and a config or env file other users can read. `/metrics` needs its own scrape token, and an API key with no `backends` now reaches no backend. [[Upgrading to 4.0]] lists every item with its fix. The single-license change is described under [License](#license) below.

- **v3.0.0: Per-user OAuth isolation is now the fail-closed default** for gateways with `auth.enabled: true`. A backend requiring per-user OAuth identity refuses a call lacking one instead of serving a shared, gateway-held token. See [[Security]] and the [upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/main/docs/UPGRADING-3.0.md) if you're running a shared or multi-user gateway.
- **100+ capabilities** across 16 categories (was 42). New categories: knowledge, media, infrastructure, security, search, developer, google, linear, productivity, automation, verification.
- **Cost Governance** -- per-tool, per-key, daily budgets with log/notify/block thresholds. Dashboard at `/ui#costs`.
- **Security Firewall** -- credential redaction, prompt injection detection, shell/SQL/path traversal scanning.
- **Surfaced Tools** -- pin high-value tools directly in `tools/list` for one-hop invocation.
- **Tool Profiles** -- usage analytics per tool with latency histograms and error trends.
- **Semantic Search** -- TF-IDF ranked search across all tool names and descriptions.
- **Tool Annotations** -- MCP 2025-11-25 `readOnlyHint`, `destructiveHint`, `openWorldHint`.
- **"Did You Mean?"** -- Levenshtein-based typo correction on tool names.
- **Native stdio transport** -- `mcp-gateway serve --stdio` for direct Claude Code subprocess use.
- **OpenAPI import** -- `mcp-gateway cap import spec.yaml` to generate capabilities from OpenAPI specs.
- **Glama.ai registry** -- TDQS quality score badge, author verification metadata.
- **SEP-1821/1862** (opt-in) -- filtered `tools/list` and deferred `tools/resolve`.

## Frequently asked questions

**What is MCP Gateway?**
A self-hosted gateway that puts many MCP servers and REST APIs behind one MCP endpoint. The client gets a small set of tools for finding and calling backend tools instead of every backend definition.

**Is it an MCP proxy or an MCP server aggregator?**
Both. It proxies MCP traffic to backend servers and aggregates their tools behind one endpoint.

**Which MCP protocol versions does it support?**
2026-07-28, 2025-11-25, 2025-06-18, 2025-03-26 and 2024-11-05. A client and a backend on different revisions can make ordinary tool calls through it. The bridge has limits: a 2026 backend's mid-call questions (`elicitation/create`, `sampling/createMessage`, `roots/list`) reach an older client, but an older backend's own mid-call requests are not relayed, and the relay runs only on calls the gateway dispatches itself, only for request types the client declared.

**Does it save tokens?**
It keeps backend tool definitions out of the client's tool list, at a fixed schema cost of about 1,100 tokens on the first request (modeled; `benchmarks/token_savings.py`). A completed task is a different measurement: a small live-agent benchmark found no completed-task token saving, because the extra search step costs tokens of its own. Both numbers, with the scripts and configuration behind them, are in [Benchmarks](https://github.com/MikkoParkkola/mcp-gateway/blob/main/docs/BENCHMARKS.md).

**Which clients work with it?**
Any client that speaks MCP over stdio or streamable HTTP. The setup wizard and `mcp-gateway setup export` write client configuration for Claude Code, Claude Desktop, Cursor, Zed, Continue.dev and Codex.

**Is it free?**
Free for personal and noncommercial use. See [License](#license).

## Resources

- [GitHub Repository](https://github.com/MikkoParkkola/mcp-gateway)
- [Changelog](https://github.com/MikkoParkkola/mcp-gateway/blob/main/CHANGELOG.md)
- [Releases](https://github.com/MikkoParkkola/mcp-gateway/releases)
- [Glama.ai Server Page](https://glama.ai/mcp/servers/MikkoParkkola/mcp-gateway)
- [MCP Protocol Specification](https://modelcontextprotocol.io/)

## License

mcp-gateway is licensed under [PolyForm Noncommercial
1.0.0](https://github.com/MikkoParkkola/mcp-gateway/blob/main/LICENSES.md). From v4.0.0 this
single license covers the whole repository; the earlier MIT-licensed core and its per-file
carve-out were retired. Commercial use requires a separate license — see
[COMMERCIAL.md](https://github.com/MikkoParkkola/mcp-gateway/blob/main/COMMERCIAL.md).
