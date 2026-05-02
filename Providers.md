# Providers

Nenya works with any provider that implements the OpenAI Chat Completions API endpoint (`POST /v1/chat/completions`). For the providers below, we ship built-in adapters that handle wire format differences, authentication, and error classification.

## Compatibility Tiers

### Tier 1: Full Adapter
Providers with custom wire formats requiring request/response transformation:

- **Anthropic** — Bidirectional OpenAI↔Anthropic format conversion
- **Gemini** — Thought signature preservation, orphaned tool_call cleanup, model aliasing
- **z.ai** — Orphaned tool message removal, user message merging
- **Ollama** — Local-first, optional auth, conservative error classification

### Tier 2: Adapter with Tweaks
OpenAI-compatible with specific adjustments:

- **OpenRouter** — Adds `HTTP-Referer` and `X-Title` headers
- **Azure OpenAI** — Uses `api-key` header instead of `Authorization: Bearer`
- **Perplexity** — Does not support function calling
- **Cohere** — Content arrays flattened to strings
- **DeepInfra** — Standard capabilities

### Tier 3: Drop-in OpenAI-Compatible
Zero-config integration:

- **DeepSeek**, **Mistral**, **xAI**, **Groq**, **Together**, **SambaNova**, **Cerebras**, **NVIDIA**, **GitHub**, **Qwen**, **MiniMax**, **OpenCode Zen**

## Per-Model Wire Format (`format` attribute)

Models can declare a `format` field that controls request body conversion, URL routing, and SSE response transformation independently of the provider:

| Format | Description |
|--------|-------------|
| `"openai"` (default) | OpenAI Chat Completions + standard SSE |
| `"anthropic"` | Anthropic Messages API (OpenAI → Anthropic conversion) |
| `"gemini"` | URL routing only (body/SSE handled by Gemini adapter) |

## Provider Reference Table

| Provider | Auth | Stream Options | Auto Tool Choice | Content Arrays | Tool Calls | Reasoning | Vision |
|---|---|---|---|---|---|---|---|
| Anthropic | `anthropic` | ✗ | ✓ | ✗ | ✓ | ✓ | ✓ |
| Gemini | `bearer+x-goog` | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ |
| z.ai | `bearer` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Ollama | `none` | ✗ | ✓ | ✗ | ✓ | ✓ | ✗ |
| OpenRouter | `bearer` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Azure | `api-key` | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Perplexity | `bearer` | ✗ | ✗ | ✓ | ✗ | ✗ | ✓ |
| Cohere | `bearer` | ✗ | ✓ | ✓ | ✓ | ✗ | ✓ |
| DeepInfra | `bearer` | ✗ | ✓ | ✓ | ✓ | ✗ | ✓ |
| DeepSeek | `bearer` | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ |
| Mistral | `bearer` | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ |
| xAI | `bearer` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Groq | `bearer` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Together | `bearer` | ✗ | ✓ | ✓ | ✗ | ✓ | ✓ |
| SambaNova | `bearer` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Cerebras | `bearer` | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ |
| NVIDIA | `bearer` | ✗ | ✗ | ✓ | ✓ | ✗ | ✓ |
| GitHub | `bearer` | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ |
| OpenCode Zen | `bearer` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## Adding Custom Providers

### OpenAI-Compatible (Zero Code Changes)

```json
{
  "providers": {
    "fireworks": {
      "url": "https://api.fireworks.ai/inference/v1/chat/completions",
      "auth_style": "bearer"
    }
  }
}
```

### Alien-Format (Requires Go Code)

For providers with different wire formats (Bedrock, Vertex, Cohere v1), create a new adapter file implementing `ProviderAdapter` and register it.

## Auth Styles Reference

| Style | Header(s) | Used By |
|-------|-----------|---------|
| `bearer` | `Authorization: Bearer <key>` | Most OpenAI-compatible providers |
| `bearer+x-goog` | Both `Authorization: Bearer` + `x-goog-api-key` | Gemini |
| `anthropic` | `x-api-key: <key>` + `anthropic-version: 2023-06-01` | Anthropic |
| `azure` | `api-key: <key>` | Azure OpenAI |
| `none` | (no auth) | Ollama |

## See Also

- [[Configuration]] — Provider config section
- [[Model Discovery]] — Dynamic model catalog fetching
- [[Architecture]] — Adapter pattern and SSE pipeline