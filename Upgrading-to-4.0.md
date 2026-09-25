# Upgrading to 4.0

> **4.0.0 (unreleased).** Everything on this page describes the 4.0.0 release line, which has
> not shipped yet. If you run a 3.x release, none of it applies to you today.

This page summarises the breaking changes. The authoritative guide, with the reasoning and exact
error messages for each item, is
[`docs/UPGRADING-4.0.md`](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md)
on the release branch. Item numbers below match that guide. It has no items 18, 19, 20 or 36.

You can upgrade from any 3.x release. No migration edits your `gateway.yaml`. On the first
`serve` after the upgrade, the gateway prints a one-time notice to stderr that lists the changes
most likely to affect you, then records the new version so the notice does not repeat.

## Changes that stop the gateway from starting

**Items 2, 8, 12, 13, 27, 29, 30, 34, 35, 37, 38, 39 and 40 refuse the start** until the config is fixed. Item 27
refuses only for a bare `exact` grant under `fail_on_error: true`, or a `declared` known agent
with agent identity on. Item 30 refuses only for a bad `GATEWAY_ATTESTATION_MODE`. Item 37 refuses only above one declared replica. Item 38 refuses only for a credential over
plain HTTP on a network bind without mTLS. Item 39 refuses only while `server.request_timeout`
is set (or `server.max_body_size` is `0`). Item 40 refuses when a secret reference in the config
resolves to nothing; `{env.X}` templates fail the call instead.

**Item 7 fails the one backend it names**, with a warning, and the gateway starts without that
backend.

Read these first if you are upgrading a running deployment.

## All changes

