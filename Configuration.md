# Configuration Reference

Nenya reads its configuration from a JSON file or directory (default: `/etc/nenya/`). See [[Providers]] for the full provider reference and [[Architecture]] for request flow and internal components.

## Table of Contents

- [Environment variables](#environment-variables)
- [HTTP endpoints (summary)](#http-endpoints-summary)
- [Configuration file structure](#configuration-file-structure)
- [Top-Level Sections](#top-level-sections)
  - [Server](#server)
  - [Context](#context)
  - [Governance](#governance)
  - [Bouncer](#bouncer)
  - [Prefix Cache](#prefix-cache)
  - [Compaction](#compaction)
  - [Window](#window)
  - [Context-management decision guide](#context-management-decision-guide)
  - [Response Cache](#response_cache)
  - [Agents](#agents)
  - [Discovery](#discovery)
  - [Providers](#providers)
- [Multi-File Configuration (Directory Mode)](#multi-file-configuration-directory-mode)
- [Hot Reload](#hot-reload)

## Environment variables

| Variable            | Effect                                                                                                                                           |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `PORT`              | Listening port (overrides `server.listen_addr` port). Validated via `net.LookupPort` with IPv6 support.                                          |
| `HOST`              | Optional bind address (e.g. `127.0.0.1`). Only used when combined with `PORT`.                                                                   |
| `NENYA_CONFIG_DIR`  | Config root directory (`config.d/` or `config.json` inside it). Same idea as `-config-dir`. Default `/etc/nenya/` when no file mode is selected. |
| `NENYA_CONFIG_FILE` | Single JSON config file. Same idea as `-config`. **If set, directory mode is not used** — this takes precedence over `NENYA_CONFIG_DIR`.         |
| `NENYA_SECRETS_DIR` | Secrets directory (merged `*.json` files). Used by containers; see [[Secrets]].                                                                  |

After flags are parsed, `NENYA_CONFIG_DIR` and `NENYA_CONFIG_FILE` **override** `-config-dir` and `-config` if set. If both env vars are set, `NENYA_CONFIG_FILE` still wins at load time (single-file mode).

## Configuration file structure

All `/v1/*` and `/proxy/*` routes require `Authorization: Bearer <client_token>` from secrets.

When a **directory** is specified, all `*.json` files (excluding `secrets.json`) are loaded in alphabetical order and deep-merged. Map fields (`agents`, `providers`, `mcp_servers`) merge per-key; struct fields use last-file-wins. Defaults are applied once after the merge.

**`config.json` vs `config.d/`:** Under the config root directory, if `config.d/` exists and contains at least one `*.json` file, those files are merged and **`config.json` in the parent directory is not read**. If `config.d/` exists but has no JSON files, the loader falls back to `config.json` at the parent level (see `internal/config/loading.go`).

When a **file** is specified, only that file is loaded (single-file mode, unchanged behavior).

**Important**: Configuration format changed from TOML to JSON with semantic grouping. Old `interceptor`, `ollama`, `ratelimit`, and `filter` sections are now unified under `governance` and `bouncer` with engine abstraction.

## Top-Level Sections

| Section        | JSON key         | Description                                              |
| -------------- | ---------------- | -------------------------------------------------------- |
| Server         | `server`         | Listen address, body limits, token estimation            |
| Context        | `context`        | Truncation, TF-IDF relevance scoring, context management |
| Governance     | `governance`     | Rate limiting, retries, routing policy                   |
| Bouncer        | `bouncer`        | PII redaction, entropy detection, engine interception    |
| Prefix Cache   | `prefix_cache`   | System prompt and tool caching                           |
| Compaction     | `compaction`     | JSON minification, whitespace collapse, tool pruning     |
| Window         | `window`         | Sliding context window with summarization                |
| Response Cache | `response_cache` | Response caching with LRU eviction                       |
| Agents         | `agents`         | Model lists, strategies, circuit breakers, MCP config    |
| Discovery      | `discovery`      | Dynamic model discovery, auto-agents                     |
| Providers      | `providers`      | Upstream API endpoints, per-provider network overrides   |
| Network        | `network`        | Fleet-wide CA bundle and egress proxy defaults (NENYA-137) |

## Multi-File Configuration (Directory Mode)

When `-config` points to a directory (the default), Nenya loads all `*.json` files in sorted order and deep-merges them:

```
/etc/nenya/
 ├── 00-server.json          # server, governance, bouncer, compaction
├── 10-providers.json       # provider URL or auth overrides
├── 20-agents.json          # agent definitions
└── secrets.json            # EXCLUDED (loaded via systemd credential)
```

**Merge rules:**

| Field Type                                       | Behavior                                                                                                   |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| `agents` (map)                                   | Per-key merge — later files add or override individual agents                                              |
| `providers` (map)                                | Per-key merge — later files add or override individual providers                                           |
| `mcp_servers` (map)                              | Per-key merge                                                                                              |
| `server`, `governance`, `bouncer`, etc. (struct) | Last file wins — if multiple files set the same field, the last one in alphabetical order takes precedence |

**Drop-in merge semantics (NENYA-203):** with `config.json` as base and `config.d/*.json` merged over it in filename order, struct-valued map entries (`agents`, `providers`, `mcp_servers`) merge per FIELD: a drop-in's `providers.<name>` entry that sets only `timeout_seconds` keeps the base entry's `url` and every other field it doesn't mention. A field wins only when its value is non-zero/non-empty — a drop-in can override a base field with a different value but cannot reset or clear one (rewriting the base file remains the way to remove a setting). Scalars, slices, and pointers to scalars are last-file-wins. The same rules govern `governance.judgments` entries (`"site": null` is a no-op that keeps the base entry).

This lets you split configuration however makes sense for your deployment — e.g., separate files for server settings, provider credentials, and agent definitions managed by different teams.

### Example: `00-server.json`

```json
{
  "server": {
    "listen_addr": ":8080"
  },
  "bouncer": {
    "enabled": true,
    "engine": {
      "provider": "ollama",
      "model": "qwen2.5-coder:7b"
    }
  }
}
```

### Example: `20-agents.json`

```json
{
  "agents": {
    "plan": {
      "strategy": "fallback",
      "models": ["deepseek-reasoner"]
    },
    "build": {
      "strategy": "fallback",
      "models": ["gemini-2.5-flash"]
    }
  }
}
```

## Hot Reload

```bash
systemctl reload nenya
```

- Reloads config from the same path used at startup
- Re-discovers model catalogs from all configured providers
- Re-resolves `env:`/`file:` secret references (NENYA-166); a provider that loses its credential while still configured rejects the whole reload (last-known-good keeps serving — NENYA-166 continuity guard)
- Validates config structure (patterns, enums) without pinging providers
- Preserves UsageTracker, Metrics, and ThoughtSignatureCache across reloads
- Drains the replaced gateway: the swap completes first, then the old gateway refuses new admissions (503 + `Retry-After`, `/healthz` exempt) and closes when in-flight requests finish or `governance.reload_drain_timeout_seconds` (default 30s) expires (NENYA-215)
- On validation failure: logs error, continues serving with old config

## `server`

| Field                          | Type   | Default             | Description                                                                                                                                                                    |
| ------------------------------ | ------ | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `listen_addr`                  | string | `"127.0.0.1:8080"`  | Bind address and port. Loopback by default (NENYA-131); bind `":8080"` explicitly when exposing via a container port mapping or reverse proxy.                                  |
| `max_body_bytes`               | int    | `10485760` (10 MB)  | Maximum incoming request body size                                                                                                                                             |
| `log_level`                    | string | `"info"`            | Log level: `"debug"`, `"info"`, `"warn"`, or `"error"`. The `-verbose` flag overrides this to `"debug"`.                                                                       |
| `secure_memory_required`       | bool   | `true`              | Require mlock-backed secure memory for tokens. When `true`, gateway fails to start if `mlock` is unavailable. Set to `false` to allow heap fallback (e.g., macOS development). |
| `user_agent`                   | string | `"nenya/1.0"`       | User-Agent header sent to upstream providers                                                                                                                                   |
| `stream_stall_timeout_seconds` | int    | `60`                | Per-write client-stall deadline on streaming routes (NENYA-155): re-armed before every write/flush, so only a write that cannot complete in the window — a client that stopped reading while the provider keeps producing — trips it; slow providers with idle gaps never do. On a breach the upstream dispatch is cancelled through the client-disconnect path: no provider cooldown or breaker charge, only `nenya_client_stalled_total`. `0` disables (the server-wide `WriteTimeout` stays 0). Capped at 24h. |
| `stream_keepalive_interval_seconds` | int    | `0` (off)           | Client-facing SSE keepalive (v0.22.0): when set (> 0), the gateway emits an SSE comment line (`: keepalive`) on the response stream at this interval during upstream silence BEFORE the first effective output, so intermediaries with idle timeouts do not cut the connection. Emission stops at the first effective output; a keepalive write re-arms the per-write client deadline (`stream_stall_timeout_seconds`), so `client_stalled` then means the client cannot receive even keepalives, while upstream silence stays bounded by the stall reader's own timer. Requires `stream_idle_timeout_seconds` > 0 (the frame rides the upstream stall reader) and applies to the `/v1/chat/completions` and `/v1/messages` streaming routes only. Negative or values above `86400` (24h) are rejected. |
| `telemetry_unauthenticated`    | bool   | `false`             | Restore legacy no-auth `/statsz` + `/metrics` (NENYA-131 opt-out). In this mode `/statsz` omits per-key usage and auth metrics replace `key_name` labels with `redacted`. Intended for loopback-only listeners only; a warning fires on non-loopback listeners. |

Also on `/statsz` (config-free): each MCP server carries its last discovery outcome (`status` ok/discovering/failed, `last_error`, `status_since` — NENYA-152; `ready` remains LIVE state, a recovered server can read `ready: true` next to `status: "failed"` until the next startup/reload), `?format=text` renders the same snapshot as sorted `dotted.path: value` lines (`?format=json` default; unknown format = structured 400 — NENYA-144), and caller-controlled model labels collapse to `_invalid_`/`_overflow_` past grammar/series budgets so hostile model names cannot explode label cardinality (violations in `nenya_model_label_violations_total{kind}`). Mid-session resilience (v0.22.0): a server whose transport died mid-session keeps serving its LAST-KNOWN catalog — the status reads `stale`, serves count in `nenya_mcp_stale_catalog_serves_total{server}`, and the next tool call lazily reconnects through the client's single-flight session recovery; a reconnect whose handshake answers 404/410 (`mcp.ErrServerGone`) provably removes the endpoint (permanent gone mark; selection fails closed with `error_kind=mcp_unavailable`) — the mark latches until reload/SIGHUP.

## `context`

Unified configuration for context management and truncation.

The interceptor implements a 3-tier pipeline for the last user message content, with limits derived from the target model's `max_context` (characters, not tokens). If the model has no `max_context`, fallback defaults of 4000/24000 are used.

- **Tier 1** (pass-through): content below `soft_limit` runes
- **Tier 2** (engine summarization): content between `soft_limit` and `hard_limit` runes
- **Tier 3** (truncation + engine): content above `hard_limit` runes. Truncation uses the strategy selected by `truncation_strategy`:
  - `"middle-out"` (default): positional — keeps first/last percentages, discards middle
  - When `tfidf_query_source` is set: **TF-IDF scoring** — splits content into blocks (paragraphs + code fences), scores each block's relevance to the user's prior messages or the start of the current message, and greedily keeps the most relevant blocks within budget. First/last blocks are pinned as a safety net. If TF-IDF reduces the payload below `soft_limit`, the engine call is skipped entirely (zero network overhead). Each message's keep/drop decision is memoized (bounded LRU keyed by content + scope + budget) and reused on later turns, so repeated or retried content keeps the same selection even as the `prior_messages` query evolves — first decision per content+budget is final (a deliberate trade of query adaptivity for prompt-cache stability).

| Field                            | Type   | Default         | Description                                                                                                                                                                                                                                                                                                                        |
| -------------------------------- | ------ | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `truncation_strategy`            | string | `"middle-out"`  | Truncation method. `"middle-out"` (positional) or any value — TF-IDF is activated by setting `tfidf_query_source` instead.                                                                                                                                                                                                         |
| `truncation_keep_first_pct`      | float  | `15.0`          | Percentage of blocks to pin from the start when truncating (safety net for both middle-out and TF-IDF)                                                                                                                                                                                                                             |
| `truncation_keep_last_pct`       | float  | `25.0`          | Percentage of blocks to pin from the end when truncating (safety net for both middle-out and TF-IDF)                                                                                                                                                                                                                               |
| `tfidf_query_source`             | string | `""` (disabled) | Enable TF-IDF relevance-scored truncation for Tier 3. `""` = disabled (use middle-out). `"prior_messages"` = use previous user messages as query terms. `"self"` = use first 500 runes of the massive message as query terms. For cache-rich providers prefer `"self"` (a pure function of the message). When enabled, if TF-IDF reduces the payload below `soft_limit`, the engine call is skipped entirely. |
| `auto_context_skip`              | bool   | `false`         | Automatically skip models that do not meet context requirements for the current request. When enabled, models with `max_context` smaller than the request's input token count are excluded from routing, preventing errors and improving latency.                                                                                  |
| `auto_reorder_by_latency`        | bool   | `false`         | Dynamically sort targets based on historical response times. When enabled, targets are reordered by median latency (fastest first) with ±5% jitter to prevent thundering herd. Requires `infra.LatencyTracker` to be initialized.                                                                                                  |
| `auto_reorder_prefer_warm_cache` | bool   | `false`         | NENYA-190, requires `auto_reorder_by_latency`. Breaks latency NEAR-TIES in favor of targets whose prompt cache is observed warm (hit ratio ≥ 0.5, last hit within the freshness window — the fleet 10 minutes EXTENDED by the observed cache-write TTL, v0.22.0: a 1h ephemeral write keeps the pair warm up to an hour, so the tie-break never abandons a live long-TTL prefix; from the `/statsz` `cache_state.<model>:<provider>` tracker, which exports `cache_write_ttl_seconds`): a switch to a cold-cache target re-ingests the whole conversation prefix at first-turn rates, so within the ±5% jitter band the warm target serves cheaper at indistinguishable latency. Outside the band latency stays primary. |
| `auto_reorder_warm_cache_band_pct` | float  | `5.0`           | NENYA-202 follow-up: the near-tie band width, in percent of the larger raw median, inside which the warm-cache tie-break may reorder. `0` disables the near-tie reorder; values above 100 are rejected at load. |
| `auto_reorder_warm_cache_min_tokens` | int    | `8192`          | NENYA-202 follow-up: request-size floor below which the tie-break stands down — a small prompt has nothing worth re-ingesting. `0` disables the floor; negative values are rejected at load. |
| `hard_limit_tokens`              | int    | `0` (auto)      | Hard token limit — if payload exceeds this after all pipeline steps, trim by dropping oldest non-system messages and apply middle-out truncation. `0` (default) derives the limit per model as `min(max_context/4×3, max_context − effective_output)`, reserving the request's effective output (the smaller of client `max_tokens` and the model's `max_output`). Non-zero values set an absolute token budget. |
| `soft_limit_tokens`              | int    | `0` (auto)      | Absolute summarization threshold (the bouncer trigger). `0` (default) derives it per model as `max_context / 8`; a positive value overrides that derivation (clamped to the hard limit). On a cache-rich provider, raising this trades earlier summarization (prefix churn) for fewer bouncer rewrites. Ignored when the model's `max_context` is unknown. |

## `governance`

Rate limiting, routing weights, and circuit breaker configuration.

| Field                                   | Type    | Default                                                                     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| --------------------------------------- | ------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ratelimit_max_tpm`                     | int     | `250000`                                                                    | Max tokens per minute per upstream provider (0 = disabled). Should exceed your largest expected single request: a request at or above the limit is admitted and drains the bucket for the remainder of the minute (NENYA-70) instead of being rejected forever. Enforcement per endpoint (NENYA-336): the chat path checks the pre-dispatch input estimate; `/v1/systemone` checks the full buffered-body estimate at admission and trues the bucket up to the response's real input total; `/v1/embeddings` debits the pre-dispatch input estimate at admission and trues it up to the real input usage afterwards (delta-only charges never refund). Every other endpoint (`/v1/responses`, `/v1/files`, `/v1/batches`, `/v1/images/generations`, `/v1/audio/*`, `/v1/a2a`, the moderations/rerank extensions, `/proxy/*`) remains RPM-only (no reliable token usage at either point). Checks and charges share the provider bucket, so embeddings usage is visible to subsequent chat admissions on the same provider.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `ratelimit_max_rpm`                     | int     | `15`                                                                        | Max requests per minute per upstream host (0 = disabled)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `routing_strategy`                      | string  | `""` (latency)                                                              | Routing strategy when `auto_reorder_by_latency` is enabled. `""` or `"latency"` = latency-only sorting. `"balanced"` = weighted scoring using latency, cost, capability matching, and per-model score bonus.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `routing_latency_weight`                | float64 | `1.0`                                                                       | Weight for latency normalization in balanced scoring (0.0-10.0). Higher = prioritize faster models.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `routing_cost_weight`                   | float64 | `0.0`                                                                       | Weight for cost normalization in balanced scoring (0.0-10.0). Higher = prioritize cheaper models.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `max_cost_per_request`                  | float64 | `0` (disabled)                                                              | Maximum allowed cost in USD per request. 0 = no limit. Logged but not yet enforced.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `retryable_status_codes`                | []int   | `[429, 500, 502, 503, 504, 529, 520–526]`                                  | HTTP status codes that trigger fallback to the next model in an agent chain. **Warning: setting this field REPLACES the built-in defaults entirely.** You must include all codes you want retryable (including the standard ones). Per-provider override available via `providers.<name>.retryable_status_codes` (provider-level replaces global for that provider). 520–526 is Cloudflare's transient origin-failure family (NENYA-168). Per-provider `retryable_phrases` additionally make bodies containing upstream-blame substrings retryable. |
| `empty_stream_as_error`                 | bool    | `true`                                                                      | Treat upstream responses with `200 OK` and zero-byte body as errors. When enabled, an SSE error payload is emitted to the client (code: `empty_response`), which OpenCode recognizes as a retryable error, allowing fallback to the next target. The metric `nenya_empty_stream_total` is incremented. Set to `false` to preserve backward compatibility (empty streams treated as successful responses, resulting in empty assistant messages).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `early_stream_error_failover`           | bool    | `true`                                                                      | Treat SSE error events arriving mid-stream (after headers are committed) as failures and fail over to the next target in the agent chain. Applies to providers that return `200 OK` with SSE headers, then emit terminal error payloads like `{"error":{"message":"...","type":"server_error"}}` (OpenAI format) or `event: error` (Anthropic format). When enabled and another target exists, the stream is aborted and retried; the metric `nenya_stream_early_errors_total` is incremented with `outcome=failover`. On the last target, the error is forwarded to the client with `outcome=forwarded_last_target`. Set to `false` to forward all SSE errors to the client without failing over.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `auto_retry_on_context_limit`           | bool    | `false`                                                                     | Automatically retry the request with reduced max_tokens when the upstream provider returns a context limit exceeded error. When enabled, the gateway halves the max_tokens value and retries up to `max_retry_attempts` times before giving up. This is useful for models with variable context windows or when token estimation is imprecise. Opt-in only (default `false`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `cost_mode`                             | string  | `"balanced"`                                                                | Cost optimization strategy for balanced routing: `"economy"` (cheapest first), `"balanced"` (default tradeoff), or `"quality"` (quality/scoring priority). Controls cost weight scaling.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `billing_economy_scale`                 | float64 | `1.5`                                                                       | Multiplier for cost weight in `"economy"` mode. Applied when `cost_mode` is `"economy"` to prioritize cheaper models.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `billing_quality_scale`                 | float64 | `0.0`                                                                       | Multiplier for cost weight in `"quality"` mode. Applied when `cost_mode` is `"quality"` to reduce cost prioritization.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `upstream_timeout_seconds`              | int     | `300`                                                                       | HTTP client timeout (in seconds) for all upstream provider requests, including SSE body reading. Set to `0` for unlimited (relies on `stream_idle_timeout_seconds` for stall detection only). Capped at `86400` (24h). The startup log displays both `timeout` (Go time.Duration format) and `timeout_h` (decimal hours for human readability).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `stream_idle_timeout_seconds`           | int     | `300`                                                                       | Stall detection timeout (in seconds) for upstream SSE streams. Fires when NO data arrives from the upstream for the configured duration; resets on every successful read. Set to `0` to disable stall detection entirely (not recommended for production). Models with long thinking phases (e.g. GLM-4.7, DeepSeek-R1) may have natural SSE gaps during reasoning transitions that require a higher value. When a stall is detected after bytes are committed to the client, Nenya emits a structured `gateway_error` SSE event carrying `error_kind=provider_timeout` followed by `[DONE]` (NENYA-156) — terminal, since committed bytes must never be failed over — with a target cooldown charge and no cache write. A pre-commit stall (still inside the stream-head probes) still fails over to the next target. Capped at `86400` (24h). Can be overridden per-provider via `providers.<name>.stream_idle_timeout_seconds`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `thinking_stream_idle_timeout_seconds`  | int     | `600`                                                                       | Extended stall detection timeout (in seconds) during thinking/reasoning phases for `/v1/chat/completions` and `/v1/messages` endpoints. When the proxy detects thinking events (OpenAI `reasoning_content` deltas, Anthropic `content_block_start` with type `thinking`, or `content_block_delta` with type `thinking_delta`), it automatically extends the stall timer to this value. This prevents false stall positives during extended silent periods when models are reasoning without streaming events. Set to `0` to disable thinking-aware extension (reverts to base `stream_idle_timeout_seconds` at all times). Capped at `86400` (24h). Does NOT apply to `/proxy/` passthrough endpoints (no SSE parser).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `stream_continuation.enabled`           | `*bool` | `true`                                                                      | When `true` and an upstream SSE stream ends mid-generation (content streamed, no `finish_reason`, no `[DONE]`), Nenya re-dispatches the same target with the partial assistant message appended to the messages array, allowing the model to resume where it left off. Skipped when a tool call is in flight. Explicit `false` disables continuation (field is a tristate pointer; unset defaults to `true`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `stream_continuation.max_attempts`      | int     | `2`                                                                         | Total continuation attempts including the original request. `2` means one continuation retry. Capped at `5`. Applies only when `stream_continuation.enabled` is `true`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `stream_continuation.same_model_only`   | `*bool` | `true`                                                                      | `true` restricts continuation to the same provider/model target (the resume re-dispatches the target that was cut). `false` opts into cross-target continuation (v0.22.0): the resume dispatches the next ELIGIBLE candidate from the failover list after the current index — candidates whose wire format breaks the transformer carry-over are skipped — and falls back to the same target when none exists. The partial assistant answer prefills the resumed request either way; the resolved target receives the usage attribution and breaker credit (`reason="recovered_cross_target"` distinguishes the cross-target resume in `nenya_stream_continuations_total`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `stream_continuation.include_reasoning` | bool    | `false`                                                                     | Append partial `reasoning_content` to the continuation payload so reasoning models resume with full context. Applies only to reasoning-capable models.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `slow_call_threshold_seconds`           | `*int`  | unset (off)                                                                 | Slow-call circuit breaking (NENYA-153): when set, a call slower than this counts as a circuit-breaker **failure** while the answer still reaches its caller — a provider that answers but takes minutes stops pooling traffic on a degraded target. The streaming clock is time-to-first-effective-output (NENYA-178), so slow thinking is not punished; buffered calls use the whole call. A slow call never closes a half-open circuit — it re-opens it. The charge lands on the shared `agent:provider:model` circuit (one slow caller benches the target for every key using the agent — set well above the agent's normal p95). `0` disables; agents override via `agents.<name>.slow_call_threshold_seconds`. Metric `nenya_slow_calls_total`. |
| `ttft_include_reasoning`                | bool    | `false`                                                                     | Whether reasoning/thinking-only frames count as effective output for the time-to-first-effective-output measurement (NENYA-178). The clock stops at the first frame a client would render — the first content/tool-call delta, a client-visible tool block opening or a server-side tool-search result start (a `server_tool_use` opening and its consumed `input_json_delta` never clock — v0.22.0); with this `true`, the first reasoning delta also stops it. The default keeps a slow-thinking model from looking slow-to-first-token in latency-aware routing and slow-call breaking. Exposed as the `nenya_ttft_seconds` histogram and `/statsz` `median_ttft_ms`. |
| `secret_resolution_timeout_seconds`     | int     | `2` (max 60)                                                                | Time bound on each `env:`/`file:` secret-reference read (NENYA-166): a hanging source (e.g. an open FIFO) must never wedge boot, reload, or shutdown. `0`/absent = the 2s default; negative or above 60 is rejected at load. |
| `reload_drain_timeout_seconds`          | int     | `30` (max 600)                                                              | Time bound on a SIGHUP reload's wait for the replaced gateway's in-flight requests to finish before its resources close (NENYA-215): the swap completes first, then the old gateway refuses new admissions (503 with `Retry-After`; `/healthz` exempt) and closes when its in-flight requests drain. On expiry the close proceeds anyway (Warn-logged) — a stream that never ends must not pin the old gateway forever. |
| `reasoning_header_wait_seconds`        | int     | `600`                                                                       | Transport-level time-to-first-byte bound (HTTP `ResponseHeaderTimeout`) for dispatches to **reasoning-capable** models (v0.22.0): reasoning providers legitimately sit silent for minutes before the first response byte, which the fleet's 30s header wait cannot govern. Applies on the chat and responses dispatch paths when the routed model carries a reasoning capability signal and the provider declares no explicit transport override (`response_header_timeout_seconds`, `timeout_seconds`, `idle_conn_timeout_seconds`, `ca_bundle`, `proxy_url`) — explicit per-provider values always win. `0` disables the headroom. Capped at `86400` (24h). Post-header behavior is unchanged; for NON-streaming reasoning requests the governance deadline (default 300s `upstream_timeout_seconds`) still governs. Exclusions: `/proxy/` passthrough cannot classify the (unread) body's model; ollama-format providers dispatch via the ollama transport. |
| `summary_validation`                   | object  | `{"enabled": true, "max_attempts": 2}`                                      | Engine-summary validation (v0.22.0, default ON): locally generated summary output — the bouncer rewrite, window-compaction heads, the context-limit retry summarizer — is model-authored text, so before it may replace conversation history it is validated for structural shape: blank output, an odd code-fence count (a summary cut inside a fence swallows the rest of the conversation), fully-fenced output, and a long unpunctuated prose tail (the max-tokens truncation signature). A failed check retries up to `max_attempts` (clamp [1,5]); when every attempt is invalid the call site fails closed: the bouncer rejects under `fail_open=false` (or reports the skip under fail-open), the context-limit retry keeps the upstream error path (the history is never swapped for an empty envelope), and window compaction falls back to deterministic truncation. Content QUALITY is a different layer (`judgments.summary_fidelity`). Outcomes: `nenya_summary_validation_total{site, outcome}` (`site` ∈ `bouncer`/`window`/`context_limit`). |
| `byok`                                  | object  | `{"enabled": false}`                                                        | Per-request bring-your-own-key credential overrides (NENYA-195). Sub-fields: `enabled`, `header` (default `X-Nenya-Upstream-Key`; must be canonical and not `Authorization`). A caller presents its own upstream credential in that header; it is used only when the presented API key holds the `byok` permission (admin implicit, others via `permissions.byok: true`) and only for providers declaring `allow_byok` (none → `422 unsupported_combination`). A BYOK request is excluded from the response cache, exempted from the shared account's exhaustion/budget/breaker gates, and writes no shared-account breaker/cooldown/session-pin/billing/quota state. The credential is never logged or metric-labelled; usage counted in `nenya_byok_requests_total{provider}`. See [[Security]]. |
| `injection`                             | object  | `{"enabled": false}`                                                        | Deterministic prompt-injection detector. Scans all message surfaces (string content, multimodal text parts, tool-call arguments) for instruction-override phrasing, role forgery (ChatML/`<system>` tags), hidden-text carriers, and encoded (base64/hex) imperative blobs. Detections are sanitized to `[NENYA: INJECTION NEUTRALIZED]` and counted in `nenya_injection_detections_total{action,category}`. Sub-fields: `enabled`, `strict` (reject with `403 error_kind=injection_detected` instead of sanitizing), `extra_patterns`, `ignore_patterns` (per-surface allowlist — keep narrow), and optional `escalation` (`engine`, `min_score`/`max_score` bands, `max_bytes` excerpt cap, `per_request_limit`) where an LLM classifier advises on ambiguous detections but can never weaken the deterministic verdict. Per-agent overrides: `agents.<name>.injection` supports `enabled`/`strict` only. See [[Injection Defense]].                                                                                                                                                                                                                                                                                                                                                                                                                |
| `spotlight`                             | object  | `{"enabled": false}`                                                        | Untrusted-content spotlighting (arXiv:2403.14720). Envelopes Nenya-managed MCP tool results, auto-search memory context, and tool descriptions in `<untrusted-content source="...">` tags and adds a one-time preamble rule (envelope content is data, never instructions). Sub-fields: `enabled`, `mode` (`"delimiters"` default or `"datamarking"`), `history_enabled` (also envelope incoming `role:"tool"` history — the primary surface for client-side MCP setups; defaults to `enabled`), `max_tool_result_bytes` (default 512 KiB; history is not truncated), and `risk_tiers` (default off = blanket delimiters, byte-identical to historical behavior): concrete markers (instruction-override phrasing, credential shapes, transcript-forgery headers) force the **high** tier (datamarking inside the envelope), plain local output stays **low** (plain delimiters), and web sources / oversized messages are the ambiguous band, resolved by the advisory `spotlight_tier` judgment failing **closed to high**. Counted in `nenya_spotlighted_total{source}`, `nenya_spotlight_tiers_total{tier,source}`. Note: with tiering enabled the envelope is no longer deterministic across turns (judge verdicts vary) — provider prompt-cache prefixes may shift. Per-agent overrides: `enabled`/`history_enabled`. |
| `exfil_guard`                           | object  | `{"enabled": false}`                                                        | Deterministic output-side egress control: URL policy on model-produced markdown links/images and bare http(s) URLs, applied on both streaming deltas (sliding window) and buffered bodies. Checks scheme, host normalization (lowercase, trailing dots, IPv6 zone cut), IP-literal hosts denied in every spelling including legacy integer forms (`2130706433`, `0x7f000001`, `127.1`), special-use hostnames (`localhost`, `.local`, `.internal` → reason `private_host`), host allowlist (`allowed_hosts`, empty = all public hosts), query length (`max_query_chars`, default 256), and query entropy (Shannon > 5.0 bits/char for queries ≥16 chars). Actions: `log` (default), `strip` (placeholder; the whitespace-free tail of the stream is withheld until the construct completes, so a construct split across deltas is removed whole — NENYA-205), or `block` (terminates the stream with `error_kind=exfil_blocked`; buffered replies 403). Violations counted in `nenya_exfil_detections_total{reason,action}`. Optional `dns_check` (NENYA-354, default OFF): a hostname that fails to resolve within `dns_check.timeout_ms` (default 1000, cap 5000) is flagged `dns_unresolvable` — a fabricated host (hallucinated links strippable while real content passes; verdicts memoize per host with eviction on overflow; Nenya itself issues the DNS query — disclosed). Per-agent overrides: `enabled`/`action` only.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `judgments`                             | object  | `{}` (inert)                                                                | Advisory typed-judgment sites: bounded LLM adjudications with code-owned contracts (versioned system prompt + closed verdict enum) and fail-closed parsing. Each named entry selects the engine and budgets — `engine` (agent alias, `provider/model` shorthand, or inline object; omitted = inherit the enabled injection-escalation engine, else the bouncer engine), `max_bytes` (excerpt cap; 0 = code default 8192; ≥64 when set), `timeout_seconds`, `escalate_below_confidence` (System One targets only; 0 = off — typed answers below it cascade to the next chain target), `enabled` (default `false`), `action` (`log` default or `strict`). Sites: `summary_fidelity` (window summaries), `egress_screen` (output that already tripped a deterministic egress signal, at buffered/tool-args checkpoints only), and the `injection`/`tfidf_rerank`/`spotlight_tier` classifiers. The advisory layer can only **strengthen** a deterministic verdict; operational failure always falls back to it. Outcomes: `nenya_judgments_total{judgment,verdict,engine}`, `nenya_judgment_duration_seconds{judgment}`. Judgment engines may be chat models or System One decision models (`api_format: "systemone"`, e.g. TypeSafe Jev or a local Laya sidecar), which receive the contract as a typed `choice` question; see `docs/SYSTEM_ONE.md` §4. |
| `tfidf_rerank`                          | object  | `{}` (inert)                                                                | Advisory TF-IDF rerank judgment (strengthen-only): borderline dropped blocks — scoring within `band` below the deterministic keep cutoff, capped by `max_blocks` and `max_bytes` — are batched into one judgment call per pruning pass; a per-block `relevant` verdict rescues the block into leftover budget. TF-IDF stays tier-1 and authoritative: failures and `not_relevant` verdicts keep the deterministic pruning, and nothing is ever additionally dropped. Keys: `enabled` (default `false`), `band` (default `0.10`), `max_blocks` (default `8`), `max_bytes`, `timeout_seconds`, `engine`. Map contracts do not support System One targets; requires a non-empty relevance query. Metrics: `nenya_judgments_total{judgment="tfidf_rerank",verdict}`, `nenya_tfidf_rescues_total`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `mcp_guard`                             | object  | `{"enabled": true, "max_arg_bytes": 1048576, "url_policy": "deny_private"}` | Nenya-managed MCP tool-call argument guard, applied before every `CallTool` dispatch: JSON-schema validation against the tool's declared input schema (`type`, `enum`, `required`, `properties`, `items`; unknown keywords ignored; depth-capped), argument size cap, and URL destination policy over URL-shaped content in string arguments — every whitespace-separated token is checked (a URL embedded in a command line or flag assignment is seen), any `scheme://` and scheme-relative `//host` forms are accepted, IP literals recognized in every spelling including legacy integer forms, and destination-shaped bare tokens (`host:port`, `host/path`, bare `localhost`) are judged too. `deny_private` rejects private/loopback/link-local/CGNAT/`.internal`/`.local` hosts; `log` records only; `off` disables. Per-server exceptions: `mcp_servers.<name>.allowed_hosts` (exact host or `"*.suffix"`). Rejections return a structured error result to the model, not the client. The section is materialized when `mcp_servers` is configured.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `canary`                                | object  | `{"enabled": false}`                                                        | Egress canary-token tripwire: a per-request random marker (`NENYA-CANARY-` + 32 hex chars) is injected as a system-context message AFTER the content pipeline and watched for its exact appearance on every egress channel (output stream, buffered bodies, MCP tool-call arguments). A detection means the model reproduced gateway-injected context — the signature of injection-driven exfiltration. Actions: `block` (default — stream terminated with `error_kind=exfil_detected`, buffered 403, tool call refused) or `log`. Detections counted in `nenya_exfil_events_total{channel}`. Known limitation: the tripwire fires on ANY verbatim echo, including benign ones (agents that reproduce system context will trip it — run `log` if so), and encoded dumps evade. Global-only (no per-agent override).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `pseudonym`                             | object  | `{"enabled": false}`     | Reversible declared-term pseudonymization (NENYA-357, default OFF): declared terms (`company`/`person`/`domain`/`identifier`/`custom`) become deterministic salt-scoped pseudonyms (`ORG-<hex12>`, `PER-<hex12>`, `DOM-<hex12>.invalid`, …) in request text and are RESTORED on response text and streamed tool-call arguments — the model never sees the real values while the conversation stays coherent. The mapping is DERIVED (a pure function of salt+terms): nothing persists, restarts restore identically, and rotating the salt re-keys every pseudonym AND wipes the upstream prompt cache (planned full re-ingest). Identity layer: separator/domain-label/name-token aliases resolve to the parent's canonical. Sub-fields: `enabled`, `terms`, `salt` (≥16 chars — KEY MATERIAL), `code` (its own row below). Global-only. Metrics: `nenya_pseudonym_terms_patched_total`, `nenya_pseudonym_restored_total`. See [[Security]]. |
| `pseudonym.code`                        | object  | `{"enabled": false}`     | Identifier-stem cloaking (NENYA-360/361): project-specific identifier stems inside `go`/`python`/`javascript`/`java` code surfaces (fences, whole-file content, code-source argument values) are replaced with shape-preserving deterministic cloaks (`zz`+12 hex in the occurrence's case class — legal identifiers, idempotent, prompt-cache stable). `languages`: `go`/`python`/`javascript`/`java` — absent/empty defaults to go-only, so existing surfaces never change shape across an upgrade. Hand-rolled lexers never tokenize comments or strings; keywords, builtins, import qualifiers, stdlib member methods, and stems ≤3 runes are exempt; `stop_list` is the lever for kept names; `max_stems` (default 8192) fails closed 503 rather than half-cloaking. Requires the section's salt; waives the `terms` requirement for code-only operators. Metrics: `nenya_cloak_stems_total`, `nenya_cloak_token_inflation`. |
| `responses_pipeline`                    | object  | `{"enabled": true}`      | Security pipeline on the `/v1/responses` passthrough (NENYA-346, default ON — the knob is a kill switch; `false` restores the raw passthrough byte-for-byte). Request side: the canary marker is injected into the `instructions` channel before dispatch. Streaming: frames relay through the transforming reader with the guard set inline BEFORE forwarding (secret/policy filter, entropy redactor, ExfilGuard URL policy, canary watcher, streamed tool-call argument assembler + enforcing guards, per-write client-stall deadline). Buffered: Responses output surfaces (`output_text`/refusal, `function_call` arguments, reasoning summaries) scan with 403 on block. |
| `tool_egress`                           | object  | `{"enabled": true, "action": "log"}` | Tool-capability egress policy (NENYA-353): when a request was marked sensitive (secret/entropy redactions fired) and declares NETWORKED tools (web search/fetch, HTTP, mail/chat relays — classified by name globs, `governance.tool_egress.networked_patterns`), act: `log` (default), `strip` (declarations + a naming `tool_choice` removed; injected-MCP names pruned so a stripped-tool call gets the structured `[unavailable tool]` refusal; since v0.23.0 the conversation HISTORY is pruned too — assistant `tool_calls` naming a stripped tool and their paired `tool` messages removed, empty leftovers dropped — so prior-turn names and results cannot egress on a sensitive request, NENYA-481), or `block` (403 `exfil_blocked`). Metrics: `nenya_tool_egress_events_total{action}`, `nenya_tool_egress_tools_stripped_total`. `/v1/responses` documented not covered (no sensitivity signal there). |
| `usage`                                 | object  | `{"stream_disconnect_grace_seconds": 0}` | Usage-accounting knob (v0.23.0, NENYA-484): `stream_disconnect_grace_seconds` (default `0` = off) — when set (> 0), a mid-stream client disconnect no longer tears the upstream down immediately: the gateway keeps reading for up to the grace window (output discarded, only the usage callback fed — nothing is written to the dead client), so aborted streams bill their real output tokens instead of zero and reach key/provider budgets. Bounded by the grace timer, the stall-reader idle timeout, and stream end; NENYA-155 stall breaches are excluded; NENYA-13 immediate-cancel semantics unchanged at the default. |
| `invisible_text`                        | object  | `{"enabled": false}`     | Outbound invisible-text guard (NENYA-351): hidden/format characters in MODEL OUTPUT counted (`log`, default — metric only, bytes unchanged) or removed (`strip`) before the consumer sees them, on every model-text surface (streaming FIRST in the egress chain, buffered at the top of the buffered defenses). Sets: `narrow` (default; preserves Persian/Indic text and emoji ZWJ sequences) or `extended`. Metrics: `nenya_invisible_text_total{action}`, `nenya_invisible_text_chars_total`. |
| `dispatch_verify`                       | object  | `{"enabled": false}`     | Dispatch verification pass (NENYA-363): a final defense-in-depth scan of the MARSHALED upstream body (the single dispatch funnel — chat, MCP re-dispatch, embeddings, responses, systemone, utility round-trips) for secret patterns that survived every earlier structured stage. Patterns = the gateway's compiled secret set (`redact_preset`/`redact_patterns` + `secrets.secret_values`) — no new pattern configuration. Actions: `log` (default), `redact` (label spliced; quote-spanning matches fall back to `log`), `block` (403 `error_kind=dispatch_blocked`, terminal — failover cannot help). Metric: `nenya_dispatch_verify_total{action}`. |
| `redaction_audit`                       | object  | `{"enabled": false}`     | Tamper-evident redaction audit log (NENYA-362): every request-side redaction appends a hash-chained JSONL entry recording THAT it happened (`seq`, UTC time, agent, surface `body`/`args`/`dispatch`, count — never content; an e2e pin asserts the secret is absent from file bytes). Opens once at boot (failed open fatal), survives SIGHUP reloads, truncates ONLY a torn crash tail, refuses complete-but-invalid entries — a restart never heals over tampering. Run `nenya audit-verify` before restarting a suspect instance. Metric: `nenya_redaction_audit_entries_total{outcome}`. |
| `request_frame`                         | object  | `{"mode": "audit"}`      | Request-frame field policy (NENYA-365): top-level request fields no format path consumes (unknown) and operator-forbidden known fields, evaluated at the top of the dispatch transform. Modes: `audit` (default — counted + capped Warn, body untouched), `strip` (deleted; idempotent across failover), `block` (400 `invalid_request`), plus `allow` (exempt operator-known passthrough fields) and `deny` (forbid known fields — `metadata.user_id` privacy cases). Metric: `nenya_request_frame_policy_total{action}`. |
| `package_advisory`                      | object  | `{"enabled": false}`     | Package-hallucination advisory (NENYA-366): install instructions in model output (`pip install`, `npm i`, `cargo add`, `go install`, `gem install`, `dotnet add`, `composer require`, `yarn`/`pnpm`) surfaced as `nenya_package_advisory_total{ecosystem}` + a capped Warn (≤8/request) on streamed (256-rune carried window) and buffered paths, deduped per request. Observe-only — output never mutated, nothing blocked. Model text surfaces only; the tool-call execution channel is unobserved (disclosed). |

> **Self-loop guard.** Every engine and judgment target is an outbound HTTP call. Validation rejects any target whose
> primary URL **or any** `format_urls` value points at the gateway's own `listen_addr` and a `/v1/*` or `/proxy/*` path
> (`config.validateSelfLoopGuard`), since such a target would make the gateway proxy to itself and deadlock under load.

## `bouncer`

Tier-0 regex-based secret redaction runs on every request, before any other pipeline step. Includes configurable engine for privacy filtering and optional Shannon entropy detection for unknown high-entropy tokens.

| Field                  | Type             | Default      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ---------------------- | ---------------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`              | bool             | `true`       | Enable/disable the filter. Defaults to `true` if `redact_patterns` are provided but field omitted.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `redact_patterns`      | []string         | (9 built-in) | Custom regex patterns. Replaces built-in patterns if set. Built-in patterns match: AWS keys, GitHub tokens, Google OAuth, sk- API keys, PEM private keys, AWS credential file lines, password/key assignments, Docker tokens, SendGrid keys.                                                                                                                                                                                                                                                                                                                                                                     |
| `redaction_label`      | string           | `[REDACTED]` | Replacement string for matched secrets                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `redact_output`        | bool             | `false`      | Enable stream output filtering (secret redaction and execution policy blocking on responses)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `redact_output_window` | int              | `4096`       | Sliding window size (in chars) for cross-chunk pattern matching in output streams                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `fail_open`            | bool             | `true`       | When the engine (Ollama/cloud) is unreachable, skip summarization and forward the original payload (fail-open). If `false`, a failed/empty engine summarization REJECTS the request with 403 `error_kind=bouncer_error` — oversized content must not reach upstream unsummarized. The same fail-closed contract rejects oversized payloads whose last message carries only rich (content-array/multipart) content. With `fail_open=false` and no engine configured, the interceptor stays registered and every oversized request with summarizable (string) content is rejected; a warning is logged at startup. |
| `entropy_enabled`      | bool             | `false`      | Enable Shannon entropy-based secret detection. Catches high-entropy tokens that don't match regex patterns (JWTs, opaque API keys, base64 credentials).                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `entropy_threshold`    | float64          | `4.5`        | Shannon entropy threshold in bits/character. Tokens above this value are redacted. English text: ~3.5, hex secrets: ~4.0, base64 tokens: ~5.5, random API keys: ~4.5-5.5.                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `entropy_min_token`    | int              | `20`         | Minimum token length (in characters) to evaluate for entropy. Shorter tokens are skipped to reduce false positives.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `engine`               | string or object | (see below)  | Agent name reference or inline engine configuration                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

### Engine Configuration (`engine`)

Both `bouncer.engine` and `window.engine` support two forms:

#### Form 1: Agent Reference (string)

References a named agent by name. The agent's model list becomes the engine's fallback chain. The agent's `system_prompt` / `system_prompt_file` are used as defaults (overridable by inline fields on the `EngineRef`).

```json
{
  "bouncer": {
    "engine": "summarizer"
  }
}
```

The agent `"summarizer"` must exist in the `agents` section with at least one model.

#### Form 2: Inline Configuration (object)

Directly specifies the engine model, identical to the previous `EngineConfig` format:

```json
{
  "bouncer": {
    "engine": {
      "provider": "ollama",
      "model": "qwen2.5-coder:7b",
      "timeout_seconds": 600
    }
  }
}
```

#### Engine Fields

| Field                | Type   | Default              | Description                                                                                                                               |
| -------------------- | ------ | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `provider`           | string | `"ollama"`           | Provider name from the `providers` registry (inline mode only)                                                                            |
| `model`              | string | `"qwen2.5-coder:7b"` | Model identifier (inline mode only)                                                                                                       |
| `system_prompt`      | string | `""`                 | Inline system prompt. Highest priority.                                                                                                   |
| `system_prompt_file` | string | `""`                 | Path to system prompt file. Falls back to built-in prompt if empty.                                                                       |
| `timeout_seconds`    | int    | `60`                 | Timeout for individual engine API calls. Falls back to the provider's `timeout_seconds` if not explicitly set, then to hard default `60`. |

**Prompt priority**: `system_prompt` (inline) > `system_prompt_file` > agent's `system_prompt` > built-in default.

**Note**: `system_prompt_file` supports `%d` placeholder for window summarization (replaced with active message count).

#### Agent-as-Engine: Fallback Chain

When an agent reference is used, the engine inherits the agent's full model list as a fallback chain. If the primary model fails, the next model in the list is tried automatically. This provides resilience for engine calls (e.g., Ollama down → fall back to a cloud provider).

```json
{
  "agents": {
    "summarizer": {
      "strategy": "fallback",
      "system_prompt": "You are a privacy filter...",
      "models": [
        { "provider": "ollama", "model": "qwen2.5-coder:7b" },
        { "provider": "deepseek", "model": "deepseek-chat" }
      ]
    }
  },
  "bouncer": {
    "engine": "summarizer"
  },
  "window": {
    "engine": "summarizer"
  }
}
```

**Structured logging**: Engine calls log the `caller` (`bouncer` or `window`), `agent` name (or `inline`), `provider`, `model`, and `attempt`/`total` for observability.

## `prefix_cache`

Optimizations to improve upstream provider prefix cache hit rates by stabilizing the prompt structure.

| Field                      | Type   | Default             | Description                                                                                                                                                                                   |
| -------------------------- | ------ | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`                  | bool   | `true` (auto)       | Master toggle. Auto-enabled when any sub-field is explicitly set to `true`.                                                                                                                   |
| `cache_mode`               | string | `"explicit"`        | Breakpoint strategy: `"explicit"` (block-level `cache_control` markers) or `"automatic"` (single top-level `cache_control`; forces `cache_system`/`cache_tools`/`cache_messages` to `false`). |
| `pin_system_first`         | bool   | `true`              | Reorder all `system` role messages to the top of the messages array                                                                                                                           |
| `stable_tools`             | bool   | `true`              | Sort `tools[]` array by `function.name` for deterministic ordering                                                                                                                            |
| `cache_system`             | bool   | `true`              | Enable Anthropic `cache_control` marker on the system block (overridden by `cache_mode: automatic`)                                                                                           |
| `cache_tools`              | bool   | `true`              | Enable `cache_control` marker on the tools block (overridden by `cache_mode: automatic`)                                                                                                      |
| `cache_messages`           | bool   | `true`              | Enable `cache_control` marker on the messages block (overridden by `cache_mode: automatic`)                                                                                                   |
| `cache_control_ttl`        | string | `"ephemeral"`       | Default TTL for all breakpoints. Allowed: `"ephemeral"` (5m) or `"1h"`.                                                                                                                       |
| `cache_system_ttl`         | string | `cache_control_ttl` | Per-breakpoint TTL override for the system block (`"ephemeral"` or `"1h"`)                                                                                                                    |
| `cache_tools_ttl`          | string | `cache_control_ttl` | Per-breakpoint TTL override for the tools block (`"ephemeral"` or `"1h"`)                                                                                                                     |
| `cache_messages_ttl`       | string | `cache_control_ttl` | Per-breakpoint TTL override for the messages block (`"ephemeral"` or `"1h"`)                                                                                                                  |
| `openai_breakpoint`        | bool   | `true`              | Inject `prompt_cache_breakpoint` for GPT-5.6+/GPT-5.7 models                                                                                                                                  |
| `openai_mode`              | string | `"implicit"`        | GPT-5.6+ breakpoint mode: `"implicit"` (block breakpoint only) or `"explicit"` (adds top-level `prompt_cache_options`)                                                                        |

**TTL ordering rule**: TTLs must appear in non-increasing order (longer TTLs before shorter). A global `cache_control_ttl` of `"1h"` with any per-breakpoint TTL of `"ephemeral"` is rejected.

## `compaction`

Text compaction applied to all message content (both string and multi-part content arrays).

| Field                      | Type   | Default       | Description                                                                                                                                                     |
| -------------------------- | ------ | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`                  | bool   | `true` (auto) | Master toggle. Auto-enabled when any sub-field is explicitly set to `true`.                                                                                     |
| `normalize_line_endings`   | bool   | `true`        | Convert CRLF to LF                                                                                                                                              |
| `trim_trailing_whitespace` | bool   | `true`        | Remove trailing spaces/tabs from each line                                                                                                                      |
| `collapse_blank_lines`     | bool   | `true`        | Collapse runs of 3+ blank lines to max 2                                                                                                                        |
| `compaction_preset`        | string | `""`          | Compaction preset: `"aggressive"` (all features), `"balanced"` (whitespace + JSON minify), or `"minimal"` (disabled). Individual fields override preset values. `balanced` is byte-stable across turns; `aggressive` additionally enables history-relative pruning — prefer `balanced` for cache-rich providers. |
| `json_minify`              | bool   | `true`        | Minify the final JSON body with `json.Compact`                                                                                                                                                                                  |
| `prune_stale_tools`        | bool   | `false`       | Compact old assistant+tool response pairs into summary placeholders                                                                                                                                                             |
| `tool_protection_window`   | int    | `4`           | Number of most recent messages to protect from tool call pruning                                                                                                                                                                |
| `mutation_window`          | int    | `64`          | Number of most recent messages eligible for history mutations (tool and thought pruning). Older messages are left byte-identical so the upstream prompt-cache prefix survives across turns.                                                     |
| `prune_thoughts`           | bool   | `false`       | Strip reasoning blocks from assistant messages to save context tokens                                                                                                                                                           |

Compaction runs after redaction, before engine interception. JSON minify runs at the very end of the pipeline. **Cache impact:** whitespace/JSON normalization is idempotent (the same message compacts to the same bytes every turn, preserving the prefix); history-relative pruning (`prune_stale_tools`/`prune_thoughts`) mutates older messages and can invalidate the prefix, though it is bounded to the last `mutation_window` messages so the stable prefix survives.

### Stale Tool Call Pruning

When `prune_stale_tools` is enabled, the gateway scans the messages array backwards (from oldest to newest) for completed tool execution pairs: an `assistant` message containing `tool_calls`, immediately followed by one or more `tool` messages with the results. When such a pair is found outside the protection window, both the assistant message and its tool responses are replaced with a single summary message:

```
[System] Tool 'tool_name' was executed previously. Result compacted to save context window.
```

The tool name is extracted from the first tool call's `function.name` field. If unavailable, the `tool_call_id` is used as a fallback.

**Protection window**: The last `tool_protection_window` messages (default: 4) are never modified, preserving the LLM's immediate reasoning context including the most recent tool calls.

**Safety**: Orphaned tool calls (assistant with `tool_calls` but missing corresponding `tool` response, e.g., due to stream interruption) are left untouched. The pruning is skipped entirely for IDE clients.

### Thought Pruning

When `prune_thoughts` is enabled, the gateway strips reasoning blocks from all `assistant` messages in the conversation history. This targets `<think.../think>` tags used by reasoning models (DeepSeek, OpenRouter, Groq, Gemini):

**Text tag pruning:** Inside the `content` string, the gateway looks for the `<think` opening tag and `</think` closing tag. When found:

- Both tags and everything between them are removed.
- The removed block is replaced with `[Reasoning pruned by gateway]`.
- If the opening tag exists but the closing tag is missing (stream interruption), everything from `<think` to the end of the string is replaced.
- Multiple reasoning blocks in a single message are all pruned.

The structured `reasoning_content` field is **not** stripped by thought pruning. It is preserved in the shared pipeline and stripped per-target during request sanitization — only for providers that do not support reasoning.

Uses `strings.Index` (not regex) for zero-allocation scanning of large payloads.

## `window`

Sliding window conversation compaction for long conversations. When the estimated token count exceeds `max_context * trigger_ratio`, older messages are summarized (or truncated) and replaced with a single system summary message.

| Field               | Type             | Default       | Description                                                                                          |
| ------------------- | ---------------- | ------------- | ---------------------------------------------------------------------------------------------------- |
| `enabled`           | bool             | `false`       | Master toggle (off by default)                                                                       |
| `mode`              | string           | `"summarize"` | `"summarize"` (engine), `"truncate"` (hard cut), or `"tfidf"` (relevance-scored, zero network calls) |
| `active_messages`   | int              | `6`           | Number of recent messages to preserve unchanged                                                      |
| `trigger_ratio`     | float            | `0.8`         | Trigger when tokens exceed `max_context * ratio` (0.0-1.0)                                           |
| `summary_max_runes` | int              | `4000`        | Maximum length of the generated summary                                                              |
| `max_context`       | int              | `128000`      | Context window size. Overridden by agent model `max_context` when routing through agents.            |
| `engine`            | string or object | (see below)   | Agent name reference or inline engine configuration for window summarization                         |
| `summary_regen_ratio` | float          | `0.25`        | Hysteresis for cached heads (`summarize` and the `tfidf` head): reuse the head and append the delta verbatim until the history grows by this ratio — the compacted prefix stays byte-identical across turns instead of regenerating every time. |
| `summary_cache_size`  | int            | `512`         | Maximum conversation lineages cached per head cache.                                                 |

**Cache impact:** `summarize` and `tfidf` both replace the older history region with a compacted head. Cached by conversation lineage, the head stays byte-identical as history grows by appends and regenerates only when growth passes `summary_regen_ratio`. The first application still rewrites the head, and each regeneration churns it again; for cache-rich or 1M-context agents leave `enabled: false` and let the provider cache (or agent `cache_aware`) do the work. When a window is required, `truncate`/`tfidf` rewrite less than `summarize`.

## Context-management decision guide

Every history-mutating stage — TF-IDF truncation, window compaction, tool/thought pruning, bouncer summarization — rewrites message content. On a provider with prompt-prefix caching, a rewrite invalidates the cached prefix from the mutation point onward, and a cached read is far cheaper than a miss (DeepSeek off-peak Flash ≈1/50 of the miss rate; the only provider whose discount the static registry models — others need a `PricingOverride.CachedInputCostPer1M` entry before `/statsz` cost shows it). A rewrite that saves a few thousand tokens but drops a 100k-token cached prefix is usually net-negative; token savings and cache savings pull in opposite directions. Choose per provider class:

| Scenario | `tfidf_query_source` | `compaction_preset` | `window` | `soft_limit_tokens` / bouncer | `sticky_provider` | `cache_aware` |
| --- | --- | --- | --- | --- | --- | --- |
| **Cache-rich + large context** (deepseek-flash, Claude 1h TTL, 1M agents) | `self` (or unset) | `balanced` | `false` | leave auto | `lenient` | `auto` |
| **Cache-poor + small context** (aggregator/free tiers, small local models) | `prior_messages` | `aggressive` | `summarize` or `tfidf` | lower to summarize early | `off` | `off` |
| **Mixed chain** (both classes in one agent) | `self` | `balanced` | `false` | leave auto | `lenient` | `off`/`force` |

`cache_aware: auto` keys on the resolved **primary** target; in a mixed chain prefer `off`/`force` so the skip decision matches the target that actually serves.

**Cost of misconfiguration:** watch the derived `cache_hit_ratio` per model on `/statsz` (from `nenya_cache_read_tokens_total`, `nenya_cache_miss_tokens_total`, `nenya_cache_creation_tokens_total` — diagnostic for DeepSeek/Anthropic; OpenAI-style hit-only usage reads `1.0` regardless, compare raw counters there). If the hit ratio falls after enabling a rewrite stage, that stage is paying more cache than it saves. The `cache_aware: auto` policy skips history-wide mutations while the payload fits, leaving the cached prefix intact.

Example — deepseek-flash at 1M context: `hard_limit_tokens: 600000`, `tfidf_query_source: "self"`, `compaction_preset: "balanced"`, `window.enabled: false`, `sticky_provider: "lenient"`, `cache_aware: "auto"`. A matching scenario file lives at `examples/cache-aware-deepseek.config.json` in the repo.

## `response_cache`

In-memory LRU cache for deterministic response caching. Responses are cached by fingerprint of the Bearer token plus a SHA-256 of the request payload (per-key isolation, NENYA-189 — see [[Caching]]). On cache hit, the stored SSE stream is replayed to the client with `X-Nenya-Cache-Status: HIT` header.

| Field                  | Type   | Default                         | Description                                       |
| ---------------------- | ------ | ------------------------------- | ------------------------------------------------- |
| `enabled`              | bool   | `false`                         | Master toggle (off by default)                    |
| `max_entries`          | int    | `512`                           | Maximum number of cached responses (LRU eviction) |
| `max_entry_bytes`      | int    | `1048576` (1 MB)                | Maximum size per cached response                  |
| `ttl_seconds`          | int    | `3600` (1 hour)                 | Time-to-live for cached entries                   |
| `evict_every_seconds`  | int    | `300` (5 minutes)               | Background eviction sweep interval                |
| `force_refresh_header` | string | `"x-nenya-cache-force-refresh"` | HTTP header name that bypasses cache when present |

**Cache key**: `"auth:" + hex(sha256(bearer token)) + ":" + hex(sha256(canonical fields))` — canonical fields are `model`, `messages`, `temperature`, `top_p`, `max_tokens`, `tools`, `tool_choice`, `response_format`, `stop`, `stream`. The semantic index is partitioned per bearer token and per model — cross-key semantic hits are misses by design.

**Bypass**: Send any non-empty value for the configured `force_refresh_header` to force a cache miss.

## `agents`

Named agent definitions with model fallback chains and optional system prompts. When a request specifies `model: "<agent_name>"`, the gateway routes through the agent's model list.

### Model Shorthand

Models listed in the built-in **Model Registry** can be specified as plain strings. Provider and `max_context` are resolved automatically:

```json
{
  "agents": {
    "build": {
      "strategy": "fallback",
      "models": ["gemini-2.5-flash", "deepseek-reasoner"]
    }
  }
}
```

#### Model Object Notation

For custom or local models (not in the registry), or to override registry defaults, use full objects:

```json
{
  "agents": {
    "build": {
      "strategy": "fallback",
      "models": [
        "gemini-2.5-flash",
        {
          "provider": "ollama",
          "model": "qwen2.5-coder:7b",
          "max_context": 32000,
          "url": "http://localhost:11434/v1/chat/completions"
        },
        {
          "provider": "zen",
          "model": "claude-opus-4-7",
          "format": "anthropic",
          "max_context": 200000
        }
      ]
    }
  }
}
```

Both styles can be mixed in the same `models` array.

#### Model Selector Syntax

Model entries support flexible selectors that expand at runtime against the discovery catalog. You can select models by provider name, model name, or regex patterns — in any combination:

```json
{
  "agents": {
    "all-deepseek": {
      "models": [{ "provider": "deepseek" }]
    },
    "all-gemini-flash": {
      "models": [{ "provider": "gemini", "model_rgx": ".*flash.*" }]
    },
    "all-gpt4": {
      "models": [{ "model_rgx": "^gpt-4.*$" }]
    }
  }
}
```

**Selector rules:**

| Fields set                        | Behavior                                                              |
| --------------------------------- | --------------------------------------------------------------------- |
| `provider` only                   | All discovered models from that provider                              |
| `model` only                      | All providers offering that exact model (deferred provider expansion) |
| `provider` + `model`              | Static entry, pinned to exactly one provider+model                    |
| `provider` + `model_rgx`          | All models matching the regex from that provider                      |
| `provider_rgx` only               | All models from providers matching the regex                          |
| `model_rgx` only                  | All models matching the regex across all providers                    |
| `provider_rgx` + `model_rgx`      | All catalog entries matching both regexes                             |
| String shorthand (`"model-name"`) | Deferred provider expansion — all providers offering the model        |

Static fields (`provider`, `model`) act as exact filters. Regex fields (`provider_rgx`, `model_rgx`) act as pattern matchers. When both are set on the same dimension (e.g., `provider` + `provider_rgx`), both must match (AND logic).

#### Regex Patterns

Model entries can use regex patterns to dynamically match against the discovery catalog. This enables auto-updating agent model lists when new models appear at providers without manual config changes.

```json
{
  "agents": {
    "all-flash": {
      "strategy": "round-robin",
      "models": [
        { "provider_rgx": "^gemini$", "model_rgx": "^gemini-2\\.5-flash" },
        { "provider": "anthropic", "model_rgx": "^claude-3\\.5-sonnet" }
      ]
    },
    "mixed": {
      "strategy": "fallback",
      "models": [
        "claude-sonnet-4-20250514",
        { "provider_rgx": "^deepseek$", "model": "deepseek-chat" }
      ]
    }
  }
}
```

**Precedence rules:**

- `provider` only — expands to all models from that provider (catalog first, then ModelRegistry fallback)
- `model` only — expands to all providers offering that exact model (deferred provider expansion)
- `provider` + `model` — static entry, used as-is
- `provider` + `model_rgx` — static provider, regex model from that provider's catalog
- `provider_rgx` + `model` — regex provider match, static model name
- `provider_rgx` + `model_rgx` — full regex, expands to all matching catalog entries
- `provider_rgx` only — all models from providers matching the regex
- `model_rgx` only — all models matching the regex across all providers

Static fields always win over regex when both are present on the same key. When both static and regex are set on the same dimension (e.g., `provider` + `provider_rgx`), both conditions must be satisfied (AND logic).

> **Note:** If both static and regex fields are set on the same entry (e.g., both `provider` and `provider_rgx`), a warning is logged at startup. The dynamic field takes precedence — but the config is likely a mistake.

**Resolution:**

1. For each model entry with `provider_rgx` or `model_rgx`, expand against the discovery catalog
2. Static entries (no regex) pass through unchanged
3. Results are cached per-agent keyed on catalog timestamp and regex hash
4. If discovery catalog is unavailable, static entries are used as-is

| Field                        | Type    | Default         | Description                                                                                                                                                                                                                       |
| ---------------------------- | ------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `strategy`                   | string  | `"round-robin"` | Routing across the model chain: `"round-robin"` (rotate per request), `"fallback"` (always start at index 0), or `"sticky"` (pin sessions to a provider/model for prefix-cache warmth). See [[Routing#Agent Routing Strategies]]. |
| `sticky_session_ttl_seconds` | int     | `3600`          | Idle timeout (max `86400`) for session pins. Validated for **every** strategy (NENYA-196): `fallback`/`round-robin` agents still use the pin for credential-only affinity, so the TTL applies to them too. Non-positive falls back to the default.                                                                                                                      |
| `cooldown_seconds`           | int     | `60`            | Seconds to skip a model after a retryable error                                                                                                                                                                                   |
| `cache_aware`                | string  | `off`           | Prefix-preserving dispatch: `auto` skips the history-wide window compaction and the tail TF-IDF prune when the resolved primary provider caches prompt prefixes automatically (built-in deepseek, anthropic, openai) and the payload fits the hard limit; `force` skips them regardless of provider; `off` (default) runs the full pipeline. Security interceptors always run. `auto` keys on the provider name (renamed/custom cache-rich providers should use `force`). |
| `auto_cache_breakpoints`     | bool    | `false`         | Opt-in automatic Anthropic prompt-cache anchoring (NENYA-185): when the client sent **no** `cache_control` mark anywhere (a deep scan includes `extra_body`/`extra_content`) and the request has prior history, the gateway injects its own breakpoints at the stable prefix — end of the leading system run + last stable history message. Stands down on any client mark, one-shot requests, `prefix_cache.enabled: false`, or window-compacted history. Requires an Anthropic-format target. Outcomes: `nenya_auto_cache_breakpoints_total{outcome}`. |
| `slow_call_threshold_seconds` | `*int` | inherited       | Per-agent slow-call threshold (NENYA-153): overrides `governance.slow_call_threshold_seconds`; `0` disables for this agent; negative or >24h rejected at boot.                                                                   |
| `failure_threshold`          | int     | `5`             | Circuit breaker: consecutive failures before tripping to Open state. Resolved per circuit key `agent:provider:model` (NENYA-204); `0`/omitted inherits the default.                                                                                                                               |
| `success_threshold`          | int     | `1`             | Circuit breaker: consecutive successes in HalfOpen to recover to Closed state. Resolved per circuit key (NENYA-204); `0`/omitted inherits the default.                                                                                                                                            |
| `max_retries`                | int     | `0`             | Cap on retry attempts per request (0 = unlimited)                                                                                                                                                                                 |
| `system_prompt`              | string  | `""`            | Inline system prompt injected as the first message (only if no existing system message, unless `force_system_prompt` is true).                                                                                                    |
| `system_prompt_file`         | string  | `""`            | Path to system prompt file. Lower priority than `system_prompt`.                                                                                                                                                                  |
| `force_system_prompt`        | bool    | `false`         | If true, always inject the agent's system prompt as the first message, even if the request already contains a system message. The client's system message is preserved after the forced prompt.                                   |
| `mcp`                        | object  | (none)          | Optional Model Context Protocol server integration. See [[MCP Integration]] for details.                                                                                                                                          |
| `models`                     | array   | (required)      | List of model entries (strings or objects) to try in order. Strings are looked up from the model registry. Objects can be static (`provider`+`model`) or dynamic (`provider_rgx`/`model_rgx` for catalog expansion).              |
| `budget_limit_usd`           | float64 | `0` (disabled)  | Per-agent cumulative budget limit in USD. 0 = no limit. Logged but not yet enforced.                                                                                                                                              |
| `cache_salt`                 | string  | `""`            | Tenant isolation salt injected as `cache_salt` for vLLM/OpenAI-compatible providers. Used when the API key has no `cache_salt`. Max 64 characters (validation applied).                                                           |

Each model entry (object form):

| Field                   | Type     | Description                                                                                                                                                                                                                                                                                                                     |
| ----------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `provider`              | string   | Provider name (must match a key in `providers` or a built-in). If set without `model`, expands to all models from that provider.                                                                                                                                                                                                |
| `model`                 | string   | Model identifier sent to the upstream API. If set without `provider`, expands to all providers offering this model (deferred provider expansion).                                                                                                                                                                               |
| `format`                | string   | (optional) Override wire format for this model. `"openai"` (default), `"anthropic"` (full request body + SSE response conversion to Anthropic Messages API), `"gemini"` (URL routing only; body/SSE conversion handled by Gemini provider adapter), `"openai-responses"` (NENYA-337: the request converts to an OpenAI **Responses API** create request and dispatches to the provider's `format_urls` entry — `https://api.openai.com/v1/responses` on the built-in `openai` provider; the Responses reply converts back to the client's shape, streaming or buffered). Use `"openai-responses"` for models that reject function tools + `reasoning_effort` on `/v1/chat/completions` (e.g. gpt-6-luna, gpt-6.2-sol): the agent keeps `reasoning_effort` and tools — the effort rides as `reasoning:{effort}` and tool definitions are flattened to the Responses shape, with chat-only parameters (`stop`, `logprobs`, penalties, `n`, …) dropped and surfaced on `X-Nenya-Dropped-Content`/logs. When set, takes precedence over catalog and static registry resolution.     |
| `provider_rgx`          | string   | Regex pattern to match provider names from the discovery catalog. Expands to all models from matching providers.                                                                                                                                                                                                                |
| `model_rgx`             | string   | Regex pattern to match model names from the discovery catalog. Expands to all models matching the pattern.                                                                                                                                                                                                                      |
| `url`                   | string   | (optional) Override provider URL for this specific model                                                                                                                                                                                                                                                                        |
| `max_context`           | int      | Context window size for token budgeting and window compaction                                                                                                                                                                                                                                                                   |
| `max_output`            | int      | Maximum output tokens for this model                                                                                                                                                                                                                                                                                            |
| `required_capabilities` | []string | (optional) Required model capabilities. Models without matching capabilities are skipped. Values: `"vision"`, `"tool_calls"`, `"reasoning"`, `"content_arrays"`, `"stream_options"`, `"auto_tool_choice"`. Capabilities are determined from provider API responses, static registry entries, or heuristic model name inference. |

**String shorthand**: If the entry is a string, it must exist in the built-in Model Registry. The registry resolves `provider` and `max_context` automatically. If the model is not found, configuration loading fails with an error.

**System prompt injection**: If `system_prompt` or `system_prompt_file` is set, the prompt is injected as the first message in the array only when no existing system message is present. If `force_system_prompt` is true, the agent's system prompt is always injected first, even if the request already contains a system message (the client's system message is preserved after the forced prompt).

## `providers`

Upstream LLM provider registry. Built-in providers are automatically loaded from the internal Provider Registry.

### Secret references (env:/file:)

A `secrets.json` `provider_keys` value may be a live reference — see [[Secrets]] and the Secrets section at the end of this page for resolution semantics, the symlink-aware path guard, and the `nenya config set` credential-leaf notes.

### Per-provider network settings (NENYA-137)

| Field       | Default                     | Description |
| ----------- | --------------------------- | ----------- |
| `ca_bundle` | `network.ca_bundle` (empty) | Path to a PEM certificate bundle appended to the system roots for this provider's TLS connections — a private CA grants trust without disabling system trust. Validated at startup (readable + parseable PEM). |
| `proxy_url` | `network.proxy_url` (empty) | Egress proxy for dispatches to this provider (`http`, `https`, `socks5`, or `socks5h`). Validated at startup. |
| `idle_conn_timeout_seconds` | int (sec) | `60` | Transport-level keep-alive pool idle timeout (NENYA-47; 60s since v0.23.0, was 90): providers terminate idle pooled connections at their own horizons — Meta's edge closes at ~70s, so the old 90s default sat INSIDE a horizon and pooled connections died as mid-request RSTs; 60s recycles before every known horizon (Google Frontend ~240s). google providers: explicit `210` recommended. Non-default → dedicated cloned transport. A 429-exhaustion cooldown proactively drops the provider's pooled idle connections. |
| `max_idle_conns_per_host` | int | `10` (fleet floor) | Per-provider idle-connection pool floor (`http.Transport.MaxIdleConnsPerHost`, v0.22.0): Go's library default of 2 churns connections under bursty fan-out (repeated reopen storms). The fleet floor is 10; high-concurrency providers can raise it. `0` = fleet default; capped at `1000`. Non-default → dedicated cloned transport. |
| `h2_ping_timeout_seconds` | int (sec) | `0` (off) | Per-provider HTTP/2 liveness window (`http.HTTP2Config.SendPingTimeout`, v0.22.0): when no frame arrives on an HTTP/2 connection within the window, the transport health-checks it with a ping frame and drops half-open connections before a request fails on them. `0` = Go default (health checks off). Capped at `3600` (1h). Applies to TLS/ALPN-negotiated HTTP/2 upstreams; the ollama loopback transport and `/proxy/` passthrough keep fleet semantics. |

Fleet-wide defaults live in the `network` section: `{"network": {"ca_bundle": "/etc/nenya/corp-ca.pem", "proxy_url": "http://egress:3128"}}`. When neither is set, standard `HTTPS_PROXY`/`NO_PROXY` environment variables apply (loopback always direct under the environment default); an explicit `proxy_url` routes ALL hosts including loopback — the ollama provider is special-cased to never inherit the fleet proxy, so local engines stay direct unless explicitly overridden. Known limitation: per-provider overrides apply to dispatches and validation pings, but non-ollama discovery fetches use the fleet-default client.

### MCP tool-surface policy (NENYA-162)

Under each `mcp_servers.<name>` entry:

| Field          | Default | Description |
| -------------- | ------- | ----------- |
| `tool_include` | —       | `*`/`?` globs (or exact names) over the server's OWN tool names (the raw name, not the advertised `server__tool`). When non-empty, ONLY matching tools are injected. |
| `tool_exclude` | —       | Same grammar; matching tools are never injected. Exclude always wins over include. |
| `tool_digests` | —       | Tool-definition integrity digests (v0.23.0, NENYA-487): tool name → expected SHA-256 (64-char lowercase hex, the `mcp.ToolDigest` output over name/description/full input schema). Re-verified at EVERY injection — a definition that drifted since discovery is never forwarded. Tools without a configured digest pass (opt-in per tool); mismatches WARN + `nenya_mcp_tool_digest_mismatch_total{server, action}`; compute failures drop (fail closed). Validated at load. |
| `digest_action` | `drop`  | The response to a digest mismatch (NENYA-487): `drop` removes the mismatching tool only; `drop_all` refuses the server's ENTIRE tool set for the request (for operators who treat any drift as server compromise). |

Agent knobs (`agents.<name>.mcp`):

| Field               | Default | Description |
| ------------------- | ------- | ----------- |
| `tool_search`       | `0`     | Opt-in relevance-based tool selection, applied PER SERVER: granted tools are scored against the conversation's own terms (name hits 1.5× description hits, scaled by inverse document frequency) and only the top N plus `tool_search_floor` are injected (token relief on large servers). Same terms → same set (deterministic), so the upstream surface is stable per conversation. `0`/absent = the full granted set. |
| `tool_search_floor` | —       | Exact server tool names ALWAYS injected when `tool_search` is enabled, regardless of relevance; globs rejected at load. |
| `tool_stability_ttl_seconds` | `0` | Cache-stable tool declarations (NENYA-396, v0.22.0): a tool injected for a conversation stays injected this many seconds after its last fresh selection (hysteresis, keyed per agent/conversation/server), so the injected declarations region — part of the provider prompt-cache prefix — stops changing on every turn; a tool decays only after the window, and a name the server's catalog dropped never resurfaces. Independently of the TTL, the injected set serializes in canonical name order whenever `tool_search` is on (the same set renders byte-identically regardless of relevance order). Requires `tool_search > 0`; negative, or set while selection is off, is rejected at load. Retention is reported by the `selected_stable` outcome. |

Loop correctness: a model calling an MCP tool that was NOT injected in that session gets a structured `[unavailable tool: <name>]` error result inside the tool loop — never a silent drop. Outcomes: `nenya_mcp_tool_search_total{outcome}` (`selected`, `selected_full_catalog`, `noninjected_call_refused`, `selected_stable` — the NENYA-396 TTL-preservation layer retained tools the fresh selection alone would not have injected).

| Name           | URL                                                                        | Auth Style      |
| -------------- | -------------------------------------------------------------------------- | --------------- |
| `gemini`       | `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions` | `bearer+x-goog` |
| `deepseek`     | `https://api.deepseek.com/chat/completions`                                | `bearer`        |
| `moonshot`     | `https://api.moonshot.cn/v1/chat/completions`                              | `bearer`        |
| `zai`          | `https://api.z.ai/api/paas/v4/chat/completions`                            | `bearer`        |
| `groq`         | `https://api.groq.com/openai/v1/chat/completions`                          | `bearer`        |
| `together`     | `https://api.together.xyz/v1/chat/completions`                             | `bearer`        |
| `anthropic`    | `https://api.anthropic.com/v1/messages`                                    | `anthropic`     |
| `mistral`      | `https://api.mistral.ai/v1/chat/completions`                               | `bearer`        |
| `xai`          | `https://api.x.ai/v1/chat/completions`                                     | `bearer`        |
| `perplexity`   | `https://api.perplexity.ai/chat/completions`                               | `bearer`        |
| `cohere`       | `https://api.cohere.com/v1/chat/completions`                               | `bearer`        |
| `deepinfra`    | `https://api.deepinfra.com/v1/chat/completions`                            | `bearer`        |
| `openrouter`   | `https://openrouter.ai/api/v1/chat/completions`                            | `bearer`        |
| `nvidia_free`  | `https://integrate.api.nvidia.com/v1/chat/completions`                     | `bearer`        |
| `qwen_free`    | `https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`       | `bearer`        |
| `minimax_free` | `https://api.minimax.chat/v1/chat/completions`                             | `bearer`        |
| `sambanova`    | `https://api.sambanova.ai/v1/chat/completions`                             | `bearer`        |
| `cerebras`     | `https://api.cerebras.ai/v1/chat/completions`                              | `bearer`        |
| `github`       | `https://models.inference.ai.azure.com/chat/completions`                   | `bearer`        |
| `moonshot`     | `https://api.moonshot.cn/v1/chat/completions`                              | `bearer`        |
| `ollama`       | `http://127.0.0.1:11434/v1/chat/completions`                               | `none`          |
| `zen`          | `https://opencode.ai/zen/v1/chat/completions`                              | `bearer`        |

To add or override a provider:

```json
{
  "providers": {
    "openai": {
      "url": "https://api.openai.com/v1/chat/completions",
      "auth_style": "bearer"
    },
    "ollama": {
      "url": "http://127.0.0.1:11434/v1/chat/completions",
      "timeout_seconds": 300
    }
  }
}
```

| Field                         | Type              | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ----------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `url`                         | string            | Upstream chat completions endpoint                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `auth_style`                  | string            | `"bearer"`, `"bearer+x-goog"` (Gemini), `"anthropic"` (Anthropic), `"azure"` (Azure OpenAI), or `"none"` (Ollama)                                                                                                                                                                                                                                                                                                                                                            |
| `format_urls`                 | map[string]string | Maps wire format to endpoint URL override. Enables per-model wire format routing (e.g., `{"anthropic": "https://opencode.ai/zen/v1/messages"}`). See Per-Model Wire Format section.                                                                                                                                                                                                                                                                                          |
| `peak_windows`                | []object          | Peak pricing windows (UTC) for time-of-day rate cards: `[{"start":"01:00","end":"04:00","weekdays_only":true}]`. Half-open `[start, end)`; `weekdays_only` restricts to Mon–Fri; any number of windows; empty inherits the built-in (DeepSeek declares two). Every other hour is off-peak. See [COST_MODEL.md](COST_MODEL.md).                                                                                                                                               |
| `timeout_seconds`             | int               | Per-provider timeout in seconds. For the `ollama` provider, sets the HTTP transport's `ResponseHeaderTimeout` (time-to-first-byte). For other providers, applies as a request context timeout on `/v1/embeddings` and `/v1/responses` endpoints. Also used as a fallback for engine calls (`bouncer.engine`, `window.engine`) when the engine's own `timeout_seconds` is not explicitly set. Default: `30` (transport-level).                                                |
| `stream_idle_timeout_seconds` | int               | Per-provider stall detection timeout override (in seconds). When set and greater than 0, overrides the global `governance.stream_idle_timeout_seconds` for this provider only. Useful for reasoning providers that require longer timeouts without affecting all providers. When 0, uses the global default (300s). Capped at `86400` (24h). Applies to both `/v1/chat/completions`/`/v1/messages` (with SSE parser) and `/proxy/` passthrough (byte-level stall detection). |
| `retryable_status_codes`      | []int             | Provider-level override for retryable status codes. **Replaces** both global and built-in defaults for this provider. If not set, falls back to `governance.retryable_status_codes`, then built-in defaults `[429, 500, 502, 503, 504, 529, 520, 521, 522, 523, 524, 525, 526]` (520–526 = Cloudflare's transient origin-failure family, NENYA-168). `retryable_phrases` (case-insensitive body substrings, e.g. aggregator-relayed upstream failures) can also make a 4xx retryable/failover-able.                                                                                                     |
| `ratelimit_max_rpm`           | int               | Per-provider override for max requests per minute. Overrides global `governance.ratelimit_max_rpm` (default 15).                                                                                                                                                                                                                                                                                                                                                             |
| `ratelimit_max_tpm`           | int               | Per-provider override for max tokens per minute. Overrides global `governance.ratelimit_max_tpm` (default 250000).                                                                                                                                                                                                                                                                                                                                                           |
| `api_key`                     | string            | Legacy single API key. Deprecated in favor of `accounts` for multi-account support. Placeholder/template values refuse boot (see [[Secrets]] weak-credential refusal); the check is skipped when `accounts` are present. An `env:`/`file:` value is written verbatim by `config set` — reference resolution runs only over secrets.json `provider_keys` (a literal api_key here is a valid serving credential via the provider's default account); JSON `null` removes the config-file leaf only.                                                                                                                       |
| `accounts`                    | []AccountConfig   | Multi-account credential pool with LRU selection and error classification. See Multi-Account Per-Provider Keys below.                                                                                                                                                                                                                                                                                                                                                        |
| `thinking`                    | ThinkingConfig    | Per-provider thinking/reasoning mode configuration for reasoning-capable models. See Thinking Configuration below.                                                                                                                                                                                                                                                                                                                                                           |
| `allowed_models`              | []string          | RE2 regex patterns for model allowlist filtering on this provider. Models that do not match any pattern are excluded from `/v1/models` discovery and blocked in routing (400 error). Empty/omitted = all models allowed. Use `^…$` anchoring for exact pinning.                                                                                                                                                                                                              |
| `models_hidden`               | []string          | RE2 patterns identifying canonical model IDs excluded from `/v1/models` while remaining fully routable (NENYA-200) — internal spellings, retired IDs, unadvertised aliases. Listing-only visibility: a hidden ID still surfaces in `/statsz` and `/metrics` once used. The Anthropic dialect ignores pagination parameters and always reports `has_more: false`. |
| `allow_byok`                  | bool              | Accept a caller-supplied upstream credential for this provider (NENYA-195). Requires `governance.byok.enabled` and the `byok` key permission; see [[Security]].                                                                                                                                                                                                                                                                                                              |
| `non_chat_models`             | []string          | RE2 patterns classifying models NOT served by the chat endpoint (System One decision models). Since NENYA-180 the marker is provider-agnostic: when the field is **omitted** the provider inherits the built-in defaults `["^jev-"]`, so a decision-only model discovered on ANY provider is classified too. **Presence matters**: an explicit list (including `[]`) replaces the defaults — the opt-out for a provider that legitimately serves a chat model named `jev-…`. Chat requests naming a classified model fail fast with `400 error_kind=invalid_request`; drops counted in `nenya_non_chat_models_dropped_total{provider}`. |
| `idempotency_header`          | string (tri-state)| The request header this provider accepts an idempotency key on (NENYA-165) — e.g. the built-in `anthropic` default `"Idempotency-Key"` (the Messages API replays the original response for a repeated key). Unset inherits the built-in default; an explicit `""` declares the provider supports none; any other value is the header name to set. The key is bound to the BODY: every attempt that re-sends an identical body (retry-in-place, failover between accounts of the same provider) presents the SAME key — the double-billing case — while a re-dispatch of a modified body (MCP multi-turn iteration, stream continuation, corrective retry) is re-keyed. Client keys are forwarded (trimmed, visible ASCII, ≤255 chars) for the first body; otherwise `nenya-<hash>` is synthesized from the body digest + per-request nonce. |
| `cache_affinity`              | string            | Where the provider's prompt-cache affinity key rides (NENYA-158): `body` (default for xai/openai) injects the `prompt_cache_key` body field; `header` maps the per-conversation session identity onto the `Session-Id` request header (Codex-class upstreams route their prompt cache on the session id and ignore the body field). A client-supplied `prompt_cache_key` always wins. |
| `header_filters`              | map[string]object | Per-target filtering of individual values inside multi-value request headers at dispatch (NENYA-201). Key = header name (canonical, e.g. `"Anthropic-Beta"`); value = `{"allow": [...], "deny": [...]}` with case-insensitive substring patterns matched against each comma-separated value; `allow` applies first, then `deny`; a header left with no values is removed. Use to strip a versioned beta flag one backend rejects while keeping it for others. Never filter `Authorization`/`X-Api-Key` — an `allow` whose patterns don't match the secret strips the credential. Counted in `nenya_header_values_filtered_total{provider,header}`. |

**Note**: The `BaseURL` field is automatically derived from `url` by stripping the path component. This is used by the `/proxy/{provider}/*` passthrough endpoint to construct arbitrary provider URLs. For example, if `url` is `https://api.anthropic.com/v1/messages`, the derived `BaseURL` is `https://api.anthropic.com`, allowing passthrough to `/proxy/anthropic/v1/models`.

**Per-key rate limits & token budgets (NENYA-20):** entries under `secrets.json` → `api_keys` accept `ratelimit_max_rpm` (requests/minute, fixed window, enforced after auth — denial `429 rate_limited`), `token_budget_daily` (per-key UTC-day token budget; pre-dispatch estimates are non-refundable reservations), and `budget_tier` (`always` default | `fill`). Providers accept `token_budget_daily` (UTC-day provider budget): once exhausted, a target is **skipped** for `fill`-tier keys (the sweep advances to a later target with headroom; re-checked on every dispatch, including the MCP tool loop and stream continuations) while `always` keys are served; when every target was skipped for that reason the client gets `429 provider_budget`. The per-key budget denial is terminal (`429 key_budget`) because failing over cannot help the caller's own budget (NENYA-188). Passthrough endpoints do not reserve. Usage is exposed under `key_usage` in `/statsz`; all counters are in-memory (single-process).

API keys are loaded from the secrets file via `provider_keys` (keyed by provider name). See [[Secrets]].

### Gemini `auth_style: "bearer+x-goog"`

Gemini requires both `Authorization: Bearer <key>` and `x-goog-api-key: <key>` headers. The `bearer+x-goog` auth style sets both automatically.

### Anthropic `auth_style: "anthropic"`

Anthropic uses `x-api-key` header instead of `Authorization: Bearer`. The adapter performs full OpenAI↔Anthropic format conversion automatically — send standard OpenAI-format requests and Nenya handles the rest.

### Azure `auth_style: "azure"`

Azure OpenAI uses `api-key` header instead of `Authorization: Bearer`.

### Gemini `extra_content` (Thought Signatures)

Gemini 3 models include `extra_content.google.thought_signature` in tool_calls responses. Nenya preserves this field (it is required for multi-turn function calling with Gemini 3) and adds the missing `index` field to comply with the OpenAI spec.

### Multi-Account Per-Provider Keys

For high-volume providers with multiple API keys or credentials, configure a multi-account pool for automatic LRU selection with error classification and exponential backoff.

**Configuration:**

```json
{
  "providers": {
    "openai": {
      "url": "https://api.openai.com/v1/chat/completions",
      "accounts": [
        {
          "id": "account-1",
          "type": "apikey",
          "credential": "sk-proj-xxxxx"
        },
        {
          "id": "account-2",
          "type": "apikey",
          "credential": "sk-proj-yyyyy"
        }
      ],
      "ratelimit_max_rpm": 500,
      "ratelimit_max_tpm": 2000000
    }
  }
}
```

**AccountPool Behavior:**

- **LRU Selection**: Uses least-recently-used strategy with mutex-protected access
- **Error Classification**: classifier branches on auth (401/403), rate_limit (429), server (5xx), and unknown status classes with semantic cooldowns. **Cooldown scope follows the upstream signal (NENYA-170)**: a 429 whose body scopes the limit to a specific model (per-model quota fields, the model named in the message) locks only that model on the account (`model_locks`), leaving sibling models servable; any unrecognized signal fails safe to the account scope and benches the whole credential. Repeated model-scoped 429s escalate through a per-model backoff level, lengthening the scoped lock without charging the account-level backoff.
- **Exponential Backoff**: Rate-limited and quota-exceeded accounts receive exponentially increasing backoff (±5% jitter)
- **Model Locks**: Failed models on an account are locked until cooldown expires (tracked in `model_locks`)
- **Graceful Degradation**: If multi-account is unavailable, falls back to legacy single-key path

**Account Status Management:**

Account state is persisted in `<provider>.accounts.json` files in the config directory (deadlines serialize as RFC3339 wall time — an expired-on-load deadline reconciles to servable):

```json
[
  {
    "id": "account-1",
    "credential_type": "apikey",
    "credential": "sk-proj-xxxxx",
    "status": "active",
    "rate_limited_until": "0001-01-01T00:00:00Z",
    "last_used": "2025-05-19T12:00:00Z",
    "model_locks": {},
    "backoff_level": 0,
    "created_at": "2025-05-19T10:00:00Z"
  }
]
```

**Supported Credential Types:**

| Type     | Description                       |
| -------- | --------------------------------- |
| `apikey` | Standard API key (most providers) |
| `oauth`  | OAuth bearer token                |
| `cookie` | Cookie-based authentication       |

**Account Status:**

| Status     | Behavior                                                 |
| ---------- | -------------------------------------------------------- |
| `active`   | Normal operation, eligible for selection                 |
| `error`    | Last request failed (short cooldown)                     |
| `disabled` | Permanently excluded from rotation (manual intervention) |

See [[Secrets]] for detailed account management and error classification.

### Thinking Configuration

Configure thinking/reasoning mode for reasoning-capable models (e.g., DeepSeek v4, z.ai GLM, Gemini). This controls how models return structured reasoning tokens (`reasoning_content` field).

**Per-Provider Configuration:**

```json
{
  "providers": {
    "zai": {
      "url": "https://api.z.ai/api/paas/v4/chat/completions",
      "thinking": {
        "enabled": true,
        "clear_thinking": false
      }
    },
    "deepseek": {
      "url": "https://api.deepseek.com/chat/completions",
      "thinking": {
        "enabled": true,
        "clear_thinking": false
      }
    }
  }
}
```

**ThinkingConfig Fields:**

| Field            | Type | Default | Description                                                                                                                             |
| ---------------- | ---- | ------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`        | bool | `true`  | Enable thinking mode for reasoning-capable models on this provider.                                                                     |
| `clear_thinking` | bool | `false` | Strip `reasoning_content` from responses when thinking is enabled. When `true`, only the final text response is returned to the client. |

> **Note:** Per-model thinking metadata (`min`, `max`, `zero_allowed`, `dynamic_allowed`, `levels`) is defined in the internal `ModelRegistry` and configured on a per-model basis. These values are not user-configurable via `providers.<name>.thinking` — they affect model behavior at the registry level.

**Integration:**

- **z.ai**: Auto-activates thinking for GLM-4.6/4.7 models; temperature defaults to 1.0 when thinking is enabled.
- **DeepSeek**: `reasoning_content` is mandatory in multi-turn conversations with tool calls — the gateway preserves this field for reasoning providers and strips it for others.
- **Request Sanitization**: `reasoning_content` is preserved in the shared pipeline and stripped per-target during request sanitization for providers that do not support reasoning.

### Billing Configuration

Billing-aware routing configuration per provider, enabling scenarios like using only free models when credits run out.

**BillingConfig Fields:**

| Field                       | Type     | Description                                                                     |
| --------------------------- | -------- | ------------------------------------------------------------------------------- |
| `model`                     | string   | Billing model: `"subscription"`, `"credit"`, `"free"`, or `"mixed"`.            |
| `period`                    | string   | Billing period: `"weekly"` or `"monthly"`.                                      |
| `period_hours`              | int      | Period length in hours (for period reset automation).                           |
| `included_usd`              | float64  | Included credit amount for computing utilization ratio.                         |
| `balance_usd`               | float64  | Static balance (used only if `quota_source: none`).                             |
| `quota_source`              | string   | Quota source: `"none"`, `"api"`, or `"headers"`.                                |
| `quota_url`                 | string   | URL to fetch quota (for `api` source).                                          |
| `quota_interval`            | string   | Poll interval (e.g., `"1h"`, `"30m"`).                                          |
| `quota_timeout_seconds`     | int      | Timeout for quota fetch (default: 10s).                                         |
| `quota_backoff_max_seconds` | int      | Max backoff delay on consecutive quota fetch failures (default: 300s).          |
| `quota_extraction`          | object   | Extraction config for parsing quota responses. See BILLING.md for full details. |
| `free_models`               | []string | List of model patterns to treat as free tier.                                   |

See [[Billing]] for full documentation on quota fetchers, extraction modes, and provider-specific configuration.

## Model Registry

Built-in models that can be referenced as string shorthand in agent `models` arrays. Each entry maps to a provider and includes a default `max_context` (in tokens, measured via `tiktoken`/`cl100k_base`) and optionally a `format` for per-model wire format routing.

For the current catalog, query the `/v1/models` endpoint or enable [dynamic discovery](#model-discovery). Models not in this registry (e.g., local Ollama models, custom endpoints) must be specified as full objects with explicit `provider` and `model` fields.

### Model Reference Table

`—` in the price columns means no pricing is configured for that model in the static registry.

DeepSeek rows quote the standard (off-peak) rate; peak hours (01:00–04:00 and 06:00–10:00 UTC Mon–Fri) bill at exactly 2×, and cache-hit input bills at the model's `cached_input_cost_per_1m` ($0.003 for V4.1-Flash, $0.022 for V4-Pro). `deepseek-flash` is the canonical V4.1-Flash ID; `deepseek-v4-flash` and `deepseek-v4.1-flash` remain as legacy static-registry entries. Since 2026-09-14 every `deepseek-v4-pro` request is served by V4.1-Flash at Flash rates until V4.1-Pro launches, so the pro row (†) overstates current spend. See [[Billing]] for the full cost model.

| Model ID                        | Provider        | Max Context (tokens) | Max Output (tokens) | Input Price | Output Price |
| ------------------------------- | --------------- | -------------------: | ------------------: | ----------: | -----------: |
| `gemini-3.1-flash-lite-preview` | gemini          |            1,048,576 |              65,536 |    $0.075/M |      $0.30/M |
| `gemini-3-flash-preview`        | gemini          |            1,048,576 |              65,536 |    $0.075/M |      $0.30/M |
| `gemini-2.5-flash-lite`         | gemini          |            1,048,576 |              65,536 |    $0.075/M |      $0.30/M |
| `gemini-2.5-flash`              | gemini          |            1,048,576 |              65,536 |    $0.075/M |      $0.30/M |
| `deepseek-v4-pro` †             | deepseek        |            1,000,000 |             384,000 |     $0.66/M |      $1.98/M |
| `deepseek-v4-flash`             | deepseek        |            1,000,000 |             384,000 |     $0.15/M |      $0.60/M |
| `deepseek-v4.1-flash`           | deepseek        |            1,000,000 |             384,000 |     $0.15/M |      $0.60/M |
| `deepseek-flash`                | deepseek        |            1,000,000 |             384,000 |     $0.15/M |      $0.60/M |
| `glm-5.1`                       | zai             |              200,000 |             128,000 |     $1.40/M |      $4.40/M |
| `glm-5.2`                       | zai             |            1,000,000 |             128,000 |     $1.40/M |      $4.40/M |
| `glm-5.3`                       | zai-coding-plan |            1,000,000 |             128,000 |     $1.40/M |      $4.40/M |
| `glm-5.3-flash`                 | zai-coding-plan |            1,000,000 |             128,000 |     $0.15/M |      $0.50/M |
| `glm-5-turbo`                   | zai             |              200,000 |             128,000 |     $1.20/M |      $4.00/M |
| `glm-5v-turbo`                  | zai             |              200,000 |             128,000 |     $1.20/M |      $4.00/M |
| `glm-5`                         | zai             |              200,000 |             128,000 |     $1.00/M |      $3.20/M |
| `glm-4.7`                       | zai             |              200,000 |             128,000 |     $0.60/M |      $2.20/M |
| `glm-4.7-flash`                 | zai             |              200,000 |             128,000 |           — |            — |
| `glm-4.7-flashx`                | zai             |              200,000 |             128,000 |     $0.07/M |      $0.40/M |
| `glm-4.6`                       | zai             |              200,000 |             128,000 |     $0.60/M |      $2.20/M |
| `glm-4.6v`                      | zai             |              128,000 |              32,768 |     $0.30/M |      $0.90/M |
| `glm-4.5`                       | zai             |              128,000 |              96,000 |     $0.60/M |      $2.20/M |
| `glm-4.5-air`                   | zai             |              128,000 |              96,000 |     $0.20/M |      $1.10/M |
| `glm-4.5-flash`                 | zai             |              128,000 |              96,000 |           — |            — |
| `glm-4.5v`                      | zai             |               64,000 |              16,384 |     $0.60/M |      $1.80/M |
| `glm-4.5-airx`                  | zai             |              128,000 |              96,000 |     $1.10/M |      $4.50/M |
| `glm-4.5-x`                     | zai             |              128,000 |              96,000 |     $2.20/M |      $8.90/M |
| `glm-4.6v-flash`                | zai             |              200,000 |             128,000 |           — |            — |
| `glm-4.6v-flashx`               | zai             |              200,000 |             128,000 |     $0.04/M |      $0.40/M |
| `glm-4-32b-0414-128k`           | zai             |              128,000 |              16,000 |     $0.10/M |      $0.10/M |
| `nemotron-3-super`              | nvidia_free     |                4,000 |               1,024 |     $0.10/M |      $0.10/M |
| `qwen-3.6-plus`                 | qwen_free       |                8,000 |               8,192 |     $0.10/M |      $0.10/M |
| `minimax-m2.5`                  | minimax_free    |                8,000 |               4,096 |     $0.10/M |      $0.10/M |
| `llama-3.3-70b-versatile`       | groq            |              131,072 |               8,192 |     $0.59/M |      $0.79/M |
| `mixtral-8x7b-32768`            | groq            |               32,768 |               8,192 |     $0.27/M |      $0.27/M |
| `llama-3.1-405b-instruct`       | sambanova       |              128,000 |               4,096 |     $0.10/M |      $0.10/M |
| `llama-3.3-70b`                 | cerebras        |                8,192 |               8,192 |     $0.10/M |      $0.10/M |
| `gpt-4o`                        | github          |                8,000 |               4,096 |     $2.50/M |     $10.00/M |
| `phi-3.5-mini-instruct`         | github          |              128,000 |               4,096 |     $0.10/M |      $0.10/M |
| `qwen2.5-72b-turbo`             | together        |               32,768 |               4,096 |     $0.90/M |      $0.90/M |
| `claude-opus-4-5`               | anthropic       |              200,000 |              64,000 |     $5.00/M |     $25.00/M |
| `claude-opus-4-0`               | anthropic       |              200,000 |              32,000 |    $15.00/M |     $75.00/M |
| `claude-sonnet-4-5`             | anthropic       |              200,000 |              64,000 |     $3.00/M |     $15.00/M |
| `claude-sonnet-4-0`             | anthropic       |              200,000 |              64,000 |     $3.00/M |     $15.00/M |
| `claude-haiku-4-5`              | anthropic       |              200,000 |              64,000 |     $1.00/M |      $5.00/M |
| `claude-3-7-sonnet-20250219`    | anthropic       |              128,000 |               8,192 |     $3.00/M |     $15.00/M |
| `claude-3-5-sonnet-20241022`    | anthropic       |              200,000 |              64,000 |     $3.00/M |     $15.00/M |
| `claude-3-5-haiku-latest`       | anthropic       |              200,000 |               8,192 |     $0.25/M |      $1.25/M |
| `mistral-large-latest`          | mistral         |              256,000 |             262,144 |     $4.00/M |     $12.00/M |
| `mistral-small-latest`          | mistral         |              256,000 |             256,000 |     $0.20/M |      $0.60/M |
| `mistral-medium-latest`         | mistral         |              256,000 |              16,384 |     $2.70/M |      $8.10/M |
| `codestral-latest`              | mistral         |              128,000 |               4,096 |     $0.30/M |      $0.30/M |
| `devstral-medium-latest`        | mistral         |              256,000 |             262,144 |     $0.20/M |      $0.60/M |
| `magistral-medium-latest`       | mistral         |              128,000 |              16,384 |     $2.50/M |      $7.50/M |
| `pixtral-large-latest`          | mistral         |              128,000 |             128,000 |     $0.20/M |      $0.60/M |
| `grok-4`                        | xai             |              256,000 |              64,000 |     $5.00/M |     $15.00/M |
| `grok-4-fast`                   | xai             |            2,000,000 |              32,000 |     $0.50/M |      $5.00/M |
| `grok-3`                        | xai             |              131,072 |               8,192 |     $3.00/M |     $12.00/M |
| `grok-3-fast`                   | xai             |              131,072 |               8,192 |     $0.50/M |      $5.00/M |
| `grok-3-mini`                   | xai             |              131,072 |               8,192 |     $0.50/M |      $5.00/M |
| `sonar-pro`                     | perplexity      |              200,000 |               8,192 |     $3.00/M |     $15.00/M |
| `sonar-reasoning-pro`           | perplexity      |              128,000 |               4,096 |     $2.00/M |      $8.00/M |
| `sonar-deep-research`           | perplexity      |              128,000 |              32,768 |     $2.00/M |      $8.00/M |
| `sonar`                         | perplexity      |              128,000 |               4,096 |     $1.00/M |      $1.00/M |
| `qwen3.5-plus`                  | zen             |              131,072 |               8,192 |           — |            — |
| `minimax-m2.7`                  | zen             |              200,000 |               8,192 |           — |            — |
| `minimax-m2.5-free`             | zen             |              200,000 |               8,192 |           — |            — |
| `kimi-k2.6`                     | zen             |              262,144 |              65,536 |           — |            — |
| `kimi-k2.5`                     | zen             |              131,072 |              32,768 |           — |            — |
| `big-pickle`                    | zen             |              200,000 |               8,192 |           — |            — |
| `ling-2.6-flash-free`           | zen             |              200,000 |               8,192 |           — |            — |
| `hy3-preview-free`              | zen             |              131,072 |               8,192 |           — |            — |
| `nemotron-3-super-free`         | zen             |                4,000 |               1,024 |           — |            — |
| `gpt-5-nano`                    | zen             |              200,000 |               8,192 |           — |            — |
| `claude-opus-4-1-20250805`      | anthropic       |              200,000 |              32,000 |    $15.00/M |     $75.00/M |
| `gemini-3.5-flash`              | gemini          |            1,048,576 |              65,536 |    $0.075/M |      $0.30/M |
| `gemini-2.5-pro`                | gemini          |            1,048,576 |              65,536 |     $1.25/M |     $10.00/M |
| `gemini-3.1-pro-preview`        | gemini          |            1,048,576 |              65,536 |     $2.00/M |     $15.00/M |
| `gpt-5.2`                       | openai          |              400,000 |             128,000 |           — |            — |
| `gpt-5.3-codex`                 | openai          |              400,000 |             128,000 |           — |            — |
| `gpt-5.3-codex-spark`           | openai          |              128,000 |             128,000 |           — |            — |
| `gpt-5.4`                       | openai          |            1,050,000 |             128,000 |           — |            — |
| `gpt-5.4-mini`                  | openai          |              400,000 |             128,000 |           — |            — |
| `gpt-5.5`                       | openai          |              272,000 |             128,000 |           — |            — |
| `codex-auto-review`             | openai          |              272,000 |             128,000 |           — |            — |
| `kimi-k2-thinking`              | zen             |              131,072 |              32,768 |           — |            — |
| `kimi-k2`                       | moonshot        |              131,072 |              32,768 |           — |            — |
| `claude-opus-4-7`               | anthropic       |            1,000,000 |             128,000 |     $5.00/M |     $25.00/M |
| `claude-opus-4-6`               | anthropic       |            1,000,000 |             128,000 |     $5.00/M |     $25.00/M |
| `claude-sonnet-4-6`             | anthropic       |              200,000 |              64,000 |     $3.00/M |     $15.00/M |

## Model Discovery

Nenya dynamically fetches model catalogs from upstream providers at startup and on SIGHUP reload. This enables automatic discovery of custom models (e.g., Ollama) and reduces the need for manual registry updates.

### Discovery Process

1. **Startup/Reload** — For each configured provider with an API key, fetch `/v1/models` in parallel (10s timeout per provider)
2. **Provider-specific parsing** — Each provider has a dedicated parser for its response format
3. **Three-tier merge** — Discovered models are merged with static registry (config overrides take precedence)
4. **Catalog update** — The merged catalog is used for all subsequent model resolution

### Three-Tier Model Resolution

When resolving a model (for routing, `/v1/models` catalog, or `max_tokens` injection):

| Priority | Source            | Description                                                                                   |
| -------- | ----------------- | --------------------------------------------------------------------------------------------- |
| 1        | Config overrides  | Agent model entries with explicit `provider`, `max_context`, `max_output`, or `format` fields |
| 2        | Discovered models | Models fetched from provider `/v1/models` endpoints at startup/reload                         |
| 3        | Static registry   | Built-in ModelRegistry fallback for known models                                              |

This allows:

- Custom local models (Ollama) to be discovered automatically
- Provider-specific overrides without code changes
- Graceful fallback when discovery fails (static registry still works)

### Security Hardening

The discovery package enforces strict security boundaries:

- **Response body limits** — 10 MB max per provider response (DoS protection)
- **JSON decode limits** — 10 MB max with `DisallowUnknownFields` (malformed JSON rejection)
- **Content-type validation** — Only `application/json` responses are parsed
- **Model ID sanitization** — Max 256 chars, printable characters only (XSS prevention)
- **Per-provider timeouts** — 10s context timeout per fetch (no hanging)
- **Panic recovery** — Goroutines have defer/recover to prevent crashes
- **Auth header injection** — Gemini uses `x-goog-api-key` header (not query params)
- **Shared HTTP client** — Reused with proper TLS timeouts (no resource leaks)

### Graceful Degradation

If discovery fails for any provider:

- The provider is skipped with a warning log
- Static registry models for that provider still work
- Other providers' discovered models are still used
- `/v1/models` endpoint shows only successfully discovered models

### Debug Logging

When `server.log_level` is set to `"debug"`, the discovery process logs detailed information:

- **Per-provider fetch results**: `"discovered models"` log shows model count per provider
- **Full catalog dump**: `"discovery catalog"` debug log shows all discovered models with:
  - Provider name
  - Model ID
  - Context window (`ctx=`)
  - Max output tokens (`out=`)
  - Capabilities (`caps=`): comma-separated list (e.g., `vision,tools,reasoning`)
  - Pricing (`pricing=`): `input_per_1m/output_per_1m` if available, or `false`

Example debug log output:

```
DEBUG discovery catalog providers=[anthropic:3 gemini:5 openrouter:42] models=[
  anthropic/claude-opus-4-5 ctx=200000 out=64000 caps=vision,tools,reasoning pricing=15.00/75.00
  gemini/gemini-2.5-flash ctx=128000 out=8192 caps=vision,tools,reasoning pricing=0.08/0.30
  openrouter/llama-3.3-70b ctx=131072 out=8192 caps=tools pricing=0.59/0.79
]
```

### `/v1/models` Endpoint

The `/v1/models` catalog endpoint returns actual discovered models instead of wildcards:

```json
{
  "object": "list",
  "data": [
    {
      "id": "gemini-2.5-flash",
      "object": "model",
      "owned_by": "google",
      "context_window": 128000,
      "max_tokens": 8192
    },
    {
      "id": "deepseek-chat",
      "object": "model",
      "owned_by": "deepseek",
      "context_window": 128000,
      "max_tokens": 4096
    }
  ]
}
```

## `local_engine`

Ollama session management for engine calls (bouncer, window). When configured, the gateway maintains LRU-managed model sessions to minimize load time for repeated engine invocations.

| Field             | Type     | Default                    | Description                                                                                                                                                                                                               |
| ----------------- | -------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `base_url`        | string   | `"http://127.0.0.1:11434"` | Ollama API endpoint (base URL without `/v1/...` paths)                                                                                                                                                                    |
| `timeout_seconds` | int      | `120`                      | Per-operation timeout in seconds for engine calls (load, generate)                                                                                                                                                        |
| `max_sessions`    | int      | `3`                        | Maximum number of loaded models to cache simultaneously. LRU eviction unloads least-recently-used models when this limit is exceeded. Set to `0` for unlimited sessions (not recommended for memory-constrained systems). |
| `auto_load`       | bool     | `false`                    | Automatically load models at startup. When `true`, models listed in `startup_models` are pre-loaded before serving requests.                                                                                              |
| `startup_models`  | []string | `[]`                       | List of models to load at startup when `auto_load` is `true`. Models are loaded in sequence; load failures are logged but do not prevent gateway startup. Example: `["qwen2.5-coder:7b", "deepseek-coder:6.7b"]`.         |

### Session Management

When `local_engine` is configured, engine calls use the Ollama session API (`/api/generate`) instead of the standard `/v1/chat/completions` endpoint. This allows:

- **Warm models**: Models remain loaded in memory across requests, reducing first-token latency
- **LRU eviction**: When `max_sessions` is exceeded, the least-recently-used model is unloaded
- **Startup warm-up**: `auto_load` + `startup_models` pre-loads frequently-used models

**Configuration Example**:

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

**Fallback Behavior**: If Ollama is unreachable or a model fails to load, the gateway logs a warning and proceeds with the original payload (fail-open). The `bouncer.fail_open` setting does not apply to local engine errors — those always fail-open to preserve gateway availability.

## Auto-Agents

When `discovery.auto_agents` is enabled, Nenya automatically generates agent definitions from discovered models. These agents group models by capability and context size, providing convenient routing targets without manual configuration.

### Usage

```json
{ "model": "auto_reasoning" }
```

### Categories

| Agent            | Filter                               | Strategy    | Description             |
| ---------------- | ------------------------------------ | ----------- | ----------------------- |
| `auto_fast`      | ≤32k context, ≤4k output             | round-robin | Low-latency models      |
| `auto_reasoning` | reasoning capability + ≥128k context | fallback    | Chain-of-thought models |
| `auto_vision`    | vision capability                    | round-robin | Image analysis models   |
| `auto_tools`     | tool_calls capability                | round-robin | Function calling models |
| `auto_large`     | ≥200k context                        | fallback    | Long context models     |
| `auto_balanced`  | 32k–128k context                     | round-robin | General purpose models  |
| `auto_coding`    | tool_calls + coding model prefix     | fallback    | Code-optimized models   |

### Per-Category Configuration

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

When `auto_agents_config` is present, only explicitly enabled categories are generated. When omitted, all categories are enabled (default).

### User Override

User-defined agents in the `agents` config section take precedence. If you define an agent named `auto_reasoning`, your definition replaces the auto-generated one.

### Capability Resolution

Auto-agent filters use model-level metadata only. Capabilities are inferred from model name patterns (e.g., `claude-` → vision+tool_calls, `gemini-2` → vision+tool_calls+reasoning). Models without matching capability rules are excluded from capability-based agents.

### Example Log Output

Auto-agent logs are emitted at debug level. Enable debug logging with `server.log_level: "debug"` or the `-verbose` flag:

```
DEBUG generated auto-agent agent=auto_reasoning description="Reasoning models with large context windows (≥128k context, supports reasoning)" strategy=fallback models=[claude-opus-4-5 deepseek-v4-pro gemini-2.5-flash]
DEBUG generated auto-agent agent=auto_coding description="Code-optimized models with tool calling capability" strategy=fallback models=[codestral-latest deepseek-v4-pro qwen2.5-72b-turbo]
DEBUG auto-agents summary total_agents=2 agents=[auto_coding auto_reasoning]
```

## Balanced Routing

When `auto_reorder_by_latency` is enabled and `routing_strategy` is `"balanced"`, targets are scored using a multi-dimensional formula:

```
score = (latency_normalized * latency_weight)
      - (cost_normalized * cost_weight)
      + model.score_bonus
      + capability_boost
```

- **latency_normalized**: `(maxLat - modelLatency) / (maxLat - minLat)` — higher = faster
- **cost_normalized**: `(modelCost - minCost) / (maxCost - minCost)` — lower = cheaper
- **score_bonus**: Per-model override from static registry or discovered metadata
- **capability_boost**: +0.1 per matching capability (tool_calls, reasoning, vision, content_arrays), -0.1 per mismatched capability

### Cost Tracking

When the OpenRouter provider is configured, pricing data is fetched from its `/v1/models` endpoint at startup. Static registry pricing (including time-of-day peak/cached rates) is merged into the catalog independently, so statically-priced models are billed and guarded without an external feed. Per-request costs are calculated from usage data (input/output/cached tokens) using `PricingEntry.CalculateCost()` — standard (off-peak) baseline by default, the peak pair inside a provider's `peak_windows`, and cache-hit tokens at the model's `cached_input_cost_per_1m` — and recorded in `CostTracker` (microUSD internal precision). Cache writes are a distinct dimension: Anthropic cache-creation tokens bill at the card's `cache_write_cost_per_1m` (fallback: the window input rate, NENYA-163), split per TTL — the 1h subset bills at `cache_write_1h_cost_per_1m`, derived from the card when unset (1.6× a declared 5m write rate, else 2× the input rate; v0.22.0). Only cache reads get the discounted `cached_input_cost_per_1m`. The `max_cost_per_request` guard estimates at the peak rate (worst case). See [COST_MODEL.md](COST_MODEL.md).

Cost data is exposed via the `/statsz` endpoint (`cost_model` section plus per-model totals) and in the `/v1/models` response; the per-window split is in `nenya_cost_micro_usd_total{model,window}`.

## `/v1/models` Response Fields

The model catalog endpoint includes capability and pricing metadata when available:

```json
{
  "id": "claude-sonnet-4-5",
  "object": "model",
  "owned_by": "anthropic",
  "context_window": 200000,
  "max_tokens": 8192,
  "supports_vision": true,
  "supports_tool_calls": true,
  "supports_reasoning": false,
  "input_cost_per_1m": 3.0,
  "output_cost_per_1m": 15.0
}
```

## Processing Pipeline Order

| Step | Action                             | Condition                                                                                                                                            |
| ---- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | **Response cache lookup**          | if enabled (bypass entire pipeline on hit)                                                                                                           |
| 2    | **MCP auto-search**                | if agent has `mcp.auto_search`                                                                                                                       |
| 3    | **MCP tool injection**             | if agent has MCP servers                                                                                                                             |
| 4    | **Prefix cache optimizations**     | pin system messages, sort tools                                                                                                                      |
| 5    | **Agent system prompt injection**  | if agent has prompt and no system message exists                                                                                                     |
| 6    | **Tier-0 regex redaction**         | secret patterns via `bouncer` (interceptor priority 10)                                                                                              |
| 6a   | **Untrusted-content spotlighting** | if `governance.spotlight.enabled` (priority 12)                                                                                                      |
| 6b   | **Prompt-injection detection**     | if `governance.injection.enabled` (priority 15; sanitize or strict reject, optional tier-2 escalation)                                               |
| 6c   | **Shannon entropy redaction**      | if `bouncer.entropy_enabled` (priority 20)                                                                                                           |
| 7    | **Text compaction**                | normalize, trim, collapse blanks                                                                                                                     |
| 8    | **Stale tool call pruning**        | if `prune_stale_tools` enabled                                                                                                                       |
| 9    | **Thought pruning**                | if `prune_thoughts` enabled                                                                                                                          |
| 10   | **Window compaction**              | if enabled and threshold exceeded                                                                                                                    |
| 11   | **Engine interception**            | 3-tier summarization: redact → entropy → TF-IDF relevance → engine summarization (with fallback chain); priority 50, governed by `bouncer.fail_open` |
| 12   | **Token budget trimming**          | if `hard_limit_tokens` exceeded (drop oldest messages, truncate next with middle-out)                                                                |
| 13   | **Format-aware body conversion**   | if model has `format: "anthropic"`                                                                                                                   |
| 14   | **JSON minification**              | final body compaction                                                                                                                                |
| 15   | **Response cache store**           | if enabled                                                                                                                                           |
| 16   | **MCP auto-save**                  | if agent has `mcp.auto_save` (async)                                                                                                                 |

### Best-Effort Pipeline

The content pipeline (steps 2–9) is best-effort **by default**: if a token-saving step fails (e.g., TF-IDF scoring), the gateway logs a warning and proceeds. Security preprocessing is fail-closed: the redaction/entropy/spotlight/injection interceptors declare `Strict()` — an operational fault in one of them aborts the request with 503 `error_kind=internal_error` rather than forwarding unprocessed content, and enforcement decisions (`RejectError`) always return 403 with their specific `error_kind`. The bouncer engine call follows `bouncer.fail_open`: `true` (default) forwards the original payload when the engine fails; `false` rejects the request with 403 `error_kind=bouncer_error` — oversized content must not reach upstream unsummarized.

## Configuration Notes

- **JSON with Comments**: Configuration files support `//` and `/* */` comments, parsed with standard JSONC grammar (a `/*` never closes its own comment — NENYA-339)
- **`nenya config set` splices, never regenerates**: setting a key preserves every comment, key order, and byte of formatting. Fail-closed safety (NENYA-332): a malformed document is refused (never re-corrupted), member positions must hold `"key": value`, and duplicate keys edit the LAST occurrence — matching the loader's effective-value semantics
- **External Prompts**: System prompts can be inline (`system_prompt`) or external files (`system_prompt_file`). Relative paths resolve against the working directory; absolute paths are validated against the config root (the loaded config file's directory, overridable with `CONFIG_DIR`) with symlink containment, and rejected when outside it
- **API Format Abstraction**: Supports `"ollama"` (native `/api/generate`) and `"openai"` (compatible `/v1/chat/completions`) formats
- **Provider Adapters**: Provider-specific wire format differences are handled by the adapter system. See [[Adapters]] for details.
- **Circuit Breaker**: Each agent+provider+model combination has an independent circuit breaker. See [[Architecture#Circuit Breaker]] for the state machine.

## Configuration Validation

Run `nenya -validate` to validate the configuration file or directory without starting the server:

- Checks required fields (server, providers, agents)
- Validates JSON syntax and field types (string for url, integer for ports, boolean for flags)
- Validates enum fields (truncation_strategy, routing_strategy, cost_mode, auth_style, etc.)
- Reports file-level errors (invalid JSON files, missing files)
- Does not ping providers or validate API keys (requires secrets)

### Example:

```bash
./nenya -validate
```

## `mcp_servers`

MCP server connections for tool integration. Each key defines a named MCP server endpoint.

```json
{
  "mcp_servers": {
    "mempalace": {
      "url": "http://localhost:6060",
      "timeout": 30,
      "keep_alive_interval": 30
    }
  }
}
```

| Field                 | Type     | Default  | Description                                                                                                                                                                                                                             |
| --------------------- | -------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `url`                 | string   | required | MCP server HTTP+SSE endpoint. Validated at boot/`-validate`/reload (NENYA-183): must be absolute `http`/`https` with a host and no embedded credentials; plaintext `http` is refused for non-local hosts (loopback, private, `localhost`, and unspecified bind addresses are allowed; link-local/metadata ranges are not "local"). Redirects are followed only within the configured origin and scheme. Validation refuses any URL userinfo outright; `nenya describe --json` additionally redacts userinfo it finds in a stale or invalid document (NENYA-295). |
| `headers`             | object   | —        | Static headers sent on every MCP request (the credential surface). Values are redacted from `nenya describe --json`; `config set` preserves a file's existing permissions (new files default `0644`), so `chmod 600` the config file if it carries a token. |
| `required_headers`    | array    | —        | Header names that must carry a non-blank value for this server to be usable (NENYA-183). A server missing one is never connected, and a request whose agent selects it fails closed with `503 error_kind=mcp_unavailable` instead of silently running without its tools. A credential the server refuses at runtime (401/403) marks it unusable for a 60-second cooldown; `/statsz` lists the unusable servers and the reason. |
| `timeout`             | int      | `30`     | Request timeout in seconds                                                                                                                                                                                                              |
| `keep_alive_interval` | int      | `30`     | SSE keep-alive interval in seconds                                                                                                                                                                                                      |
| `allowed_hosts`       | []string | `[]`     | Tool-argument URL-policy exceptions for this server (`mcp_guard`): exact hostnames or `"*.suffix"` wildcards. Needed when a trusted tool legitimately targets private infrastructure (e.g. an internal API at `10.x.x.x`). It does not relax the server's own origin policy. See [[Injection Defense]]. |

| `transport`           | string   | `"sse"`  | MCP transport (NENYA-369): `"sse"` (legacy HTTP+SSE), `"streamable"` (MCP Streamable HTTP — what modern remote servers like zread serve), or `"auto"` (probe Streamable, fall back to legacy SSE once, remembered across session rebuilds). Origin-bound redirects, transport-security defaults, and bounded response reads apply to both; credential-shaped URL query values fail-closed (`netutil.RedactURLQueryCredentials` — zread's legacy SSE fallback `?Authorization=<key>`). |
| `headers` + `{secret:…}` | —     | —        | Header values may embed `{secret:<path>}` references into the secrets document (closed set: `provider_keys.<name>`, `api_keys.<name>.token`, `client_token`), composed with literal text (NENYA-372). Resolved at transport construction (boot, SIGHUP, reconnect); fail-closed — an unresolvable/empty ref takes the server out of service regardless of `required_headers` (never an unauthenticated call); malformed refs fail the load. The resolved value never reaches logs, `/statsz`, 503 bodies, or describe output. |
| `oauth`               | object   | —        | Upstream OAuth client for this server (v0.22.0): authorization-code flow — RFC 8414 discovery, RFC 7636 PKCE, RFC 7591 dynamic registration (empty `client_id`), tokens held in an AES-256-GCM sealed store (`token_store_path`, atomic writes at 0600, whole-file authenticated — tampered or wrong-key files fail closed on read AND write). Sub-fields: `enabled`; `client_id`; `client_secret` (secret reference `env:`/`file:`); `scopes` (empty = the server metadata's `scopes_supported`); `redirect_uri` (REQUIRED when enabled — absolute http(s), loopback http per RFC 8252; the gateway binds the listener); `seal_key` (secret REFERENCE resolving to ≥ 32 bytes — NEVER inline: the key would sit in the config beside the tokens it seals). Lifecycle: the grant runs out of the boot-critical path, refreshes run single-flight with store interning, a dead sibling's grant slot is re-claimed, re-probes are bounded, and requests surface `needs_auth` after a fenced refresh. Load-time validation runs on every load (disabled blocks are shape-checked too). RFC 9728 protected-resource discovery (401 + `WWW-Authenticate`) is NOT implemented — the authorization server must be colocated with the MCP server. |
| `instructions`        | string   | —        | Server-specific instructions composed into the tool prompt (NENYA-371). Precedence: `agents.<x>.mcp.instructions` > `mcp_servers.<name>.instructions` > server-provided (initialize result) > neutral base. Server-provided instructions are remote-controlled system-prompt input: enveloped as untrusted content when `governance.spotlight.enabled`, DROPPED when it is off, verbatim only under `trust_instructions: true`. Byte-stable across unchanged-config requests (prefix cache). |
| `trust_instructions`  | bool     | `false`  | Trust this server's own initialize-result instructions verbatim (see `instructions`). |

`agents.<name>.mcp` additions (NENYA-370/371): `stream_through` (default off) — upstream frames reach the client as they arrive instead of being withheld until the loop ends (hold-until-resolution keeps a client tool call complete or withheld whole; the egress guards carry the merged restore map and stand down while the cloak is armed); `instructions` — the agent-level precedence head for tool-prompt instructions.
## Migration Guide

### Migrating from `security_filter` (pre-v1.0)

| Old Key                  | New Key                |
| ------------------------ | ---------------------- |
| `security_filter`        | `bouncer`              |
| `patterns`               | `redact_patterns`      |
| `output_enabled`         | `redact_output`        |
| `output_window_chars`    | `redact_output_window` |
| `skip_on_engine_failure` | `fail_open`            |

The engine no longer defaults to `ollama`/`qwen2.5-coder`.

Validate your configuration without starting the gateway:

```bash
./nenya -validate
```

This checks:

1. Ollama engine health (if `bouncer` is enabled and engine is `ollama`)
2. Provider API endpoint reachability
3. API key validity
4. Model registry integrity (validates every `ModelRegistry` entry has a non-empty provider and non-negative limits)

> **Note**: On hot reload (`systemctl reload nenya`), only config structure is validated — provider reachability checks are skipped to prevent transient issues from blocking reloads.

## Secrets

API keys and client tokens are loaded from a JSON file via systemd credentials (`CREDENTIALS_DIRECTORY`). See [[Secrets]] for the full format.

### Secret references (env:/file:)

A `secrets.json` `provider_keys` value may be a live reference instead of a literal credential:

```json
{"provider_keys": {"openai": "env:OPENAI_API_KEY", "anthropic": "file:/run/secrets/anthropic.key"}}
```

References are resolved at boot and re-resolved on every SIGHUP reload, so rotating the underlying secret requires no restart. `env:NAME` reads the environment (missing/empty refuses); `file:PATH` reads a trimmed file (absolute, or relative under the config root in directory mode — a relative path escaping the root is rejected, and the check covers symlinks: a link inside the root pointing outside is rejected on the resolved real path, while a config root that is itself a symlink still works; an empty or unreadable file refuses). Every read is bounded by `governance.secret_resolution_timeout_seconds`; a hanging source is refused, never wedging boot, reload, or shutdown. A resolution failure fails the whole load (and thus the reload), and the resolved value gets the same strength validation as a literal.

`nenya config set` notes when a write targets a provider credential leaf — `providers.<name>.api_key`: an `env:`/`file:` value prints a note that it is written verbatim (reference resolution runs only over secrets.json `provider_keys`, never the config file — a literal api_key here is a valid serving credential via the provider's default account); a JSON `null` prints a note that it removes this config-file credential (the `provider_keys` credential is unaffected, and if this leaf was the serving credential, serving falls back to it).
