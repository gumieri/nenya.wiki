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

Nenya supports the `format` attribute on model entries, enabling per-model wire format routing independent of the provider. This is useful for multi-format gateways like OpenCode Zen that serve models from different API families through a single provider endpoint.

| Format | Description | Request Body | Response SSE |
|--------|-------------|--------------|--------------|
| `"openai"` (default) | OpenAI Chat Completions + standard SSE | Passthrough | Passthrough |
| `"anthropic"` | Anthropic Messages API | OpenAI → Anthropic conversion | Anthropic → OpenAI conversion |
| `"gemini"` | Gemini API | URL routing only | See note |

> Gemini format conversion is handled by the existing Gemini provider adapter. Setting `format: "gemini"` on a model only affects URL routing (selects the Gemini endpoint from `FormatURLs["gemini"]`).

When a model has `format: "anthropic"`:
1. **URL routing**: The request is sent to the provider's `FormatURLs["anthropic"]` endpoint
2. **Body conversion**: The OpenAI-format request is automatically converted to Anthropic Messages API format
3. **Response transformation**: Anthropic SSE events are converted to OpenAI SSE format

Providers can declare multiple format endpoints via `format_urls` in their registry entry:
```json
{
  "providers": {
    "zen": {
      "url": "https://opencode.ai/zen/v1/chat/completions",
      "format_urls": {
        "anthropic": "https://opencode.ai/zen/v1/messages"
      }
    }
  }
}
```

## Provider Reference Table

| Provider | Auth | Stream Options | Auto Tool Choice | Content Arrays | Tool Calls | Reasoning | Vision |
|----------|------|----------------|------------------|----------------|------------|-----------|--------|
| **Anthropic** | `anthropic` | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ |
| **Gemini** | `bearer+x-goog` | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **z.ai** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **z.ai Coding Plan** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Ollama** | `none` | ❌ | ✅ | ❌ | ✅ | ✅ | ❌ |
| **OpenRouter** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Azure** | `api-key` | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Perplexity** | `bearer` | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ |
| **Cohere** | `bearer` | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ |
| **DeepInfra** | `bearer` | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ |
| **DeepSeek** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Mistral** | `bearer` | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **xAI** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Groq** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Together** | `bearer` | ❌ | ✅ | ✅ | ❌ | ✅ | ✅ |
| **SambaNova** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Cerebras** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| **NVIDIA** | `bearer` | ❌ | ❌ | ✅ | ✅ | ❌ | ✅ |
| **GitHub** | `bearer` | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Qwen** | `bearer` | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ |
| **MiniMax** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Moonshot** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **OpenCode Zen** | `bearer` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

> Wire format capabilities are **model-level** — inferred dynamically via `discovery.InferCapabilities()` from the model ID.

## Special Behaviors

### Anthropic
- Consecutive tool messages are **coalesced** into a single Anthropic user message with multiple `tool_result` content blocks
- Each `tool_call_id` validated against `tool_use` IDs in preceding assistant message; orphaned tool results dropped
- Assistant messages with `tool_calls` converted to `tool_use` content blocks (required by Anthropic API)
- Tool ID matching uses positional ID matching for client compatibility
- Whitespace-only content blocks trimmed (rejected by Anthropic API)

### Gemini
- Model name aliasing (`gemini-flash` → `gemini-3-flash`)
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


### GPT-5.6

OpenAI GPT-5.6+ models have distinct behaviors for caching and multistep reasoning:
- **Cache breakpoints**: GPT-5.6+ requests get explicit `prompt_cache_breakpoint` markers on the stable prefix (second-to-last message block). `openai_mode: "explicit"` also sets `prompt_cache_options`; `implicit` (default) only sets the block breakpoint.
- **Max tokens**: Up to 212,864. Note: when using explicit breakpoints, `prompt_cache_options.max_tokens` should stay below the model's max (212,864).

### Z.AI (Zhipu)