| # | What changed | What to do |
|---|---|---|
| 1 | OAuth credentials are stored per issuer | Re-authorize each OAuth backend once |
| 2 | A malformed line in an `env_files` file fails startup | Fix the line the error names |
| 3 | Protocol `2024-10-07` is no longer advertised | Nothing, for clients that follow the spec |
| 4 | Rate-limited backend responses no longer trip the circuit breaker | Nothing |
| 5 | One license (PolyForm Noncommercial) covers the whole repository | Commercial users need a commercial license |
| 6 | Responses are cached only when the protocol revision is known | Send `MCP-Protocol-Version`, or `initialize` the session |
| 7 | An OAuth backend must use TLS or loopback | Put TLS in front of it, or move it to `127.0.0.1`; there is no opt-out |
| 8 | A backend that sends credentials over plain `http://` is refused at load | Use TLS, or set `allow_cleartext_credentials: true` on that backend |
| 9 | Savings estimates are gone from stats | Drop `--price`; compute cost from `total_cached_tokens` |
| 10 | Shipped probes use `/livez` and `/readyz` instead of `/health` | Repoint your own probes; `/health` still answers |
| 11 | Webhook `notify` defaults to off and reaches only callers of that backend | Add `notify: true` to webhooks that should notify sessions |
| 12 | `auth.api_keys[].name` must be non-empty and unique | Give every key its own name |
| 13 | Identity grants match on `authority` and `subject`; the `write` scope is gone | Rewrite `write` grants as `execute` |
| 14 | Cached and idempotent results are kept per caller | Nothing; expect lower cache hit rates with many keys |
| 15 | Discovery shows a caller only the tools it could call | Nothing to configure; scoped keys see fewer tools |
| 16 | `trust_caller_identity_headers` is replaced by `security.caller_identity` | Choose a mode and list your proxies, or configure Cloudflare Access |
| 17 | Key-server OIDC rules need an issuer and a verified email | Add `issuer` to every rule; pass `issuer` when revoking tokens |
| 21 | The Helm chart and the enterprise example manifests now start | Write `config.backends` as a map (`{}`) |
| 22 | The governance store location is configurable | Set `control_plane.store_dir` if the config directory is read-only |
| 23 | `logging/setLevel` over HTTP needs an admin key | Send it with an admin key, or set levels at startup |
| 24 | Backend edits notify only the callers of that backend | Nothing; a key that must hear every edit needs `backends: ["*"]` |
| 25 | Grant, policy and decision writes from the admin panel return 409 | Edit grants with `mcp-gateway identity grants`, policies in `security.*` |
| 26 | `subscriptions/listen` needs a credential and is scoped to it | Send a credential with the listen request |
| 27 | Exact agent grants name their proof source | Rewrite each bare `exact` grant as `{source: mtls, id}` or `{source: jwt, id}` |
| 28 | A modern `tools/call` without an idempotency key is admitted, unprotected | Nothing by default; set `server.idempotency_key: required` when clients send keys |
| 29 | A config key the gateway does not read fails the load | Fix the spelling of, or delete, each key the error names |
| 30 | Attestation is off by default; `enforce` and unknown modes fail startup | Set `GATEWAY_ATTESTATION_MODE=observe` to keep the audit lines |
| 31 | Tool calls with argument keys the tool's schema does not declare are refused | Set `input_schema_enforcement: standard` (or `off`) on backends that rely on open schemas |
| 32 | An API key or key-server rule with no `backends` reaches no backend | Add `backends: ["*"]`, or list the backends it needs |
| 33 | `/metrics` requires its own scrape token | Set `server.metrics_token` and give it to Prometheus in a dedicated scrape job |
| 34 | The inbound WebSocket listener is removed; `server.ws_port` fails the load | Delete `server.ws_port`; connect over HTTP (`POST /mcp`) or stdio |
| 35 | A config or env file other users can read fails the load (Unix) | `chmod 600` the file; on Kubernetes keep the chart's `fsGroup` and `defaultMode` |
| 37 | More than one replica is refused while the key server, accounts or the modern protocol is on; the Helm chart defaults to one replica and a `Recreate` rollout | Keep one replica, or turn all three off; without the chart, set `server.replicas` to your real process count |
| 38 | A credential over plain HTTP on a network bind refuses the start | Enable `mtls`, or set `server.cleartext_http` (`tls_terminated_upstream`, `cluster_internal` or `host_local_publish`) to say who protects the traffic |
| 39 | `server.request_timeout` fails the load; `server.max_body_size` now caps every route, and an oversize `/mcp` body gets HTTP 413 with JSON-RPC `-32600` | Delete `server.request_timeout` and bound calls with per-backend `timeout`; keep `max_body_size` positive, and lower it if you relied on the old 2 MiB webhook cap |
| 40 | A secret reference that resolves to nothing fails the load; an empty secret is refused; `${VAR:-text}` also applies when `VAR` is empty | Set the variable the error names, or write `${VAR:-}` (or `{env.X:-}`) where empty is intended |

## Before you upgrade

- Start the new version once against a copy of your real config and `env_files` in a throwaway
  environment. Items 2, 29 and 35 are the refusals most likely to catch a config that worked
  for months.
- Name every API key and give each one an explicit `backends` list (items 12 and 32).
- Delete `server.ws_port`, `server.request_timeout`, `backends.<name>.idle_timeout` and
  `security.identity_grants.trust_caller_identity_headers` if present (items 34, 39, 29 and 16).
- Check that every `${VAR}` and `env:` secret your enabled backends and auth settings use is set
  and non-empty in the new environment (item 40).
- Clients that matched an oversize-body error on JSON-RPC `-32700` must also handle HTTP 413
  with `-32600` (item 39).
- Set `server.metrics_token` before your next scrape (item 33).
- If the gateway binds a non-loopback address with authentication on and no mTLS, decide which
  `server.cleartext_http` value is true for your deployment (item 38).
- If you run more than one replica, turn off the key server, accounts and the modern protocol,
  or go back to one replica; on Helm, expect a brief outage on upgrade (item 37).
- Plan when each OAuth backend will re-authorize, rather than finding out on a user's first
  call (item 1).

## Rolling back

A 3.x release loads the same `gateway.yaml`, because 4.0.0 never edits it. The upgrade leaves the 3.x OAuth token
files in place, so a rollback picks them up again unless they expired in the meantime.
