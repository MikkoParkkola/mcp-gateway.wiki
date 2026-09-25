# Cost Governance

Control spending across your gateway with per-tool, per-key, and global daily budgets. Added in v2.6.0. Off by default.

## Overview

The budget enforcer checks every backend call before it is dispatched. Each call is priced from the cost registry. When projected daily spend crosses an alert threshold, the gateway logs a warning, attaches a warning to the result, or refuses the call.

```
Tool call ──> Cost registry (price) ──> Budget check ──> Allow / Log / Notify / Block
                                            |
                                 Daily spend counters (in memory, UTC days)
```

## Configuration

```yaml
cost_governance:
  enabled: true
  currency: USD
  budgets:
    daily: 50.00               # global daily limit; omit for unlimited
    per_key:
      "Client A": 10.00        # keyed by the API key's name
      "Client B": 25.00
    per_tool:
      "tavily_search": 5.00    # exact tool name, no globs
  alerts:                      # these three rules are the default
    - at_percent: 50
      action: log
    - at_percent: 80
      action: notify
    - at_percent: 100
      action: block
  tool_costs:                  # overrides the capability's cost_per_call
    "tavily_search": 0.005
  default_cost: 0.0            # price of a tool with no declared cost
```

> **Changed in 4.0.0 (unreleased).** A key the gateway does not read now fails the config load.
> Earlier versions of this page showed `budgets.global.daily_limit`, per-budget
> `alert_threshold`/`action` and glob patterns in `per_tool`. The gateway never read those
> keys: 3.x ignored them silently, so no budget applied, and 4.0.0 refuses the file. Use the
> shape above. If the binary was built without the `cost-governance` feature, a
> `cost_governance` block is refused as belonging to a missing feature. See [[Upgrading to 4.0]].

### Budget Hierarchy

Budgets are checked in this order. A block at any level stops the call:

1. **Per-tool budget** (`budgets.per_tool`): spend on one tool, matched by exact name
2. **Global budget** (`budgets.daily`): total daily spend across all clients and tools
3. **Per-key budget** (`budgets.per_key`): spend for one API key, matched by the key's `name`

A tool whose price is 0 skips every check.

### Alert Rules

`alerts` applies to every budget. Each rule fires when projected spend reaches `at_percent` of that budget's limit; when several rules match, the one with the highest `at_percent` wins.

| Action | Behavior |
|--------|----------|
| `log` | Log a warning at `warn` level. The call proceeds. |
| `notify` | The call proceeds, and its result carries a `_cost_warnings` field naming the spend and the limit. |
| `block` | Refuse the call with JSON-RPC error `-32003` stating the spend and the limit. |

## Pricing

A tool's price comes from, in order:

1. `cost_governance.tool_costs` in the gateway config
2. `cost_per_call` in the capability YAML
3. `cost_governance.default_cost`

```yaml
providers:
  primary:
    service: rest
    cost_per_call: 0.005    # $0.005 per invocation
```

## Dashboard

The Costs page is at `/ui#costs` in the web UI. It shows:

- **Cards**: sessions, API keys, total calls, total tokens, estimated cost (USD)
- **By API key**: 24 h tokens, 24 h cost, 7 d cost, 30 d cost, and budget
- **By session**: key, calls, tokens and estimated cost per session

The page reads `GET /ui/api/costs`, which is admin-only and exists only when the binary is built with the `cost-governance` feature:

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:39400/ui/api/costs | jq .
```

## Budget Resets

- Daily budgets reset at midnight UTC.
- Spend counters live in memory. The gateway writes a snapshot to `costs.json` in its data directory every 5 minutes and at shutdown, but the counters start from zero after a restart.

## Performance

The check is one map lookup and at most three atomic comparisons per call, with no allocation for a free tool. The v2.6.0 Criterion benchmarks measured the enforcer below 100 nanoseconds.

## Feature Flag

Cost governance is compile-time gated behind the `cost-governance` feature flag (enabled by default). To build without it:

```bash
cargo build --release --no-default-features --features webui
```
