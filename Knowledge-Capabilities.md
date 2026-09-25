# Knowledge Capabilities

The `knowledge/` capability category provides reference data, academic resources, and factual information. All but one are read-only (`wayback_save` writes a capture), and most require no API key.

## Available Capabilities

| Capability | Description | Auth Required |
|------------|-------------|---------------|
| `weather` | Weather forecast by location | No |
| `weather_current` | Current weather conditions | No |
| `country_info` | Country details (population, area, capital, etc.) | No |
| `public_holidays` | Public holidays by country and year | No |
| `number_facts` | Trivia and math facts about numbers | No |
| `hackernews_top` | Top stories from Hacker News | No |
| `hackernews_get_item` | Get a specific HN item by ID | No |
| `hackernews_ask` | Ask HN stories | No |
| `hackernews_show` | Show HN stories | No |
| `hackernews_user` | HN user profile | No |
| `semantic_scholar` | Academic paper search via Semantic Scholar | No |
| `github_get_repo` | GitHub repository metadata | No |
| `github_get_release` | GitHub release details | No |
| `github_search_repos` | Search GitHub repositories | No |
| `gemini_embedding` | Text embeddings via Gemini API | Yes (API key) |
| `wolfram_llm_query` | Factual and computational answers from the Wolfram\|Alpha LLM API | Yes (App ID) |
| `internet_archive_search` | Search the Internet Archive catalogue | No |
| `internet_archive_metadata` | Full metadata of an Internet Archive item | No |
| `internet_archive_changes` | Items newly added to a collection or query | No |
| `wayback_availability` | Closest Wayback Machine snapshot of a URL | No |
| `wayback_cdx` | Full capture history of a URL from the Wayback CDX index | No |
| `wayback_save` | Capture a URL into the Wayback Machine (not read-only) | Yes (Internet Archive S3 keys) |

## Zero-Config Capabilities

Most knowledge capabilities work immediately with no API key. They use public APIs:

- **Open-Meteo** -- weather forecasts and current conditions
- **REST Countries** -- country information
- **Nager.Date** -- public holidays
- **Numbers API** -- number trivia
- **Hacker News Firebase API** -- HN stories and users
- **Semantic Scholar API** -- academic paper search (free tier, rate-limited)
- **GitHub REST API** -- public repository and release data (unauthenticated rate limit)
- **Internet Archive** -- catalogue search, item metadata and Wayback Machine lookups

## Usage Examples

The examples use `server="gateway"`, the default name of the capability backend (`capabilities.name` in the config). Use your own name if you changed it.

### Weather

```
gateway_search_tools(query="weather forecast")
gateway_invoke(server="gateway", tool="weather", arguments={"location": "Helsinki"})
```

### Academic Search

```
gateway_search_tools(query="academic paper search")
gateway_invoke(server="gateway", tool="semantic_scholar", arguments={"query": "transformer attention mechanism"})
```

### Country Information

```
gateway_invoke(server="gateway", tool="country_info", arguments={"name": "Finland"})
```

## Adding Knowledge Capabilities

To add a new knowledge capability, create a YAML file in `capabilities/knowledge/`:

```yaml
fulcrum: "1.0"
name: my_knowledge_tool
description: Short description for search

schema:
  input:
    type: object
    properties:
      query:
        type: string
        description: Search query
    required: [query]

providers:
  primary:
    service: rest
    cost_per_call: 0
    timeout: 15
    config:
      base_url: https://api.example.com
      path: /v1/search
      method: GET
      params:
        q: "{query}"

cache:
  strategy: exact
  ttl: 3600

auth:
  required: false

metadata:
  category: knowledge
  tags: [reference, search]
  cost_category: free
  execution_time: fast
  read_only: true
```

Drop the file into the directory and it hot-reloads within ~500ms. No gateway restart needed.

## Related Pages

- [[Capabilities]] -- Full capability system documentation
- [[Configuration]] -- Hot reload and capability directory settings
