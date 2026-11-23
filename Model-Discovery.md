# Model Discovery

Nenya dynamically fetches model catalogs from upstream providers at startup and on SIGHUP reload, enabling automatic discovery of custom models and reducing the need for manual registry updates.

## Discovery Process

1. **Startup/Reload** — For each configured provider with an API key, fetch `/v1/models` in parallel (10s timeout per provider, concurrency limited to 5)
2. **Provider-specific parsing** — Each provider has a dedicated parser for its response format
3. **Three-tier merge** — Discovered models are merged with the static registry (config overrides take precedence)
4. **Catalog update** — The merged catalog is used for all subsequent model resolution

## Three-Tier Model Resolution

| Priority | Source | Description |
|----------|--------|-------------|
| 1 | Config overrides | Agent model entries with explicit `provider`, `max_context`, `max_output`, or `format` fields |
| 2 | Discovered models | Models fetched from provider `/v1/models` endpoints |
| 3 | Static registry | Built-in ModelRegistry fallback for known models |

This allows:
- Custom local models (Ollama) to be discovered automatically
- Provider-specific overrides without code changes
- Graceful fallback when discovery fails

## Provider-Specific Parsing

| Provider | Endpoint | Response Format |
|----------|----------|-----------------|
| Anthropic | `api.anthropic.com/v1/models` | `{"data": [{"id": "...", "display_name": "..."}]}` |
| Gemini | `generativelanguage.googleapis.com/v1beta/models` | `{"models": [{"name": "models/...", "inputTokenLimit": ...}]}` |
| Ollama | `127.0.0.1:11434/api/tags` | `{"models": [{"name": "..."}]}` |
| OpenAI-compatible | `{provider_url}/v1/models` | `{"data": [{"id": "..."}]}` |

## Auto-Agents

When `discovery.auto_agents` is enabled, Nenya automatically generates agent definitions from discovered models:

| Agent | Filter | Strategy |
|-------|--------|----------|
| `auto_fast` | ≤32k context, ≤4k output | round-robin |
| `auto_reasoning` | reasoning + ≥128k context | fallback |
| `auto_vision` | vision capability | round-robin |
| `auto_tools` | tool_calls capability | round-robin |
| `auto_large` | ≥200k context | fallback |
| `auto_balanced` | 32k–128k context | round-robin |
| `auto_coding` | tool_calls + coding prefix | fallback |

User-defined agents take precedence over auto-generated ones.

### Configuration

```json
{
  "discovery": {
    "enabled": true,
    "auto_agents": true,
    "auto_agents_config": {
      "fast": { "enabled": true },
      "reasoning": { "enabled": true },
      "coding": { "enabled": true }
    }
  }
}
```

## Graceful Degradation

If discovery fails for any provider:
- The provider is skipped with a warning log
- Static registry models for that provider still work
- Other providers' discovered models are still used
- `/v1/models` endpoint shows only successfully discovered models

## Debug Logging

Enable `server.log_level: "debug"` to see discovery details:

```
DEBUG discovery catalog providers=[anthropic:3 gemini:5 openrouter:42]
```

## See Also

- [[Configuration]] — Discovery config section
- [[Providers]] — Provider reference
- [[Architecture]] — Model discovery internals
- `docs/REGISTRY_REFRESH.md` (repo) — the step-by-step runbook for refreshing the static model/provider registry from the public catalogs of the eight built-in providers (v0.20.0)