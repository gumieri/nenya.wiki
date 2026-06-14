# Configuration Reference

Nenya reads its configuration from a JSON file or directory (default: `/etc/nenya/`). See the [[Configuration Reference]] for full details, [[Providers]] for provider-specific settings, and [[Architecture]] for request flow.

## Environment Variables

| Variable | Default | Effect |
|----------|---------|--------|
| `PORT` | `8080` | Listening port (overrides `server.listen_addr`). Validated via `net.LookupPort`. |
| `HOST` | — | Optional bind address (e.g. `127.0.0.1`). Only used when combined with `PORT`. |
| `NENYA_CONFIG_DIR` | `/etc/nenya/` | Config root directory |
| `NENYA_CONFIG_FILE` | — | Single JSON config file (takes precedence over `NENYA_CONFIG_DIR`) |
| `NENYA_SECRETS_DIR` | — | Secrets directory for containers (see [[Secrets]]) |

## Top-Level Sections

| Section | JSON Key | Description |
|---------|----------|-------------|
| Server | `server` | Listen address, body limits, log level, secure memory |
| Context | `context` | Truncation strategy, TF-IDF relevance scoring, context management |
| Governance | `governance` | Rate limiting, routing policy, retries, circuit breaker |
| Bouncer | `bouncer` | Regex secret redaction, entropy detection, engine config |
| Billing | `billing` | Per-provider billing model, quota tracking, free model detection |
| Debug | `debug` | Profiling and debug features (pprof) |
| Prefix Cache | `prefix_cache` | Prompt cache optimization |
| Compaction | `compaction` | Text compaction, tool call pruning, thought pruning |
| Window | `window` | Sliding window compaction |
| Response Cache | `response_cache` | In-memory LRU cache |
| Agents | `agents` | Agent definitions with fallback chains |
| Discovery | `discovery` | Model catalog fetching, auto-agents |
| Providers | `providers` | Upstream provider registry |

## Multi-File Configuration (Directory Mode)

When `-config` points to a directory, Nenya loads all `*.json` files in sorted order and deep-merges them:

```
/etc/nenya/
├── 00-server.json          # server, governance, bouncer, compaction
├── 10-providers.json       # provider URL or auth overrides
├── 20-agents.json          # agent definitions
└── secrets.json            # EXCLUDED (loaded via systemd credential)
```

**Merge rules**: `agents`, `providers`, `mcp_servers` merge per-key. Struct fields use last-file-wins.

## Key Configuration Blocks

### Server

