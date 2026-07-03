# Security

## Authentication

Auth is disabled by default for localhost use. Enable it for any networked deployment.

```yaml
auth:
  enabled: true
  bearer_token: "auto"
  public_paths: ["/health", "/metrics"]
```

### Bearer Token Options

| Value | Behavior |
|-------|----------|
| `"auto"` | Generate a random token (logged at startup) |
| `"env:VAR_NAME"` | Read from an environment variable |
| `"literal-value"` | Use a literal string |

### API Keys

For multi-client setups, define API keys with per-client restrictions:

```yaml
auth:
  enabled: true
  api_keys:
    - key: "env:CLIENT_A_KEY"
      name: "Client A"
      rate_limit: 100
      backends: ["tavily"]
    - key: "env:CLIENT_B_KEY"
      name: "Client B"
      backends: []  # all backends
```

### Usage

```bash
curl -H "Authorization: Bearer YOUR_TOKEN" http://localhost:39400/mcp
```

## Per-Client Tool Scopes

Control which tools each API key can access using allowlists and blocklists:

```yaml
api_keys:
  - key: "env:FRONTEND_KEY"
    name: "Frontend App"
    allowed_tools:
      - "search_*"
      - "read_*"
      - "tavily:*"

  - key: "env:BOT_KEY"
    name: "Bot"
    denied_tools:
      - "filesystem_*"
      - "exec_*"
```

**Pattern Matching:**
- `"exact_name"` -- exact match
- `"prefix_*"` -- glob pattern
- `"server:tool"` -- qualified name
- `"server:*"` -- all tools on a server

**Precedence:** Global policy denies > per-client `allowed_tools` > per-client `denied_tools` > global default.

## Session Sandboxing

Enforce per-session resource limits and access control. Sandbox profiles are checked on every tool invocation before it reaches the backend.

```yaml
sandbox:
  default_profile: strict
  profiles:
    permissive:
      max_calls: 0          # unlimited
      max_duration: 0        # no timeout
    strict:
      max_calls: 50
      max_duration: 1800     # 30 minutes
      allowed_backends:
        - search
        - knowledge
      denied_tools:
        - exec
        - shell
      max_payload_bytes: 65536
```

### Sandbox Limits

| Limit | Description | `0` means |
|-------|-------------|-----------|
| `max_calls` | Maximum tool invocations per session | Unlimited |
| `max_duration` | Wall-clock session timeout (seconds) | No timeout |
| `allowed_backends` | Backend allowlist (`null` = all) | -- |
| `denied_tools` | Tool denylist (exact match) | -- |
| `max_payload_bytes` | Max argument payload size | Unlimited |

### Enforcement

The `SandboxEnforcer` runs checks in order:
1. Session duration (cheapest, no state mutation)
2. Backend allowlist
3. Tool denylist
4. Payload size
5. Call quota (atomically incremented on success)

## TLS / mTLS

The gateway includes a built-in certificate manager:

```bash
# Generate root CA
mcp-gateway tls init-ca --cn "MCP Gateway Root CA" --out /etc/mcp-gateway/tls

# Issue server certificate
mcp-gateway tls issue-server \
  --ca-cert /etc/mcp-gateway/tls/ca.crt --ca-key /etc/mcp-gateway/tls/ca.key \
  --cn gateway.company.com --san-dns "gateway.company.com,localhost" \
  --out /etc/mcp-gateway/tls

# Issue client certificate (for mTLS)
mcp-gateway tls issue-client \
  --ca-cert /etc/mcp-gateway/tls/ca.crt --ca-key /etc/mcp-gateway/tls/ca.key \
  --cn "claude-code-agent" --out /etc/mcp-gateway/tls/clients
```

Enable mTLS in config:

```yaml
mtls:
  enabled: true
  ca_cert: /etc/mcp-gateway/tls/ca.crt
  server_cert: /etc/mcp-gateway/tls/server.crt
  server_key: /etc/mcp-gateway/tls/server.key
  require_client_cert: true
```

