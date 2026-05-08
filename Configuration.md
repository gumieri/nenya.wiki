# Configuration Reference

Nenya reads its configuration from a JSON file or directory (default: `/etc/nenya/`). See the [[Configuration Reference]] for full details, [[Providers]] for provider-specific settings, and [[Architecture]] for request flow.

## Environment Variables

| Variable | Effect |
|----------|--------|
| `NENYA_CONFIG_DIR` | Config root directory (default `/etc/nenya/`) |
| `NENYA_CONFIG_FILE` | Single JSON config file (takes precedence over `NENYA_CONFIG_DIR`) |
| `NENYA_SECRETS_DIR` | Secrets directory for containers (see [[Secrets]]) |

## Top-Level Sections

| Section | JSON Key | Description |
|---------|----------|-------------|
| Server | `server` | Listen address, body limits, log level |
| Context | `context` | Truncation strategy, TF-IDF relevance scoring |
| Governance | `governance` | Rate limiting, routing policy, retries, circuit breaker |
| Bouncer | `bouncer` | Regex secret redaction, engine config |
| Debug | `debug` | Profiling and debug features (pprof) |
| Prefix Cache | `prefix_cache` | Prompt cache optimization |
| Compaction | `compaction` | Text compaction, tool call pruning |
| Window | `window` | Sliding window compaction |
| Response Cache | `response_cache` | In-memory LRU cache |
| Agents | `agents` | Agent definitions with fallback chains |
| Discovery | `discovery` | Model catalog fetching, auto-agents |
| Providers | `providers` | Upstream provider registry |

## Multi-File Configuration (Directory Mode)

When `-config` points to a directory, Nenya loads all `*.json` files in sorted order and deep-merges them:

```
/etc/nenya/
├── 00-server.json          # server, context, governance, bouncer
├── 10-providers.json       # provider overrides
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
    "log_level": "info"
  }
}
```

### Context (Payload Preparation)

```json
{
  "context": {
    "truncation_strategy": "middle-out",
    "truncation_keep_first_pct": 15.0,
    "truncation_keep_last_pct": 25.0,
    "tfidf_query_source": ""
  }
}
```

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
    "routing_latency_weight": 0.0,
    "routing_cost_weight": 0.0,
    "empty_stream_as_error": true,
    "retryable_status_codes": [429, 500, 502, 503, 504]
  }
}
```

| Field | Default | Description |
|-------|---------|-------------|
| `half_open_max_requests` | `3` | Max probe requests allowed in HalfOpen circuit breaker state. Set to `1` in production to minimize traffic bursts during recovery. |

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
| `pprof_enabled` | `false` | Enable Go pprof endpoints at `/debug/pprof/` for CPU/memory profiling. Requires authentication. |

### Bouncer (Secret Redaction)

```json
{
  "bouncer": {
    "redact_preset": "credentials",
    "redact_patterns": ["..."],
    "redaction_label": "[REDACTED]",
    "fail_open": true,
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

**Note**: `soft_limit` and `hard_limit` are calculated dynamically from the selected model's `max_context` field (defaults: 4000/24000 if not available). They are not configurable directly.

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

### Providers

```json
{
  "providers": {
    "openai": {
      "url": "https://api.openai.com/v1/chat/completions",
      "auth_style": "bearer"
    }
  }
}
```

## See Also

- [[Providers]] — Full provider reference table and special behaviors
- [[Routing]] — Balanced scoring algorithm
- [[Model Discovery]] — Dynamic model catalog fetching
- [[Secrets]] — Secrets format
- [[Architecture]] — Request lifecycle and pipeline order
