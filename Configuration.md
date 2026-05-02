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
| Governance | `governance` | Context limits, truncation, rate limiting |
| Security Filter | `security_filter` | Regex secret redaction, engine config |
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
├── 00-server.json          # server, governance, security_filter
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

### Governance (3-Tier Pipeline)

```json
{
  "governance": {
    "soft_limit": 4000,
    "hard_limit": 24000,
    "truncation_strategy": "middle-out",
    "tfidf_query_source": "",
    "ratelimit_max_tpm": 250000,
    "ratelimit_max_rpm": 15,
    "auto_reorder_by_latency": false,
    "empty_stream_as_error": true,
    "retryable_status_codes": [429, 500, 502, 503, 504]
  }
}
```

The interceptor implements a 3-tier pipeline:
- **Tier 1** (pass-through): content below `soft_limit` runes
- **Tier 2** (engine summarization): content between `soft_limit` and `hard_limit`
- **Tier 3** (truncation + engine): content above `hard_limit`. Uses middle-out or TF-IDF strategy.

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