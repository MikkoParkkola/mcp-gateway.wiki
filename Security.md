# Security

## Authentication

> **Requires 3.5.0 or newer.** Earlier releases behave differently.

`mcp-gateway init` generates an admin credential for a new install and writes it
into `gateway.yaml`, together with the `public_paths` entries that keep tool
calls working. An upgrade does **not** rewrite an existing config, so a gateway
configured before this change keeps whatever it had.

```yaml
auth:
  enabled: true
  bearer_token: "<generated>"    # the literal credential, written in full
  single_user: true
  public_paths: ["/health", "/mcp"]
```

Turning authentication on gates **every** path, `/mcp` included. `init` adds
`/mcp` to `public_paths` so the MCP client you already configured keeps working
without being reconfigured. It is a convenience, not a requirement: a client
that sends the credential as an `Authorization: Bearer` header needs no public
`/mcp`, and on a gateway reachable from the network that entry is one of the two
conditions that stop the gateway from starting.

> **Changed in 4.0.0 (unreleased).** A public `/mcp` no longer admits an anonymous
> `subscriptions/listen` stream: it gets HTTP 401. Other methods on a public `/mcp` are unchanged.
> `logging/setLevel` needs an admin key on `/mcp` and `/mcp/{name}`, and with authentication off it
> is refused to every HTTP caller. See items 23 and 26 of the
> [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md).

### Two rules that can stop the gateway from starting

**Server management requires a credential.** With `auth.enabled: false`,
`gateway_kill_server`, `gateway_revive_server`, `gateway_reload_config` and
`gateway_reload_capabilities` are unavailable to HTTP callers, and `/dashboard`,
the management endpoints under `/ui/api/`, and the top-level `/api/costs` return
`403`. One endpoint answers rather than refusing: `/ui/api/status` returns a
redacted summary — server counts, uptime and version, no backend names — so an
unidentified caller learns the gateway is up and nothing about what it fronts. Those four tools change the gateway for every session, and without a
credential the gateway cannot tell its operator from any other caller that
reaches the port. `gateway_set_profile` and `gateway_set_state` are not gated —
each writes only the caller's own session. Ordinary tool invocation is
unchanged, so local MCP clients are unaffected. A stdio caller is treated as
admin: the client that spawned the process could edit the config file directly.

**The gateway refuses to serve when its tools are reachable without a
credential.** *Reachable* means a non-loopback bind, or a `server.public_url`
naming a host a proxy or tunnel answers to. *Open* means authentication is off,
or an entry in `auth.public_paths` covers the `/mcp` tool surface — public paths
match by prefix, so `""`, `/`, `/m` and `/mcp` all count, while `/health` and
`/metrics` do not. A tool surface behind mTLS — `mtls.enabled` with either
`require_client_cert` or a non-empty policy list — or behind `agent_auth` is not
open either way, because neither admits a caller without a credential. The
refusal happens before the listener binds, so such a
configuration never opens a port, and the message names which condition fired.
It guards the listener, so it does not apply to stdio mode, which has no port
and reaches only the client that spawned it.

Where authentication terminates in front of the gateway — a sidecar, a service
mesh, a reverse proxy — set
`server.allow_unauthenticated_network_bind: true`. It is logged on every start
while it remains set.

### Origin validation (CWE-346)

The HTTP surface checks `Origin` and `Host` on `/mcp`. Reported by Avishai
Gonen, Pluto Security. Without it, a web page in the operator's browser could
reach the gateway's local port and call its tools with whatever credentials the
gateway holds — including via a cross-origin form POST, which triggers no
preflight. A browser form POST carries `Origin` and is refused on it. No
content-type requirement was added, because non-browser MCP clients do not
reliably send one.

### Bearer Token Options

| Value | Behavior |
|-------|----------|
| `"auto"` | Generate a random token at each start. Only a fingerprint is logged, never the token itself |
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
      backends: ["*"]  # all backends
