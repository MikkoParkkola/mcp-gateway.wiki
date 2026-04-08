# Cost Governance

Control spending across your gateway with per-tool, per-key, and global daily budgets. Added in v2.6.0 (RFC-0075).

## Overview

The cost governance system tracks every tool invocation against configurable budgets. When spend approaches or exceeds a threshold, the gateway can log a warning, send a notification, or block the request entirely.

```
Tool Invocation ──> Cost Enforcer ──> Budget Check ──> Allow / Log / Notify / Block
                         |
                    Spend Ledger (in-memory, per-session and per-day)
```

## Configuration

```yaml
cost_governance:
  enabled: true
  budgets:
    global:
      daily_limit: 50.00         # USD
      alert_threshold: 0.8       # Alert at 80% of limit
      action: block              # log | notify | block
    per_key:
      "Client A":
        daily_limit: 10.00
        alert_threshold: 0.9
        action: notify
      "Client B":
        daily_limit: 25.00
        action: block
    per_tool:
      "tavily_search":
        daily_limit: 5.00
        action: block
      "stripe_*":
        daily_limit: 20.00
        action: notify
```

### Budget Hierarchy

Budgets are checked in order. A block at any level stops the invocation:

1. **Per-tool budget** -- limits spend on a specific tool (glob patterns supported)
2. **Per-key budget** -- limits spend for a specific API key / client
3. **Global budget** -- limits total daily spend across all clients and tools

### Actions

| Action | Behavior |
|--------|----------|
| `log` | Log a warning at `warn` level. Request proceeds. |
| `notify` | Log warning + send MCP notification to connected clients. Request proceeds. |
| `block` | Reject the request with a clear error message including current spend and limit. |

### Alert Thresholds

`alert_threshold` is a fraction (0.0 to 1.0) of the `daily_limit`. When spend crosses this threshold, the configured action fires even before the limit is hit. This gives operators early warning.

## Dashboard

The cost tracking dashboard is available at `/ui#costs` in the web UI. It shows:

- **Aggregate spend**: Total spend today, yesterday, trailing 7-day average
- **Per-key breakdown**: Spend per API key with progress bars against limits
- **Per-session breakdown**: Spend per active session
- **Stat cards**: Top spending tools, highest-cost clients

The dashboard data is also available programmatically:

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:39400/ui/api/costs | jq .
```

The `/ui/api/costs` endpoint is admin-only and requires the `cost-governance` feature flag.

## Cost Tracking in Capabilities

Each capability YAML declares its cost per call:

```yaml
providers:
  primary:
    service: rest
    cost_per_call: 0.005    # $0.005 per invocation
```

For capabilities with `cost_per_call: 0` (free APIs), no budget is consumed. The gateway uses this declared cost to track spend.

## Budget Resets

- **Daily budgets** reset at midnight UTC
- **Per-session budgets** reset when the session ends
- Spend data is kept in memory (not persisted across restarts)

## Performance

The cost enforcer adds less than 100 nanoseconds per request (measured via Criterion benchmarks). Budget checks use atomic operations with no locks.

## Feature Flag

Cost governance is compile-time gated behind the `cost-governance` feature flag (enabled by default). To disable:

```bash
cargo build --release --no-default-features --features webui
```
