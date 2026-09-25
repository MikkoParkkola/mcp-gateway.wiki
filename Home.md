# MCP Gateway Wiki

[![Capabilities](https://img.shields.io/badge/REST%20capabilities-100%2B-purple.svg)](https://github.com/MikkoParkkola/mcp-gateway/tree/main/capabilities)
[![Glama](https://glama.ai/mcp/servers/MikkoParkkola/mcp-gateway/badge)](https://glama.ai/mcp/servers/MikkoParkkola/mcp-gateway)
[![Quality Score](https://glama.ai/mcp/servers/MikkoParkkola/mcp-gateway/badges/score.svg)](https://glama.ai/mcp/servers/MikkoParkkola/mcp-gateway)

**Give your AI access to every tool it needs -- without burning your context window or building MCP servers.**

MCP Gateway sits between your AI client and your tools. Instead of loading hundreds of tool definitions into every request, the AI sees a compact Meta-MCP surface (14 tools minimum, 16 in the benchmark scenario) and discovers the right one on demand.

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
| Context token savings | ~89% (compact meta-tool surface vs hundreds of definitions) |
| Gateway overhead | <2ms per request |
| Startup time | ~8ms |
| Binary size | ~12-13 MB |
| Feature flags | 7 (all compile-time gated) |
| MCP protocol version | negotiates up to 2025-11-25; 2026-07-28 on stateless `POST /mcp` |

## What's New (since March 2026)

- **v4.0.0 (not yet released): four behaviour changes on upgrade.** OAuth credentials are stored per issuer, so each OAuth backend re-authorizes once; a line that cannot be parsed in a file listed under `env_files:` refuses the start instead of being skipped; protocol `2024-10-07` is no longer advertised (nothing is rejected -- it was never a revision the MCP specification defined); and rate-limited backend responses no longer count toward the error budgets or the circuit breaker. The 4.0 upgrade guide (`docs/UPGRADING-4.0.md`, published with the release) covers each one and what, if anything, you need to do. Its table lists a fifth row, the single-license change; that one is legal rather than behavioural and is described under [License](#license) below.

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