```

> **Changed in 4.0.0 (unreleased).**
> - `"*"` is the only wildcard. A key with no `backends`, or `backends: []`, reaches **no**
>   backend; in 3.x it reached all of them. The gateway still starts and logs one warning per
>   such key (item 32).
> - Every key needs a `name` that is non-empty and unique; the name is the key's identity-grant
>   subject (`api_key:<name>`). A missing or repeated name refuses the start (item 12).
> - Response-cache entries and idempotency keys are kept per caller, so two keys no longer share
>   cached results (item 14).
> - Discovery lists only what the caller could invoke. A scoped key no longer sees other backends'
>   tools or counts, and a non-admin `/health` returns only `status` and `version` (item 15).
>
> See the [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md).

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

Earlier versions of this page documented a top-level `sandbox:` section with
per-session profiles. No released version reads that section: 3.x ignores it,
and 4.0.0 (unreleased) refuses to load a config file that contains it, because
every key must be one the gateway reads (item 29 of the
[4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md)). Remove it from your config. To limit what a
client can reach, use per-key `backends`, `allowed_tools` and `denied_tools`
(above), routing profiles, and the global `security.tool_policy`.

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

### Plain HTTP on a network bind

> **Changed in 4.0.0 (unreleased).** A gateway that accepts a credential over plain HTTP on a
> network-reachable listener refuses to start. That is: a non-loopback bind, or a
> `server.public_url` whose host is not loopback; `auth`, `agent_auth` or `key_server` enabled;
> and `mtls` off. Enable `mtls`, or set `server.cleartext_http` to say who protects the traffic:
>
> - `tls_terminated_upstream`: a reverse proxy, ingress or tunnel terminates TLS in front of the
>   gateway, and nothing else reaches its plain-HTTP port.
> - `cluster_internal`: callers reach the pod only by its Kubernetes Service name.
>   `server.public_url` must be `<svc>.<ns>.svc` or `<svc>.<ns>.svc.<cluster domain>`
>   (`server.cluster_domain`, default `cluster.local`).
> - `host_local_publish`: a container binds `0.0.0.0` and the host publishes the port on
>   `127.0.0.1` only.
>
> Any value other than `refuse` (the default) is logged at WARN on every start. The check also
> runs on reload. `allow_unauthenticated_network_bind` does not satisfy it, because it covers
> authentication, not encryption. See item 38 of the [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md).

## Backend transport security

> **Changed in 4.0.0 (unreleased).** An OAuth backend must be reached over TLS or on loopback;
> otherwise that backend fails permanently with one warning and the gateway starts without it
> (item 7). A backend that sends credentials over plain `http://` is refused at load unless it sets
> `allow_cleartext_credentials: true` (item 8).

## Caller identity and identity grants

> **Changed in 4.0.0 (unreleased).** These points refuse a 3.x config or grants file that relied
> on the old behaviour. See items 13, 16, 17 and 27 of the [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md).
>
> - `security.identity_grants.trust_caller_identity_headers` is replaced by
>   `security.caller_identity`, with `mode: off`, `trusted_proxy` (list `trusted_proxies` and an
>   `authority`) or `cloudflare_access` (`cloudflare_access.team_domain` and `audiences`, with the
>   Access JWT verified). Identity headers from any other peer get 403.
> - Grants match on `authority` and `subject`; the label is display text. The `write` scope is
>   refused: rewrite it as `execute`. A `read` grant covers capabilities marked read-only.
> - A grant bound to an exact agent names its proof source:
>   `agent: !exact {source: mtls, id: ...}` or `{source: jwt, id: ...}`.
> - Every key-server rule (`key_server.policies[].match`) needs an `issuer`, email and domain
>   rules need a verified email, and `DELETE /auth/tokens` needs `issuer` as well as `subject`.
> - Grants are managed in the grants file with `mcp-gateway identity grants`; the admin panel's
>   grant and policy writes answer 409 (item 25).

## Secrets Management

Secrets are resolved from OS keychain (macOS Keychain, Linux secret-service) or environment variables. Never store secrets in config files.

```yaml
# Environment variable
token: "{env.API_KEY}"

# macOS Keychain / Linux secret-tool
token: "{keychain.my-secret-name}"
```

