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
| `metadata.category` | One of: knowledge, search, finance, geo, entertainment, utility, communication, food |

### Parameter Substitution

Use `{param_name}` in provider config to reference input parameters:

```yaml
params:
  symbol: "{stock_symbol}"
  token: "{env.API_KEY}"
```

Supports: `{param}` (input params), `{env.VAR}` (environment variables), `{keychain.name}` (OS keychain).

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

The gateway ships with 42+ starter capabilities. 25 work with zero configuration:

| Category | Tools | Source |
|----------|-------|--------|
| Knowledge | Weather, Wikipedia, country info, holidays, timezones | Open-Meteo, Wikipedia, etc. |
| Developer | npm, PyPI, GitHub search, QR codes, UUIDs | Public APIs |
| News | Hacker News, Reddit | Public APIs |
| Finance | SEC EDGAR filings | US Gov (free) |
| Geo | Geocoding, reverse geocoding | OpenStreetMap |
| Reference | Book search, air quality | Open Library, OpenAQ |

Plus 17 more with free-tier API keys (Brave Search, stock quotes, movies, recipes, etc.).
