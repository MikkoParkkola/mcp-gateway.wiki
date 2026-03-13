# Webhooks

External services can push events into the gateway via webhook endpoints. The gateway validates HMAC signatures, transforms payloads, and broadcasts them as MCP notifications to connected clients via SSE.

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
  rate_limit: 100              # requests per minute per endpoint
```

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

### MCP Notification Format

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/webhook",
  "params": {
    "source": "linear_integration",
    "event_type": "linear.issue.created",
    "data": {
      "issue_id": "LIN-123",
      "title": "Fix bug in authentication",
      "assignee": "Alice"
    },
    "received_at": "2026-02-19T14:30:00Z"
  }
}
```

## HMAC Signature Validation

The gateway validates signatures using HMAC-SHA256. Different services use different header formats:

| Service | Header | Format |
|---------|--------|--------|
| GitHub | `X-Hub-Signature-256` | `sha256=<hex>` |
| Linear | `Linear-Signature` | `<hex>` |
| Stripe | `Stripe-Signature` | `t=<timestamp>,v1=<hex>` |

Both `sha256=<hex>` and raw `<hex>` formats are handled automatically.

### Secret Management

```yaml
# Environment variable (recommended)
secret: "{env.LINEAR_WEBHOOK_SECRET}"

# macOS Keychain / Linux secret-tool
secret: "keychain:linear-webhook-secret"
```

## Service Setup Examples

### GitHub

1. Repository > Settings > Webhooks > Add webhook
2. Payload URL: `http://your-gateway:39401/webhooks/github/events`
3. Content type: `application/json`
4. Set secret, select events

### Linear

1. Settings > API > Webhooks
2. Create webhook: `http://your-gateway:39401/webhooks/linear/issues`
3. Set signing secret, select events

## Testing

```bash
# Without signature
curl -X POST http://localhost:39401/webhooks/linear/issues \
  -H "Content-Type: application/json" \
  -d '{"action": "created", "data": {"id": "LIN-123", "title": "Test"}}'

# With HMAC signature
secret="your_secret"
payload='{"action":"created","data":{"id":"LIN-123"}}'
signature=$(echo -n "$payload" | openssl dgst -sha256 -hmac "$secret" | cut -d' ' -f2)
curl -X POST http://localhost:39401/webhooks/linear/issues \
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
| `notify` | boolean | No | Send as MCP notification (default: true) |

## Performance

- Request handling: <10ms per webhook
- HMAC validation: ~1ms
- Payload transformation: <1ms
- Notification broadcast: ~0.1ms per client
