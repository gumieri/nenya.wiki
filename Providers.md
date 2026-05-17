# Providers

Nenya works with any provider implementing the OpenAI Chat Completions API (`POST /v1/chat/completions`). Additional service kinds (embeddings, TTS, STT, image generation, reranking, etc.) are declared by each provider via `ServiceKinds` in `internal/providers/kinds.go` and routed to the appropriate endpoint.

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

| Provider | Auth | Service Kinds | Notes |
|---|---|---|---|
| Anthropic | `anthropic` | `llm` | Full OpenAI↔Anthropic format conversion |
| Gemini | `bearer+x-goog` | `llm` | Thought signature preservation, orphaned tool_call cleanup |
| z.ai | `bearer` | `llm` | Zhipu GLM - supports thinking mode |
| Ollama | `none` | `llm` | Local-first, conservative error classification |
| OpenRouter | `bearer` | `llm` | Aggregator gateway |
| Azure | `api-key` | `llm` | Azure OpenAI endpoint |
| Perplexity | `bearer` | `llm, webSearch` | Web search integration |
| Cohere | `bearer` | `llm, rerank` | Content arrays flattened to strings |
| DeepInfra | `bearer` | `llm` | OpenAI-compatible |
| DeepSeek | `bearer` | `llm` | Requires `reasoning_content` on assistant messages |
| Mistral | `bearer` | `llm` | OpenAI-compatible |
| xAI | `bearer` | `llm` | OpenAI-compatible |
| Groq | `bearer` | `llm` | OpenAI-compatible |
| Together | `bearer` | `llm` | OpenAI-compatible |
| SambaNova | `bearer` | `llm` | OpenAI-compatible |
| Cerebras | `bearer` | `llm` | OpenAI-compatible |
| NVIDIA | `bearer` | `llm` | OpenAI-compatible |
| GitHub | `bearer` | `llm` | GitHub Models |
| OpenAI | `bearer` | `llm, embedding, tts, stt, image, imageToText` | Full OpenAI suite |

**Note**: Wire format capabilities (`stream_options`, `tool_calls`, `reasoning`, `vision`, `content_arrays`, `auto_tool_choice`) are **model-level** — inferred dynamically at runtime via `discovery.InferCapabilities()` from the model ID. See [[Model Discovery]] for details.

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