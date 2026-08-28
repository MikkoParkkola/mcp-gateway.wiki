# Troubleshooting

## Backend Won't Connect

### stdio backend fails to start

Test the command directly to verify it works:

```bash
npx -y @anthropic/mcp-server-tavily
```

Check the gateway logs for the actual error:

```bash
mcp-gateway --config servers.yaml --log-level debug
```

**Common causes:**
- Missing `npx`/`node` installation
- Missing API key environment variable
- Incorrect `command` path
- Backend crashes on startup (check stderr output in debug logs)

### HTTP/SSE backend unreachable

- Verify the backend server is running and listening on the configured URL
- Check that `http_url` includes the full path (e.g. `http://localhost:8080/mcp`, not just `http://localhost:8080`)
- If the backend requires auth, set `headers:` in the backend config
- Check network connectivity: `curl -v http://localhost:8080/mcp`

## Circuit Breaker Is Open

When a backend fails 5 times consecutively, the circuit breaker opens and rejects requests for 30 seconds.

Check circuit state:

```bash
curl http://localhost:39400/health | jq '.backends'
```

Adjust thresholds if needed:

```yaml
failsafe:
  circuit_breaker:
    failure_threshold: 10   # more tolerance before opening
    reset_timeout: "15s"    # shorter recovery window
```

Circuit states: `Closed` (healthy), `Open` (failing, rejecting requests), `HalfOpen` (testing recovery).

## Tools Not Appearing in Search

1. **Check backend is running**: Use `gateway_list_servers` or the health endpoint
2. **Wait for cache expiry**: Tool lists are cached (default 5 minutes). Restart the gateway or wait for cache expiry after adding new backends
3. **Check tool list**: Confirm the backend responds to `tools/list`. Some servers require initialization first
4. **Check capability loading**: For YAML capabilities, verify the file is valid:
   ```bash
   mcp-gateway cap validate capabilities/my_tool.yaml
   ```

## Debugging Requests

Enable debug logging to see every request routed through the gateway:

```bash
mcp-gateway --config servers.yaml --log-level debug
```

This shows: backend selection, tool invocations, circuit breaker state changes, retry attempts, and rate limiter decisions.

For structured JSON logs (useful for log aggregation):

```bash
MCP_GATEWAY_LOG_FORMAT=json mcp-gateway --config servers.yaml --log-level debug
```

## Capability Validation Fails

Run the validator for detailed diagnostics:

```bash
# Text output with full details
mcp-gateway cap validate capabilities/my_tool.yaml

# Or the full agent-UX linter
mcp-gateway validate capabilities/ --severity info
```

Common issues:
- Missing required fields (`fulcrum`, `name`, `description`, `schema.input`)
- Invalid `metadata.category` (must be one of the standard categories)
- Malformed parameter templates (missing closing `}`)

## Gateway Exits Before Binding

> **Next release.** The behaviour below is on `main` and is not in 3.4.0.

The gateway refuses to serve when its tools are reachable without a credential.
The startup message names which of the two conditions fired:

| condition | fix |
|---|---|
| non-loopback bind, or a `server.public_url` naming a host a proxy answers to | set a credential; see [[Security]] |
| `auth.enabled: false`, or a `public_paths` entry covering `/mcp` | same — public paths match by prefix, so `""`, `/`, `/m` and `/mcp` all count |

Where authentication terminates in front of the gateway, set
`server.allow_unauthenticated_network_bind: true`. It is logged on every start
while it remains set.

On Kubernetes the pod stops with `CreateContainerConfigError` naming a missing
Secret, and the container never starts, so there are no gateway logs to read.
Create the auth Secret the chart references first.

## Dashboard Returns 403

The dashboard and the management endpoints under `/ui/api/` are admin-only, so
they return `403` with `auth.enabled: false`. Set a credential rather than
adding `/ui` to `public_paths`. To open the dashboard in a browser, use the
bootstrap link `serve` prints once at startup — see [[Web Dashboard]].

## MCP Client Started Failing After Enabling Auth

Enabling authentication gates **every** path. Add `/mcp` to `auth.public_paths`
alongside `/health`:

```yaml
auth:
  enabled: true
  bearer_token: "<your token>"
  public_paths: ["/health", "/mcp"]
```

## Config Hot-Reload Not Working

1. Check that the gateway has read permissions on the config/capability files
2. Look for reload messages in the logs at `info` level
3. Note that `server.host` and `server.port` changes require a manual restart (a warning is logged)
4. Env files listed in `env_files:` are also watched -- verify they exist
5. A config reached through a symlink reloads when its target is edited, and
   when the link is repointed within a watched directory. Repointing it to a
   directory outside that set is a known gap ([#453](https://github.com/MikkoParkkola/mcp-gateway/issues/453))
   -- restart to pick it up

## Webhook Signature Validation Fails

1. Verify the secret is correctly set:
   ```bash
   echo $LINEAR_WEBHOOK_SECRET
   ```
2. Check the signature header matches the service (e.g. `Linear-Signature`, `X-Hub-Signature-256`)
3. Ensure the payload is sent as JSON (not form-encoded)
4. Verify `webhooks.require_signature: true` in config

## High Memory Usage

- The gateway caches tool lists and responses in memory. Check `cache.max_entries` in config
- Each stdio backend spawns a child process with its own memory footprint
- For many backends, increase `LimitNOFILE=65536` in systemd (3 file descriptors per stdio backend)

## Cost Governance Issues

### Tool blocked by budget

When a tool invocation is blocked, the response includes the budget name and current spend. Check current spend:

```bash
curl http://localhost:39400/ui/api/costs | jq .
```

Or visit `/ui#costs` in the web dashboard.

To adjust budgets, edit the `cost_governance` section in your config file. Changes apply on hot-reload.

### Spend not resetting

Daily budgets reset at midnight UTC. Check the gateway's timezone with debug logs. Per-session budgets reset when the session ends.

## Firewall False Positives

If the firewall is blocking legitimate tool arguments:

1. Check the firewall audit log (if configured): `cat /var/log/mcp-gateway/firewall.ndjson | jq .`
2. Add a per-tool rule to exempt the tool from specific checks:
   ```yaml
   firewall:
     rules:
       - tool: "my_tool"
         scan: []    # disable all scanning for this tool
   ```
3. Or disable specific detectors globally while keeping credential redaction.

## Surfaced Tools Not Appearing

1. Verify the backend is connected and healthy
2. Check for name collisions with meta-tools (surfaced tools cannot shadow meta-tools)
3. Verify routing profiles allow the backend
4. After config changes, reload via `POST /ui/api/reload` or `gateway_reload_config`

## Performance Issues

- Gateway overhead should be <2ms. If higher, check for rate limiter contention (lower `burst_size`)
- Slow responses are usually the backend, not the gateway. Check per-backend latency in metrics or debug logs
- Firewall scanning adds <1us overhead; semantic search adds <50us. Both are negligible
- Use the stats command to identify bottlenecks:
  ```bash
  mcp-gateway stats --url http://127.0.0.1:39400
  ```
- Use tool profiles to identify slow or error-prone tools: check the web dashboard or `/ui/api/status`
