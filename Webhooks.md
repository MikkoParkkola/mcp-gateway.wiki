# Webhooks

External services can push events into the gateway via webhook endpoints. The gateway validates HMAC signatures, transforms payloads, and, for webhooks with `notify: true`, delivers them as SSE events to connected clients whose credential may access the capability's backend.

```
External Service  ──POST /webhooks/*──>  MCP Gateway  ──SSE notifications──>  MCP Clients
(GitHub, Linear)                         (validates,                          (Claude, etc.)
                                          transforms,
                                          routes)
```

## Gateway Config

```yaml
webhooks:
  enabled: true
  base_path: /webhooks
  require_signature: true
  rate_limit: 100              # accepted, but not enforced by the webhook handler
```

Webhook routes are served on the gateway's main listener (default port `39400`).

> **Changed in 4.0.0 (unreleased).** Webhook bodies are capped by `server.max_body_size`
> (default 10 MiB), up from the fixed 2 MiB of earlier releases. Lower it if you relied on the
> smaller cap (item 39 of the [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md)).

## Defining Webhooks

Webhooks are defined in capability YAML files:

```yaml
fulcrum: "1.0"
name: linear_integration
description: Linear webhook integration

webhooks:
  issue_updated:
    path: /linear/issues
    method: POST
    secret: "{env.LINEAR_WEBHOOK_SECRET}"
    signature_header: "Linear-Signature"
    transform:
      event_type: "linear.issue.{action}"
      data:
        id: "{data.id}"
        title: "{data.title}"
        state: "{data.state.name}"
    notify: true
```

Multiple webhooks can be defined in one capability. Webhooks hot-reload when capability files change.

## Payload Transformation

### Event Type Template

Variables use dot-notation to access nested fields:

```yaml
transform:
  event_type: "linear.issue.{action}"     # Becomes "linear.issue.created"
```

### Data Extraction

Extract specific fields from the payload:

```yaml
transform:
  data:
    issue_id: "{data.id}"
    title: "{data.title}"
    assignee: "{data.assignee.name}"
```

If no `data` mapping is specified, the entire payload is included.

If no `event_type` template is set, the event type is `webhook.<capability>.<webhook>`.

### Notification Format

Each delivered webhook is one SSE event on the client's stream. The SSE event name is the
event type, and the data is:

```json
{
  "source": "linear_integration",
  "event_type": "linear.issue.created",
  "data": {
    "issue_id": "LIN-123",
    "title": "Fix bug in authentication",
    "assignee": "Alice"
  }
}
```

The HTTP response to the sender reports `"notified": true` or `false`.

> **Changed in 4.0.0 (unreleased).** `notify` defaults to `false`; in 3.x it defaulted to `true`
> and the event reached every connected session. With `notify: true`, a session now receives the
> event only if its API key may access the capability backend (a key with `backends: ["*"]` is
> unaffected). With authentication on, a session that presented no credential receives nothing.
> Add `notify: true` to each webhook that should notify. See item 11 of the
> [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md).

## HMAC Signature Validation

The gateway validates signatures using HMAC-SHA256. Different services use different header formats:

| Service | Header | Format |
|---------|--------|--------|
| GitHub | `X-Hub-Signature-256` | `sha256=<hex>` |
| Linear | `Linear-Signature` | `<hex>` |

Both `sha256=<hex>` and raw `<hex>` formats are handled automatically. The signature is
computed over the raw request body. Timestamped schemes such as Stripe's
`t=<timestamp>,v1=<hex>` are not supported.

A signature is checked when `require_signature` is true (the default) or the webhook sets a
`secret`. The check needs both `secret` and `signature_header`; a missing one, or a secret that
resolves to an empty value, fails the request.

### Secret Management

```yaml
# Environment variable (recommended)
secret: "{env.LINEAR_WEBHOOK_SECRET}"

# macOS Keychain / Linux secret-tool
secret: "{keychain.linear-webhook-secret}"
```

## Service Setup Examples

### GitHub

1. Repository > Settings > Webhooks > Add webhook
2. Payload URL: `http://your-gateway:39400/webhooks/github/events`
3. Content type: `application/json`
4. Set secret, select events

### Linear

1. Settings > API > Webhooks
2. Create webhook: `http://your-gateway:39400/webhooks/linear/issues`
3. Set signing secret, select events

## Testing

```bash
# Without signature (only accepted with require_signature: false and no secret)
curl -X POST http://localhost:39400/webhooks/linear/issues \
  -H "Content-Type: application/json" \
  -d '{"action": "created", "data": {"id": "LIN-123", "title": "Test"}}'

# With HMAC signature
secret="your_secret"
payload='{"action":"created","data":{"id":"LIN-123"}}'
signature=$(echo -n "$payload" | openssl dgst -sha256 -hmac "$secret" | cut -d' ' -f2)
curl -X POST http://localhost:39400/webhooks/linear/issues \
  -H "Content-Type: application/json" \
  -H "Linear-Signature: $signature" \
  -d "$payload"
```

## Webhook Definition Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `path` | string | Yes | URL path (relative to base_path) |
| `method` | string | No | HTTP method (default: POST) |
| `secret` | string | No | HMAC secret (supports templates) |
| `signature_header` | string | No | Header containing signature |
| `transform` | object | No | Payload transformation config |
| `notify` | boolean | No | Deliver to connected clients (default: `false` in 4.0.0 (unreleased); `true` in 3.x) |

## Performance

- Request handling: <10ms per webhook
- HMAC validation: ~1ms
- Payload transformation: <1ms
- Notification broadcast: ~0.1ms per client
