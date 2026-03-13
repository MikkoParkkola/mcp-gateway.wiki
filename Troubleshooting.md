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

## Config Hot-Reload Not Working

1. Check that the gateway has read permissions on the config/capability files
2. Look for reload messages in the logs at `info` level
3. Note that `server.host` and `server.port` changes require a manual restart (a warning is logged)
4. Env files listed in `env_files:` are also watched -- verify they exist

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

## Performance Issues

- Gateway overhead should be <2ms. If higher, check for rate limiter contention (lower `burst_size`)
- Slow responses are usually the backend, not the gateway. Check per-backend latency in metrics or debug logs
- Use the stats command to identify bottlenecks:
  ```bash
  mcp-gateway stats --url http://127.0.0.1:39400
  ```
