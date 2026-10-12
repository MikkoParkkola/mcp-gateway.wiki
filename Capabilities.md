# Capabilities

The capability system turns any REST API into an MCP tool using a single YAML file. No code, no MCP server to build.

## YAML Schema (Fulcrum 1.0)

Every capability file follows this structure:

```yaml
fulcrum: "1.0"
name: your_capability_name
description: Short description shown in search results

schema:
  input:
    type: object
    properties:
      param1:
        type: string
        description: What this parameter controls
    required: [param1]
  output:
    type: object
    properties:
      result:
        type: string

providers:
  primary:
    service: rest
    cost_per_call: 0
    timeout: 30
    config:
      base_url: https://api.example.com
      path: /v1/endpoint
      method: GET
      params:
        q: "{param1}"

cache:
  strategy: exact
  ttl: 300

auth:
  required: false

metadata:
  category: utility
  tags: [tag1, tag2]
  cost_category: free
  execution_time: fast
  read_only: true
```

### Required Fields

| Field | Description |
|-------|-------------|
| `fulcrum` | Schema version, always `"1.0"` |
| `name` | Unique snake_case identifier |
| `description` | What the capability does |
| `schema.input` | JSON Schema for parameters |
| `providers.primary` | Provider with service type and config |
| `auth` | Whether authentication is required |
| `metadata.category` | One of: knowledge, search, finance, geo, entertainment, utility, communication, food, developer, media, infrastructure, security, productivity, automation, verification, google, linear |

### Parameter Substitution

Use `{param_name}` in provider config to reference input parameters:

```yaml
params:
  symbol: "{stock_symbol}"
  token: "{env.API_KEY}"
```

Supports: `{param}` (input params), `{env.VAR}` (environment variables), `{keychain.name}` (OS keychain).

> **Changed in 4.0.0 (unreleased).**
> - A call whose arguments carry a key that `schema.input` does not declare is refused, nested
>   objects and arrays included. A top-level `additionalProperties: true` is honoured (item 31).
> - `metadata.read_only: true` decides which identity-grant scope a call needs: `read` for a
>   read-only capability, `execute` otherwise (item 13).
> - Only a capability declared `metadata.read_only: true` is cached. An enabled `cache:` block on
>   any other capability is ignored, with one warning at load.
>
> See the [4.0 upgrade guide](https://github.com/MikkoParkkola/mcp-gateway/blob/docs/ranking-1-release-line/docs/UPGRADING-4.0.md).

## Hot Reload

Drop a YAML file into a capability directory and it is live within ~500ms. Edit or remove files and changes apply automatically. No restart needed.

## OpenAPI Import

Generate capability files from an OpenAPI 3.0/3.1 or Swagger 2.0 spec:

```bash
# Basic import
mcp-gateway cap import openapi.yaml

# With prefix and auth
mcp-gateway cap import stripe-openapi.json --prefix stripe --auth-key env:STRIPE_KEY

# Custom output directory
mcp-gateway cap import api.yaml --output capabilities/my-service
```

Each operation (path + method) generates one capability file. The importer maps:

| OpenAPI Concept | Capability Field |
|----------------|-----------------|
| `operationId` | `name` |
| `summary` / `description` | `description` |
| `servers[0].url` | `base_url` |
| Path string | `path` |
| HTTP method | `method` |
| `parameters` (query) | `params` |
| `requestBody` | Merged into `schema.input` |
| `responses.200` | `schema.output` |

### Post-Import Workflow

```bash
# 1. Validate
mcp-gateway cap validate capabilities/getuser.yaml

# 2. Test with real arguments
mcp-gateway cap test capabilities/getuser.yaml --args '{"id": "123"}'

# 3. Customize cache TTL, timeout, auth, etc.

# 4. Start the gateway
mcp-gateway -c gateway.yaml
```

## Validation and Testing

```bash
# Validate against agent-UX rules
mcp-gateway cap validate capabilities/my_tool.yaml

# Test with arguments
mcp-gateway cap test capabilities/my_tool.yaml --args '{"key": "value"}'
```

The `validate` command checks required fields, schema validity, and provider configuration. See also `mcp-gateway validate` for the full agent-UX linter with SARIF output.

## Community Registry

Browse, search, and install capabilities from the community:

```bash
# Browse the built-in registry
mcp-gateway cap registry-list

# Search by keyword
mcp-gateway cap search weather

# Install from the official repository
mcp-gateway cap install stock_quote --from-github

# Install from a community repository
mcp-gateway cap install my_tool --from-github --repo owner/repo
```

### Sharing Your Capabilities

Place your capability YAML under `capabilities/<category>/` in a GitHub repository:

```
your-repo/
  capabilities/
    finance/
      my_stock_tool.yaml
    utility/
      my_converter.yaml
```

Then others can install with:

```bash
mcp-gateway cap install my_tool --from-github --repo your-username/your-repo
```

To submit to the official registry, open a PR against the [mcp-gateway repository](https://github.com/MikkoParkkola/mcp-gateway) with your capability file under the correct category directory.

## Built-in Capabilities

The gateway ships with **125 capability YAML files** across **16 categories** (counted on the 4.0 release line):

| Category | Count | Examples |
|----------|-------|----------|
| **knowledge** | 22 | Weather, country info, holidays, Hacker News, Semantic Scholar, GitHub repos, Wayback Machine, Internet Archive |
| **google** | 21 | Gmail, Calendar, Drive, Contacts, YouTube, Tasks |
| **productivity** | 25 | GWS integrations, Notion, Jira, Salesforce, Confluence, GitHub PRs |
| **linear** | 13 | Issues, projects, teams, webhooks, comments |
| **finance** | 6 | ECB exchange rates, stock quotes, Stripe payments, PRH company registry |
| **entertainment** | 4 | Jokes, quotes, trivia, MusicBrainz |
| **media** | 10 | Audio transcription, text-to-speech, image-to-text, URL screenshots, video and avatar generation |
| **communication** | 2 | Gmail send, Slack post |
| **utility** | 3 | Random user, UUID generation, GitHub issues |
| **food** | 1 | OpenFoodFacts product lookup |
| **security** | 2 | Cisco scanner, PyGhidra reverse engineering |
| **infrastructure** | 1 | Cloudflare management |
| **search** | 1 | Trawl web extraction |
| **automation** | 6 | Desktop event bus, agent message bus (publish, subscribe, pull), agent search |
| **verification** | 2 | Metacognition, Pact contracts |
| **examples** | 6 | Tutorial capabilities (weather, GitHub, Linear, JSON-RPC) |

Many knowledge and utility capabilities require no API key at all. See [[Knowledge Capabilities]] for details on the `knowledge/` category.

### OpenAPI Import

Generate capabilities from any OpenAPI 3.0/3.1 or Swagger 2.0 spec in seconds:

```bash
mcp-gateway cap import stripe-openapi.yaml --output capabilities/ --prefix stripe
```

See the [OpenAPI Import](#openapi-import) section above for full details.
