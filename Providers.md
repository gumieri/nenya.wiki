# Providers

Nenya works with any provider implementing the OpenAI Chat Completions API (`POST /v1/chat/completions`). Additional service kinds (embeddings, TTS, STT, image generation, reranking, etc.) are declared by each provider via `ServiceKinds` and routed to the appropriate endpoint.

## Compatibility Tiers

### Tier 1: Full Adapter
Providers with custom wire formats requiring request/response transformation:

- **Anthropic** — Bidirectional OpenAI↔Anthropic format conversion
- **Gemini** — Thought signature preservation, orphaned tool_call cleanup, model aliasing
- **z.ai** — Orphaned tool message removal, user message merging
- **z.ai Coding Plan** — Same ZAIAdapter, coding-specific endpoint
### Ollama
- Local-first, optional auth
- Conservative error classification
- Models enriched via `/api/show` for accurate context limits and capabilities
- `tool_choice` field automatically stripped from requests
- Local engine lifecycle management for preloading/unloading

### Tier 2: Adapter with Tweaks
OpenAI-compatible with specific adjustments:

- **OpenRouter** — Adds `HTTP-Referer` and `X-Title` headers
- **Azure OpenAI** — Uses `api-key` header instead of `Authorization: Bearer`
- **Perplexity** — Does not support function calling (`tool_choice` stripped)
- **Cohere** — Content arrays flattened to strings
- **DeepInfra** — Standard capabilities

### Tier 3: Drop-in OpenAI-Compatible
Zero-config integration:

- **DeepSeek**, **Mistral**, **xAI**, **Groq**, **Together**, **SambaNova**, **Cerebras**, **NVIDIA**, **GitHub**, **Qwen**, **MiniMax**, **Moonshot**, **OpenCode Zen**, **z.ai Coding Plan**

## Per-Model Wire Format (`format` attribute)

Models can declare a `format` field that controls request body conversion, URL routing, and SSE response transformation independently of the provider:

| Format | Description |
|--------|-------------|
| `"openai"` (default) | OpenAI Chat Completions + standard SSE |
| `"anthropic"` | Full OpenAI → Anthropic Messages API conversion (body + SSE) |
| `"gemini"` | URL routing only (body/SSE handled by Gemini adapter) |

When `format: "anthropic"`: request sent to provider's `FormatURLs["anthropic"]`, body auto-converted, Anthropic SSE events converted to OpenAI format.

## Provider Reference Table

| Provider | Auth | Stream Options | Auto Tool Choice | Tool Calls | Reasoning | Vision |
|----------|------|----------------|------------------|------------|-----------|--------|
| **Anthropic** | `anthropic` | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Gemini** | `bearer+x-goog` | ❌ | ✅ | ✅ | ✅ | ✅ |
| **z.ai** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ |
| **z.ai Coding Plan** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Ollama** | `none` | ❌ | ✅ | ✅ | ✅ | ❌ |
| **OpenRouter** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Azure** | `api-key` | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Perplexity** | `bearer` | ❌ | ❌ | ❌ | ❌ | ✅ |
| **Cohere** | `bearer` | ❌ | ✅ | ✅ | ❌ | ✅ |
| **DeepInfra** | `bearer` | ❌ | ✅ | ✅ | ❌ | ✅ |
| **DeepSeek** | `bearer` | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Mistral** | `bearer` | ❌ | ✅ | ✅ | ✅ | ✅ |
| **xAI** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Groq** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Together** | `bearer` | ❌ | ✅ | ❌ | ✅ | ✅ |
| **SambaNova** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Cerebras** | `bearer` | ✅ | ✅ | ✅ | ✅ | ❌ |
| **NVIDIA** | `bearer` | ❌ | ❌ | ✅ | ❌ | ✅ |
| **GitHub** | `bearer` | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Qwen** | `bearer` | ✅ | ❌ | ✅ | ✅ | ❌ |
| **MiniMax** | `bearer` | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Moonshot** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ |
| **OpenCode Zen** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ |

> Wire format capabilities are **model-level** — inferred dynamically via `discovery.InferCapabilities()` from the model ID.

## Special Behaviors

### Anthropic
- Consecutive tool messages are **coalesced** into a single Anthropic user message with multiple `tool_result` content blocks
- Each `tool_call_id` validated against `tool_use` IDs in preceding assistant message; orphaned tool results dropped
- Assistant messages with `tool_calls` converted to `tool_use` content blocks (required by Anthropic API)
- Tool ID matching uses positional ID matching for client compatibility
- Whitespace-only content blocks trimmed (rejected by Anthropic API)

### Gemini
- Model name aliasing (`gemini-flash` → `gemini-2.5-flash`)
- Orphaned tool_call cleanup + thought signature cache injection
- Missing `index` field injected on `tool_calls[]`

### DeepSeek v4
- Thinking mode on by default for v4 models
- `reasoning_content` mandatory in multi-turn with tool calls
- Ignored params (`temperature`, `top_p`, etc.) stripped when thinking enabled
- 1M context, 384K max output

### z.ai (Zhipu)

z.ai has two provider variants:

| Variant | Provider Name | Endpoint URL |
|---------|---------------|--------------|
| **Standard** | `zai` | `https://api.z.ai/api/paas/v4/chat/completions` |
| **Coding Plan** | `zai-coding-plan` | `https://api.z.ai/api/coding/paas/v4/chat/completions` |

Both variants share the same `ZAIAdapter` at runtime, providing identical request sanitization and error classification. They differ only in endpoint URL.

**Key differences from `zai`:**
- `zai-coding-plan` does **not** include thinking mode auto-activation or model-specific temperature defaults at the spec level (no `SanitizeRequest` hook)
- The validation endpoint (`/v1/models`) is shared between both variants

**Request sanitization (both variants):**
- Orphaned tool message removal
- Consecutive user message merging
- User bridge insertion between consecutive assistant messages
- Thinking mode auto-activation for reasoning-capable models — **`zai` only**
- Model-specific temperature defaults (GLM-4.6/4.7 → 1.0) — **`zai` only**

### OpenCode Zen
- Multi-format gateway — Claude models auto-convert to Anthropic wire format
- Supports both `format: "openai"` and `format: "anthropic"` per model

### Ollama

- Models enriched via `/api/show` for accurate context limits and capabilities
- `tool_choice` field automatically stripped from requests
- Local engine lifecycle management for preloading/unloading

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

## Multi-Account Keys

Providers support multiple API keys with LRU-based selection per model. Configured via `provider_keys` in secrets with account arrays. See [[Configuration]] for details.

## Auth Styles Reference

| Style | Header(s) | Used By |
|-------|-----------|---------|
| `bearer` | `Authorization: Bearer <key>` | OpenAI, DeepSeek, Groq, Together, SambaNova, Cerebras, GitHub, z.ai, z.ai Coding Plan, Mistral, xAI, Perplexity, Cohere, DeepInfra, Moonshot, Qwen, MiniMax |
| `bearer+x-goog` | Both `Authorization: Bearer` + `x-goog-api-key` | Gemini |
| `anthropic` | `x-api-key: <key>` + `anthropic-version: 2023-06-01` | Anthropic |
| `azure` | `api-key: <key>` | Azure OpenAI |
| `none` | (no auth) | Ollama |

## See Also

- [[Configuration]] — Provider config section
- [[Model Discovery]] — Dynamic model catalog fetching
- [[Architecture]] — Adapter pattern and SSE pipeline