```json
{
  "server": {
    "listen_addr": ":8080",
    "max_body_bytes": 10485760,
    "log_level": "info",
    "secure_memory_required": true,
    "user_agent": "nenya/1.0"
  }
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `secure_memory_required` | `true` | Require mlock-backed secure memory. `false` allows heap fallback. |

### Context (Payload Preparation)

```json
{
  "context": {
    "truncation_strategy": "middle-out",
    "truncation_keep_first_pct": 15.0,
    "truncation_keep_last_pct": 25.0,
    "tfidf_query_source": "",
    "auto_context_skip": false,
    "auto_reorder_by_latency": false
  }
}
```

The 3-tier pipeline for the last user message content:
- **Tier 1** (pass-through): content below `soft_limit`
- **Tier 2** (engine summarization): content between `soft_limit` and `hard_limit`
- **Tier 3** (truncation + engine): content above `hard_limit`. Uses middle-out or TF-IDF strategy. When TF-IDF reduces payload below `soft_limit`, engine call is skipped.

### Governance (Routing Policy)

```json
{
  "governance": {
    "ratelimit_max_tpm": 250000,
    "ratelimit_max_rpm": 15,
    "max_retry_attempts": 3,
    "half_open_max_requests": 3,
    "auto_context_skip": false,
    "auto_reorder_by_latency": false,
    "routing_strategy": "",
    "routing_latency_weight": 1.0,
    "routing_cost_weight": 0.0,
    "empty_stream_as_error": true,
    "retryable_status_codes": [429, 500, 502, 503, 504],
    "cost_mode": "balanced",
    "billing_economy_scale": 1.5,
    "billing_quality_scale": 0.0
  }
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `ratelimit_max_tpm` | `250000` | Max tokens per minute |
| `ratelimit_max_rpm` | `15` | Max requests per minute |
| `max_retry_attempts` | `3` | Max retry attempts |
| `half_open_max_requests` | `3` | Max requests in half-open state during circuit recovery |
| `auto_context_skip` | `false` | Skip context window calculation |
| `auto_reorder_by_latency` | `false` | Reorder targets by median latency with jitter |
| `routing_strategy` | `""` (latency) | `""`/`"latency"` = latency-only. `"balanced"` = weighted scoring with latency, cost, capability. |
| `routing_latency_weight` | `1.0` | Latency weight in balanced scoring |
| `routing_cost_weight` | `0.0` | Cost weight in balanced scoring |
| `max_cost_per_request` | `0` (disabled) | Maximum cost in USD per request |
| `empty_stream_as_error` | `true` | Treat zero-byte upstream responses as errors. Emits SSE error `empty_response`. |
| `auto_retry_on_context_limit` | `false` | Enable automatic retry with summarization on context-length errors |
| `retryable_status_codes` | `[429, 500, 502, 503, 504]` | **Replaces built-in defaults entirely.** Per-provider override via `providers.<name>.retryable_status_codes`. |
| `cost_mode` | `"balanced"` | Cost optimization strategy: `"economy"`, `"balanced"`, or `"quality"`. Controls cost weight scaling. |
| `billing_economy_scale` | `1.5` | Multiplier for cost weight in `"economy"` mode |
| `billing_quality_scale` | `0.0` | Multiplier for cost weight in `"quality"` mode |

### Debug

```json
{
  "debug": {
    "pprof_enabled": false
  }
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `pprof_enabled` | `false` | Enable Go pprof endpoints at `/debug/pprof/`. Requires auth. |

### Bouncer (Secret Redaction)

```json
{
  "bouncer": {
    "redact_preset": "credentials",
    "redact_patterns": ["..."],
    "redaction_label": "[REDACTED]",
    "fail_open": true,
    "entropy_enabled": false,
    "entropy_threshold": 4.5,
    "entropy_min_token": 20,
    "engine": {
      "provider": "ollama",
      "model": "qwen2.5-coder:7b"
    }
  }
}
```

The bouncer implements a 3-tier pipeline:
- **Tier 1** (pass-through): content below calculated soft limit
- **Tier 2** (engine summarization): content between soft and hard limit
- **Tier 3** (truncation + engine): content above hard limit. Uses middle-out or TF-IDF strategy.

Engine supports two forms: **agent reference** (`"engine": "summarizer"`) or **inline object** (`{"provider": "...", "model": "..."}`).

### Compaction

Text compaction applied to all message content (both string and multi-part content arrays).

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` (auto) | Master toggle. Auto-enabled when any sub-field is explicitly set to `true`. |
| `normalize_line_endings` | bool | `true` | Convert CRLF to LF |
| `trim_trailing_whitespace` | bool | `true` | Remove trailing spaces/tabs from each line |
| `collapse_blank_lines` | bool | `true` | Collapse runs of 3+ blank lines to max 2 |
| `compaction_preset` | string | `""` | Compaction preset: `"aggressive"` (all features), `"balanced"` (whitespace + JSON minify), or `"minimal"` (disabled). |
| `json_minify` | bool | `true` | Minify the final JSON body with `json.Compact` |
| `prune_stale_tools` | bool | `false` | Compact old assistant+tool response pairs into summary placeholders |
| `tool_protection_window` | int | `4` | Number of most recent messages to protect from tool call pruning |
| `prune_thoughts` | bool | `false` | Strip reasoning blocks from assistant messages to save context tokens |

Compaction runs after redaction, before engine interception. JSON minify runs at the very end of the pipeline.

### Agents

```json
{
  "agents": {
    "default": {
      "strategy": "fallback",
      "models": ["gemini-2.5-flash", "deepseek-chat"]
    },
    "build": {
      "strategy": "fallback",
      "cooldown_seconds": 60,
      "failure_threshold": 5,
      "models": [
        "gemini-2.5-flash",
        { "provider": "ollama", "model": "qwen2.5-coder:7b" }
      ]
    }
  }
}
```

Model entries support flexible selectors: plain strings (registry lookup), objects with `provider`+`model`, or regex patterns (`provider_rgx`/`model_rgx`) for dynamic catalog expansion.

### Providers

```json
{
  "providers": {
    "openai": {
      "url": "https://api.openai.com/v1/chat/completions",
      "auth_style": "bearer",
      "timeout_seconds": 30,
      "ratelimit_max_rpm": 500,
      "ratelimit_max_tpm": 2000000,
    "retryable_status_codes": [429, 500, 502, 503, 504],
    "auto_retry_on_context_limit": false
    }
  }
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `ratelimit_max_rpm` | Per-provider override for max requests per minute |
| `ratelimit_max_tpm` | Per-provider override for max tokens per minute |
| `max_retry_attempts` | Per-provider override for max retry attempts (takes precedence over global `governance.max_retry_attempts`) |
| `retryable_status_codes` | Provider-level override for retryable statuses (replaces global) |
| `format_urls` | Maps wire format to endpoint URL (e.g., `{"anthropic": "..."}`) |
| `accounts` | Multi-account credential pool with LRU selection |
| `billing` | Billing model, quota tracking, free model detection (see below) |
| `thinking` | Per-provider thinking/reasoning mode configuration |

#### Multi-Account Per-Provider Keys

For high-volume providers with multiple API keys:

```json
{
  "providers": {
    "openai": {
      "url": "https://api.openai.com/v1/chat/completions",
      "accounts": [
        { "id": "account-1", "type": "apikey", "credential": "sk-proj-xxxxx" },
        { "id": "account-2", "type": "apikey", "credential": "sk-proj-yyyyy" }
      ],
      "ratelimit_max_rpm": 500
    }
  }
}
```

**AccountPool**: LRU selection with 6 error classes, exponential backoff (±5% jitter), model-level locks. State persisted in `<provider>.accounts.json`.

#### Thinking Configuration

Configure reasoning mode per provider:

```json
{
  "providers": {
    "zai": {
      "thinking": {
        "enabled": true,
        "clear_thinking": false
      }
    }
  }
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `true` | Enable thinking mode for reasoning-capable models |
| `clear_thinking` | bool | `false` | Strip `reasoning_content` from responses to save output tokens |

> **Note:** Per-model thinking metadata (`min`, `max`, `zero_allowed`, `dynamic_allowed`, `levels`) is defined in the internal `ModelRegistry` and is **not** user-configurable via `providers.<name>.thinking`. These values are fixed per model based on upstream provider capabilities. See `docs/CONFIGURATION.md` → Model Registry for the full catalog.

Model entries can override provider defaults via `thinking` field.

### local_engine

Configuration for local Ollama model lifecycle management:

```json
{
  "local_engine": {
    "base_url": "http://127.0.0.1:11434",
    "timeout_seconds": 120,
    "max_sessions": 3,
    "auto_load": false,
    "startup_models": ["qwen2.5-coder:7b"]
  }
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `base_url` | `http://127.0.0.1:11434` | Ollama API endpoint |
| `timeout_seconds` | `120` | Per-operation timeout |
| `max_sessions` | `3` | Maximum loaded models with LRU eviction |
| `auto_load` | `false` | Automatically load models when referenced |
| `startup_models` | `[]` | Models to preload on gateway startup |

## Billing Configuration

Per-provider billing and quota tracking configuration for cost-aware routing.

### Provider Billing Config

```json
{
  "providers": {
    "openrouter": {
      "billing": {
        "model": "mixed",
        "period_hours": 730,
        "included_usd": 10.0,
        "quota_source": "headers",
        "quota_extraction": {
          "mode": "headers",
          "remaining_header": "X-RateLimit-Remaining",
          "limit_header": "X-RateLimit-Limit",
          "reset_header": "X-RateLimit-Reset"
        },
        "free_models": ["gpt-4o-mini-free"]
      }
    },
    "zai": {
      "billing": {
        "model": "credit",
        "quota_source": "api",
        "quota_url": "https://api.zai.com/v1/billing/quota",
        "quota_interval": "1h",
        "quota_timeout_seconds": 10,
        "quota_extraction": {
          "mode": "simple_json",
          "balance_path": "credits_remaining",
          "reset_field": "credits_reset_at",
          "reset_unit": "unix_seconds"
        }
      }
    }
  }
}
```

#### Billing Fields

| Field | Type | Description |
|-------|------|-------------|
| `model` | `string` | Billing model: `subscription`, `credit`, `free`, `mixed` |
| `period_hours` | `int` | Period length in hours (for period reset automation) |
| `included_usd` | `float64` | Included credit amount for computing utilization ratio |
| `balance_usd` | `float64` | Static balance (only used if `quota_source: none`) |
| `quota_source` | `string` | Quota source: `none`, `api`, `headers` |
| `quota_url` | `string` | URL to fetch quota (for `api` source) |
| `quota_interval` | `string` | Poll interval (e.g., `1h`, `30m`) |
| `quota_timeout_seconds` | `int` | Timeout for quota fetch (default 10s) |
| `quota_extraction` | `object` | Extraction config (see below) |
| `free_only` | `bool` | Strip paid models from target list (only for `model: free`) |
| `free_models` | `[]string` | Explicit list of free model IDs for scoring bonus |

#### Quota Extraction Modes

**`simple_json`** — Extract balance from JSON response:
```json
{
  "mode": "simple_json",
  "balance_path": "data.credits_remaining",
  "reset_field": "data.credits_reset_at",
  "reset_unit": "unix_seconds"
}
```

- `balance_path` — JSON pointer to balance field
- `reset_field` — JSON pointer to reset timestamp
- `reset_unit` — `unix_seconds` or `rfc3339`

**`max_from_array`** — Extract max value from array:
```json
{
  "mode": "max_from_array",
  "array_path": "data.accounts",
  "value_field": "credits_remaining",
  "value_divide_by": 100,
  "reset_field": "reset_at",
  "level_field": "tier"
}
```

- `value_divide_by` — Divide extracted value by this (e.g., cents to dollars)

**`headers`** — Extract from response headers:
```json
{
  "mode": "headers",
  "remaining_header": "X-Remaining-Credits",
  "limit_header": "X-Max-Credits",
  "reset_header": "X-Reset-Time"
}
```

### Agent Budget Config

```json
{
  "agents": {
    "my-agent": {
      "models": ["gemini-2.5-flash"],
      "budget_limit_usd": 50.0
    }
  }
}
```

The `budget_limit_usd` field enforces per-agent spend limits independent of provider-level exhaustion.

## Hot Reload

```bash
systemctl reload nenya
```

Reloads config and re-discovers model catalogs. Preserves UsageTracker, Metrics, and caches. On validation failure, continues with old config.

## Processing Pipeline Order

| Step | Action | Condition |
|------|--------|-----------|
| 1 | Response cache lookup | if enabled |
| 2 | MCP auto-search | if agent has `mcp.auto_search` |
| 3 | MCP tool injection | if agent has MCP servers |
| 4 | Prefix cache optimizations | pin system messages, sort tools |
| 5 | Agent system prompt injection | if no existing system message |
| 6 | Tier-0 regex redaction | secret patterns via `bouncer` |
| 6b | Shannon entropy redaction | if `entropy_enabled` |
| 7 | Text compaction | normalize, trim, collapse blanks |
| 8 | Stale tool call pruning | if `prune_stale_tools` enabled |
| 9 | Thought pruning | if `prune_thoughts` enabled |
| 10 | Window compaction | if enabled and threshold exceeded |
| 11 | Interceptor chain execution | Priority-ordered Redact/Entropy/TFIDF/Bouncer interceptors |
| 11b | Engine interception | 3-tier summarization with TF-IDF fallback |
| 12 | Format-aware body conversion | if model has `format: "anthropic"` |
| 13 | JSON minification | final body compaction |
| 14 | Response cache store | if enabled |
| 15 | MCP auto-save | if agent has `mcp.auto_save` (async) |

## See Also

- [[Providers]] — Full provider reference table and special behaviors
- [[Routing]] — Balanced scoring algorithm
- [[Model Discovery]] — Dynamic model catalog fetching
- [[Secrets]] — Secrets format
- [[Architecture]] — Request lifecycle and pipeline order
