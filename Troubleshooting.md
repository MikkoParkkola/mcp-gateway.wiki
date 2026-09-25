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
curl -H "Authorization: Bearer $ADMIN_TOKEN" http://127.0.0.1:39400/health | jq '.backends'
```

From 4.0.0 (unreleased), `/health` shows backend state only to an admin caller; others
get `status` and `version`.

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

> **Requires 3.5.0 or newer.** Earlier releases behave differently.

The gateway refuses to serve when it is **both** reachable **and** open. Either
condition alone is fine; it is the pair that stops startup. The startup message
names what fired.

| half | true when | fix |
|---|---|---|
| reachable | a non-loopback bind, or a `server.public_url` naming a host a proxy answers to | bind `127.0.0.1` and drop `public_url`, if the gateway is only for you |
| open | `auth.enabled: false` | enable auth and set a credential |
| open | a `public_paths` entry covering `/mcp` | remove that entry and give your MCP client the credential — a credential alone does not clear this |

Public paths match by prefix, so `""`, `/`, `/m` and `/mcp` all cover `/mcp`.
`/health` and `/metrics` do not.

The `open` rows describe the standard authentication path. Two other
configurations demand a credential before any tool call, and the gateway starts
on either: `mtls.enabled` with `require_client_cert` or a non-empty policy list,
and `agent_auth.enabled`.

Where authentication terminates in a proxy in front of the gateway, set
`server.allow_unauthenticated_network_bind: true`. It is logged on every start
while it remains set.

On Kubernetes this refusal appears as a crash loop: the container starts, logs
the refusal, and exits. Read the message with `kubectl logs`.

A `CreateContainerConfigError` is a different failure with a different cause —
the pod references an auth Secret that does not exist in the namespace. The
Helm chart also refuses at render time when `auth.existingSecret` is unset, so
`helm install` fails with an explicit message before anything reaches the
cluster.

## Gateway Refuses to Start, Naming an Env File

> **New in 4.0.0 (unreleased).** `Failed to parse env file
> <path> line <n>: the line is not a KEY=value assignment.` means exactly that -- fix the line the
> error names. The line's text is withheld on purpose, because env files carry secrets. In 3.x the
> same line was skipped with a warning and the gateway started anyway, so a file that "worked" for
> months can hold a bad line that never mattered until now. See [[Upgrading to 4.0]].

## Gateway Refuses to Load Its Config (4.0)

> **New in 4.0.0 (unreleased).** Several checks that used to warn, or say nothing, now
> refuse the load. The error names the key or file. The common ones:

| Error mentions | Cause | Fix |
|---|---|---|
| `Unrecognised config key(s)` | A key the gateway does not read, often a misspelling | Fix the spelling or delete the key; the error lists every one as a dotted path |
| `server.ws_port is retired` | The WebSocket listener was removed | Delete `server.ws_port`; clients use HTTP (`POST /mcp`) or stdio |
| `backends.<name>.idle_timeout is retired` | The key never had an effect | Delete it, or use `stop_when_idle_for` on a `command` backend |
| A mode and `chmod 600 <path>` | The config or an env file is readable by other users (Unix) | `chmod 600` the file; on Helm keep the chart's `fsGroup` and `defaultMode` |
| `GATEWAY_ATTESTATION_MODE` | `enforce` or an unknown value | Set `observe` or `off`, or unset it |
| An API key name | An empty or duplicate `auth.api_keys[].name` | Give every key its own name |

Each is explained in the [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md) (items 12, 29, 30, 34
and 35).

## `/metrics` Returns 401

From 4.0.0 (unreleased), `/metrics` answers only `Authorization: Bearer
<server.metrics_token>`. The admin bearer and `auth.public_paths` do not open it.
Set `server.metrics_token` (a literal or `env:VAR`) and restart; a missing `env:`
variable leaves the gateway running with `/metrics` at 401 and a warning in the log.
See [[Deployment]].

## A Key Sees No Backends or Fewer Tools (4.0)

From 4.0.0 (unreleased), an API key with no `backends` reaches no backend; add
`backends: ["*"]` for all of them. Discovery also shows each caller only the tools
it could invoke, so a scoped key sees fewer tools and smaller counts than the admin.

## Dashboard Returns 403

The dashboard and the management endpoints under `/ui/api/` are admin-only. A
caller the gateway cannot identify as the admin gets `403` on the management
endpoints, and `/ui/api/status` answers `200` with server counts, uptime and
version only, no backend names. With `auth.enabled: false` nobody is the admin, so that
is what everyone gets.

Set a credential. Adding `/ui` to `public_paths` does not help: a public path
removes the authentication check, it does not grant admin, so the dashboard
stays unusable.

On a loopback gateway, open it with the single-use link `serve` prints at
startup. On a gateway bound to the network no link is printed — open `/ui`
instead and paste the admin credential when the page asks for it. Either way,
see [[Web Dashboard]].

## MCP Client Started Failing After Enabling Auth

Enabling authentication gates **every** path, `/mcp` included.

**On a loopback-only gateway** — the single-operator default — add `/mcp` to
`auth.public_paths` alongside `/health`, which is what `mcp-gateway init` now
writes:

```yaml
auth:
  enabled: true
  bearer_token: "<your token>"
  public_paths: ["/health", "/mcp"]