## Secrets Management

Secrets are resolved from OS keychain (macOS Keychain, Linux secret-service) or environment variables. Never store secrets in config files.

```yaml
# Environment variable
token: "{env.API_KEY}"

# macOS Keychain / Linux secret-tool
token: "keychain:my-secret-name"
```

## Per-User OAuth Isolation

Starting in v3.0.0, per-user OAuth isolation is the fail-closed default for
any gateway with `auth.enabled: true`. A backend that requires a per-user
OAuth identity (Gmail, Superhuman, and similar personal-account backends)
refuses a call that lacks a verified end-user identity instead of falling
back to a shared, gateway-held token. This closes a prior gap where a
shared/multi-user gateway attached one stored OAuth token per backend to
every caller's request.

Two config flags let you opt back into shared-credential behavior when it's
intentional:

```yaml
# Personal / single-operator gateway
auth:
  single_user: true
```

```yaml
# One backend intentionally shared across users (service account, team bot)
backends:
  my-backend:
    oauth:
      shared_account: true
```

Neither flag is set automatically. Multi-user detection is itself
fail-closed: more than one API key or any configured OIDC issuer overrides
`single_user: true`, since a single shared API key or bearer token can be
handed to an entire team.

Upgrading from a 2.x release backs up your existing `gateway.yaml` to
`gateway.yaml.bak.<old_version>` and prints a one-time posture notice on
first startup; no config is changed automatically. See the
[upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/main/docs/UPGRADING-3.0.md)
and [ADR-008](https://github.com/MikkoParkkola/mcp-gateway/blob/main/docs/adr/ADR-008-multi-user-oauth-isolation.md)
for the full design.

## Security Firewall

The gateway includes a bidirectional request/response scanning firewall (v2.6.0+). It runs on every tool invocation, inspecting both the arguments sent to backends and the responses returned.

### Credential Redaction

Automatically detects and redacts sensitive patterns in both directions:

- AWS access keys and secret keys
- GitHub personal access tokens
- JSON Web Tokens (JWTs)
- Generic API key patterns

Redacted values are replaced with `[REDACTED]` before reaching the AI client or backend.

### Injection Detection

Scans tool arguments for injection attempts:

- **Prompt injection** -- detects attempts to override system instructions
- **Shell injection** -- detects shell metacharacters and command chaining
- **SQL injection** -- detects SQL keywords and union/drop patterns
- **Path traversal** -- detects `../` sequences and absolute path escapes

### Configuration

```yaml
firewall:
  enabled: true
  redact_credentials: true
  detect_injections: true
  audit_log: /var/log/mcp-gateway/firewall.ndjson
  rules:
    - tool: "exec_*"
      block: true
    - tool: "filesystem_write"
      scan: [shell, path_traversal]
```

Per-tool glob rules allow fine-grained control. Audit events are logged in NDJSON format for SIEM integration.

### Performance

Firewall scanning adds less than 1 microsecond per request (measured via Criterion benchmarks).

## Cost Governance

Per-tool, per-key, and global daily budgets prevent runaway spending. See [[Cost Governance]] for full documentation.

## Best Practices

1. **Always enable auth** on networked deployments. Default bind (`127.0.0.1`) limits to localhost.
2. **On a shared or multi-user gateway, declare your OAuth posture.** Per-user OAuth isolation is the fail-closed default (v3.0.0+); set `auth.single_user: true` for a personal gateway or `oauth.shared_account: true` on a specific backend only if the sharing is intentional.
3. **Enable the firewall** for any deployment handling untrusted input. Credential redaction prevents accidental secret leakage.
4. **Use allowlists** for untrusted clients (frontend apps, bots).
5. **Use sandbox profiles** to limit session scope and prevent abuse.
6. **Use cost governance** to set daily budgets and prevent unexpected charges.
7. **Use mTLS** for zero-trust environments.
8. **Use environment variables** or keychain for secrets, never hardcode them.
9. **Keep global tool policy enabled**: `security.tool_policy.enabled: true`.