> **Changed in 4.0.0 (unreleased).** An empty or missing secret is refused rather than sent as an
> empty credential. At load, `auth.bearer_token`, `auth.api_keys[].key`,
> `agent_auth.agents[].hs256_secret` and `key_server.admin_token` fail when empty, and a
> `${VAR}` without a default must be set and non-empty. `{env.X}` templates in capabilities,
> webhooks and credential injection resolve at call time, so the call or delivery fails instead,
> and so does a capability `auth.key` whose variable is empty. Write `${VAR:-}` or `{env.X:-}`
> where empty is intended. No error prints a secret value. See item 40 of the
> [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md) and [[Configuration]].

## Per-User OAuth Isolation

Starting in v3.0.0, per-user OAuth isolation is the fail-closed default for
any gateway with `auth.enabled: true`. A backend that requires a per-user
OAuth identity (Gmail, Superhuman, and similar personal-account backends)
refuses a call that lacks a verified end-user identity instead of falling
back to a shared, gateway-held token. This closes a prior gap where a
shared/multi-user gateway attached one stored OAuth token per backend to
every caller's request.

> **Changed in 4.0.0 (unreleased).** OAuth credentials are stored per issuer. Tokens written by 3.x
> are not migrated, and nothing is silently reused under a new key: each OAuth backend simply
> re-authenticates on its next use, once. No config change is needed. If your deployment is
> unattended, trigger each backend deliberately rather than meeting the authorization prompt on a
> user's first call. See `docs/UPGRADING-4.0.md`.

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

Redacted values are replaced with `[REDACTED:credential]` before reaching the AI client or backend.

### Injection Detection

Scans tool arguments for injection attempts:

- **Prompt injection** -- detects attempts to override system instructions
- **Shell injection** -- detects shell metacharacters and command chaining
- **SQL injection** -- detects SQL keywords and union/drop patterns
- **Path traversal** -- detects `../` sequences and absolute path escapes

### Configuration

The firewall is configured under `security.firewall` and is on by default:

```yaml
security:
  firewall:
    enabled: true
    scan_requests: true
    scan_responses: true
    credential_redaction: true
    prompt_injection_detection: true
    audit_log: /var/log/mcp-gateway/firewall.ndjson
    rules:
      - match: "exec_*"
        action: block
        reason: "no shell tools"
      - match: "filesystem_write"
        action: warn
        scan: [shell_injection, path_traversal]
```

Rules match tool names by glob, first match wins. `action` is `allow`, `warn` or
`block`; `scan` limits a rule to the named scan types (empty means all). Audit
events are logged in NDJSON format for SIEM integration.

> **Changed in 4.0.0 (unreleased).** An unknown key fails the config load (item 29). A top-level
> `firewall:` block, or the older `redact_credentials` / `detect_injections` / `tool:` / `block:`
> spellings, is refused rather than silently ignored.

### Performance

Firewall scanning adds less than 1 microsecond per request (measured via Criterion benchmarks).

## Cost Governance

Per-tool, per-key, and global daily budgets prevent runaway spending. See [[Cost Governance]] for full documentation.

## Best Practices

1. **Always enable auth** on networked deployments. Default bind (`127.0.0.1`) limits to localhost.
2. **On a shared or multi-user gateway, declare your OAuth posture.** Per-user OAuth isolation is the fail-closed default (v3.0.0+); set `auth.single_user: true` for a personal gateway or `oauth.shared_account: true` on a specific backend only if the sharing is intentional.
3. **Enable the firewall** for any deployment handling untrusted input. Credential redaction prevents accidental secret leakage.
4. **Use allowlists** for untrusted clients (frontend apps, bots).
5. **Keep config and env files private.** 4.0.0 (unreleased) refuses, on Unix, a config or `env_files` file that other users can read (item 35); `chmod 600` it.
6. **Use cost governance** to set daily budgets and prevent unexpected charges.
7. **Use mTLS** for zero-trust environments.
8. **Use environment variables** or keychain for secrets, never hardcode them.
9. **Keep global tool policy enabled**: `security.tool_policy.enabled: true`.