Z.AI (GLM models) implements caching and thinking-oriented defaults:
- **Cached tokens**: Z.AI returns cache usage in `usage.prompt_tokens_details.cached_tokens` (nested format). This is mapped to cache-hit token accounting (see [[Caching]]).
- **Temperature**: GLM-4.6/4.7 default to `1.0` (vs Nenya's global `0.7`) — implemented in the Z.AI transformer.
- **Thinking**: `type: enabled` thinking injection with `clear_thinking: false` for GLM reasoning models.

### xAI

xAI (Grok models) supports reasoning effort configuration:
- **Reasoning effort**: For reasoning-capable Grok models (e.g., grok-4.3 with `thinking.levels` configured), Nenya injects `reasoning_effort: "medium"` by default when the client does not set one. Accepted values: `low`, `medium`, `high`, `none`.

### OpenAI

OpenAI supports prompt caching on request bodies with stable prefixes:
- **Prompt cache key**: For OpenAI, Nenya injects a deterministic `prompt_cache_key` (SHA256 of agent:model, first 16 hex chars) to keep the cached block stable. Client-supplied keys are preserved.
- **GPT-5.6+ breakpoints**: see GPT-5.6 section above.

### Anthropic (Streaming)

Summary of streaming-specific behaviors for Anthropic:
- **Cache_control injection**: `cache_control` markers on system/tools/messages via `prefix_cache` (see [[Configuration]]).
- **Adaptive thinking**: newer Anthropic models map `reasoning_effort` to a thinking budget range (`budgetForEffort`).
- **Token counting**: `prompt_tokens = cache_read + cache_creation + input`; per-TTL creation breakdowns (`ephemeral_5m`, `ephemeral_1h`) and `iterations` array captured.
- **Refusal skip**: streaming cache skip for `refusal`/`content_filter` stop reasons.
- **529**: non-standard `529` (Provider Overloaded) treated as retryable, like 429.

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

## Multi-Account Key Selection

Providers support multiple API keys with **LRU-based selection per model**. When a provider is configured with multiple accounts, the gateway selects the least-recently-used key for each model, distributing load and providing automatic failover on rate limits or errors.

Configured via the `accounts` field in provider config (not `provider_keys` in secrets):

```json
{
  "providers": {
    "openai": {
      "accounts": [
        {"id": "acct-1", "type": "apikey", "credential": "sk-..."},
        {"id": "acct-2", "type": "apikey", "credential": "sk-..."}
      ]
    }
  }
}
```

Key behaviors:
- **LRU rotation**: The account used longest ago is selected first
- **Per-model tracking**: Selection is independent per model
- **Error classification**: Rate-limited accounts are cooled down, not retried
- **Exponential backoff**: Accounts with persistent errors get progressively longer cooldowns
- **Graceful degradation**: Falls back to legacy `provider_keys` path when no accounts configured.

## Capabilities Architecture

Nenya uses a two-layer capabilities system:

### Provider-Level: Service Kinds

Each provider declares which endpoint types it supports via `ProviderSpec.ServiceKinds`:

| Service Kind | Endpoint |
|-------------|----------|
| `ServiceKindLLM` | `/v1/chat/completions` |
| `ServiceKindEmbedding` | `/v1/embeddings` |
| `ServiceKindTTS` | `/v1/audio/speech` |
| `ServiceKindSTT` | `/v1/audio/transcriptions` |
| `ServiceKindImage` | `/v1/images/generations` |
| `ServiceKindRerank` | `/v1/rerank` |

### Model-Level: Wire Format Capabilities

Model-specific features are inferred dynamically from model IDs via `discovery.InferCapabilities()` and stored in `ModelMetadata`:

| Capability | Description |
|------------|-------------|
| `CapToolCalls` | Model supports function/tool calling |
| `CapReasoning` | Model returns reasoning tokens (`reasoning_content` field) |
| `CapVision` | Model accepts image inputs |
| `CapAudio` | Model supports audio (TTS/STT endpoints) |
| `CapContentArrays` | Model supports complex content arrays |
| `CapStreamOptions` | Model supports `stream_options.include_usage` |
| `CapAutoToolChoice` | Model supports `tool_choice: "auto"` |

These are used for routing decisions, request sanitization, fallback scoring, and `/v1/models` metadata.

## Model Discovery Support

Nenya automatically fetches model catalogs from configured providers at startup and on SIGHUP reload:

| Provider | Discovery Support | Endpoint | Response Format |
|----------|-------------------|----------|-----------------|
| **Anthropic** | Full | `api.anthropic.com/v1/models` | `{"data": [{"id": "..."}]}` |
| **Gemini** | Full | `generativelanguage.googleapis.com/v1beta/models` | `{"models": [{"name": "models/...", "inputTokenLimit": ...}]}` |
| **Ollama** | Full | `127.0.0.1:11434/api/tags` | `{"models": [{"name": "..."}]}` |
| **OpenAI-compatible** | Full | `{provider_url}/v1/models` | `{"data": [{"id": "..."}]}` |
| **Others** | Default | Derived from chat endpoint | OpenAI format fallback |

Models are merged with the static registry using three-tier priority (config overrides > discovered > static).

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