```

**On a gateway reachable from the network**, do not do this — it is one of the
two conditions that stops the gateway from starting. Give the MCP client the
credential instead, as an `Authorization: Bearer <token>` header.

## Config Hot-Reload Not Working

1. Check that the gateway has read permissions on the config/capability files
2. Look for reload messages in the logs at `info` level
3. Note that changes under `server` (such as `host` and `port`) require a restart; a reload reports `restart_required`
4. From 4.0.0 (unreleased), a reload with an unknown key is refused and the running config stays in place; check the log for the error
5. Env files listed in `env_files:` are also watched -- verify they exist
6. A config reached through a symlink reloads when its target is edited, and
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

Daily budgets reset at midnight UTC, whatever the host's timezone. Budgets are global, per key and per tool; there is no per-session budget.

## Firewall False Positives

If the firewall is blocking legitimate tool arguments:

1. Check the firewall audit log (if configured with `security.firewall.audit_log`): `cat /var/log/mcp-gateway/firewall.ndjson | jq .`
2. Add a per-tool rule. Rules live under `security.firewall`; `match` is a glob on the
   tool name, and `action: allow` records findings in the audit log without blocking:
   ```yaml
   security:
     firewall:
       rules:
         - match: "my_tool"
           action: allow      # allow | warn | block
           reason: "known false positive"
   ```
   An empty or omitted `scan` list means every scan applies; it does not turn scanning off.
3. Or turn off a detector globally, such as `security.firewall.prompt_injection_detection: false`, while keeping `credential_redaction`.

## Surfaced Tools Not Appearing

1. Verify the backend is connected and healthy
2. Check for name collisions with meta-tools (surfaced tools cannot shadow meta-tools)
3. Verify routing profiles allow the backend
4. After config changes, reload via `POST /ui/api/reload` or `gateway_reload_config`

## Performance Issues

- If the gateway itself looks slow, check for rate limiting (`failsafe.rate_limit`, default 100 requests per second per backend, burst 50)
- From 4.0.0 (unreleased), a stateless request with no `MCP-Protocol-Version` header and no `initialize` is not cached, so it always reaches the backend. Send the header or reuse an initialized session (item 6)
- Slow responses are usually the backend, not the gateway. Check per-backend latency in metrics or debug logs
- Use the stats command to identify bottlenecks:
  ```bash
  mcp-gateway stats --url http://127.0.0.1:39400
  ```
  From 4.0.0 (unreleased) the underlying `gateway_get_stats` tool is admin-only and
  the command sends no credential, so on an authenticated gateway call the tool with an
  admin key instead.
- Use tool profiles to identify slow or error-prone tools: check the web dashboard or `/ui/api/status`
