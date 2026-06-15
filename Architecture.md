# Architecture

## Package Dependency DAG

```
config → infra → discovery → stream → pipeline → resilience → providers → adapter → routing → gateway → proxy → mcp
              └─── billing ────┘
```

Each layer may only import from layers to its left, preventing circular dependencies. Billing integrates with infra (metrics), routing (account selection, exhaustion filtering), and gateway (spend recording).

## Package Overview

| Package | Responsibility |
|---------|---------------|
| `cmd/nenya/` | Entry point, server bootstrap with graceful shutdown |
| `internal/util/` | Shared utilities: overflow-safe integer arithmetic, ID generation, string formatting, error helpers, retry primitive (`DoWithRetry`) |
| `internal/tiktoken/` | cl100k_base BPE token counter for prompt token estimation (zero external dependencies) |
| `config/` | Configuration types, JSON loading, model/provider registries, defaults, validation, engine reference resolution |
| `internal/infra/` | Structured logging, thought signature cache, Prometheus metrics, rate limiter, usage tracker, latency tracker (sorted-buffer median), response cache |
| `internal/billing/` | Per-account spend tracking, quota polling, exhaustion detection, budget enforcement, and billing-aware routing |
| `internal/discovery/` | Dynamic model catalog discovery, three-tier merge, per-provider response parsers |
| `internal/stream/` | SSE transforming reader, sliding window stream filter |
| `internal/pipeline/` | Client classification, code fence detection, secret redaction, Shannon entropy, TF-IDF truncation, middle-out truncation, text compaction, tool/thought pruning, engine calls with fallback chains |
| `internal/resilience/` | Circuit breaker (Closed/Open/HalfOpen), exponential backoff, model-level locks |
| `internal/providers/` | Provider capability specs, per-provider sanitization, response transformers |
| `internal/adapter/` | Provider adapter pattern: request mutation, auth injection, response mutation, error classification |
| `internal/routing/` | Dynamic provider resolution, agent fallback chains, latency-aware reordering with jitter, upstream request transformation |
| `internal/local/` | Local Ollama model lifecycle management: GPU load/unload, session tracking with LRU eviction, startup preloading |
| `internal/mcp/` | MCP client: HTTP+SSE transport, tool discovery and execution |
| `internal/gateway/` | NenyaGateway struct, HTTP client, token counting, MCP initialization |
| `internal/auth/` | Authentication, RBAC enforcement with agent scoping and endpoint allowlists |
| `internal/security/` | Secure memory: mlock-protected token storage, read-only sealing, core dump prevention |
| `internal/version/` | Build metadata injection: version, commit, build time |
| `internal/proxy/` | HTTP handlers, content pipeline, upstream forwarding with retry, SSE streaming, MCP multi-turn loop. `chat.go` decomposed in v0.6.0 into focused modules: `constants.go`, `embeddings.go`, `usage.go`, `responses.go`, `mcp_loop.go`, `response_writer.go`. |

## Request Lifecycle

```
Client Request
  │
  ├─ POST /v1/chat/completions
  │   ├─ Auth check (Bearer token)
  │   ├─ Parse JSON body, extract model
  │   ├─ Classify client (IDE detection via User-Agent)
  │   ├─ Resolve agent or provider
  │   ├─ Response cache lookup (if enabled)
  │   │   └─ HIT → replay cached response in correct format (SSE for streaming, JSON for non-streaming), done
  │   ├─ MCP auto-search (if agent has mcp.auto_search)
  │   ├─ MCP tool injection (if agent has MCP servers)
  │   ├─ Content pipeline (best-effort — failures logged, never block request):
  │   │   ├─ Prefix cache optimizations
  │   │   ├─ Secret redaction + Shannon entropy
  │   │   ├─ Text compaction (skipped for IDE clients)
  │   │   ├─ Tool call pruning (if enabled, skipped for IDE clients)
  │   │   ├─ Thought pruning (strip <think.../think> reasoning blocks)
  │   │   ├─ Window compaction (if enabled)
  │   │   ├─ 3-tier engine interception
  │   │   └─ JSON minification
  │   ├─ MCP routing decision:
  │   │   ├─ Agent has MCP tools → MCP multi-turn loop
  │   │   └─ No MCP tools → standard forwarding
  │   ├─ Agent fallback loop:
  │   │   ├─ Circuit breaker check (skip if Open/ForceOpen)
  │   │   ├─ Circuit breaker re-check before send
  │   │   ├─ Rate limiter check
  │   │   ├─ adapter.MutateRequest() + adapter.InjectAuth()
  │   │   ├─ Error classification (6 semantic error classes)
  │   │   └─ On success → circuit breaker.RecordSuccess()
  │   └─ SSE stream pipeline (see below)
  │
  ├─ GET /v1/models
  ├─ POST /v1/embeddings
  ├─ POST /v1/responses
  ├─ /proxy/{provider}/* (passthrough)
  ├─ GET /healthz
  ├─ GET /statsz
  ├─ GET /metrics
  └─ GET /debug/pprof (auth required, config-gated)
```

## Interceptor Chain

Content preprocessing is handled by a pluggable `InterceptorChain` (`internal/pipeline/interceptor.go`) with priority-ordered steps:

- **RedactInterceptor** (priority 10) - Pattern-based secret redaction using compiled regex patterns
- **EntropyInterceptor** (priority 20) - High-entropy string redaction for API keys, tokens
- **TFIDFInterceptor** (priority 30) - TF-IDF relevance scoring to prune low-relevance content blocks
- **BouncerInterceptor** (priority 50) - Engine summarization when payloads exceed limits

The chain is built in `main.go` and executes all interceptors in priority order before routing. Each interceptor has configurable strict/fallback mode and records metrics.

## Token Budget Trimming

After interceptor chain execution, if the payload still exceeds `context.hard_limit_tokens`, `TrimPayload` (`internal/pipeline/trim.go`) drops oldest non-system messages and applies token-aware middle-out truncation. Controlled by `context.hard_limit_tokens` config field.

## Context-Limit Retry

When an upstream returns a context-length error (detected by `util.IsContextLengthError()`), the gateway can automatically retry with a summarized payload when `governance.auto_retry_on_context_limit` is enabled. Implemented in `internal/proxy/retry.go` via `handleContextLimitError()` and `attemptContextLimitSummarization()`.

## Local Engine Lifecycle

`internal/local/` manages preloading/unloading of local Ollama models:

- **SessionManager** (`session.go`) - Manages model load/unload via Ollama's `/api/generate` with `keep_alive=-1` (load) and `keep_alive=0` (unload). Thread-safe with strict lock ordering. `UnloadModel` re-checks model existence after HTTP call to prevent TOCTOU deletion.
- **EngineManager** (`manager.go`) - Higher-level manager with LRU eviction, startup preloading, dead-lock-free lock ordering

Configured via `local_engine` section in config.

## Structured Error Handling

All error responses include an `error_kind` field (`internal/infra/errors.go`) for programmatic diagnostics. Categories: `context_exceeded`, `rate_limited`, `auth_failed`, `model_not_found`, `provider_timeout`, `provider_error`, `network_error`, `payload_too_large`, `invalid_request`, `bouncer_error`, `internal_error`. Each `ErrorKind` has `Retryable()` and `ShouldFailover()` methods.

## SSE Streaming Pipeline

Composable `io.Reader` and `io.Writer` wrappers:

| Component | Direction | Purpose |
|-----------|-----------|---------|
| `stallReader` | Read from upstream | Aborts after 120s of no data |
| `SSETransformingReader` | Read from upstream | Parses SSE frames, calls `adapter.MutateResponse()` per chunk, extracts usage, fires `OnContent` callback |
| `StreamFilter` | Read | Kills stream if blocked patterns detected |
| `immediateFlushWriter` | Write to client | Calls `Flush()` after every `Write()` |
| `sseTeeWriter` | Write to client + buffer | Captures response bytes for cache |
| `emptyStreamSSE` | Write to client | Emits SSE error on zero-byte upstream response |

Buffer pooling via `sync.Pool` (32KB buffers) reduces GC pressure.

## Circuit Breaker

Each agent+provider+model combination has an independent circuit breaker.

### States

| State | Behavior |
|-------|----------|
| **Closed** | Normal operation. Tracks consecutive failures with semantic error classification. Trips to Open after `failure_threshold` failures (or immediately for auth errors). |
| **Open** | All requests skipped. After `cooldown_seconds`, transitions to HalfOpen. |
| **HalfOpen** | Allows up to `half_open_max_requests` probe requests (default 3). All succeed → Closed. Any fail → Open. |
| **ForceOpen** | Immediately opened (used for HTTP 429). Extends cooldown for quota exhaustion. |

Checked twice per target: during `BuildTargetList` and again before sending.

### Semantic Error Classification

Failures are classified into 6 error classes:

| Error Class | HTTP Status | Backoff | Lock Behavior |
|-------------|-------------|---------|---------------|
| `auth` | 401, 403 | 5 min cooldown | Immediate trip to Open |
| `rate_limit` | 429 | Exponential (500ms base, ±10% jitter) | Model-level lock with cooldown |
| `quota` | 400 (quota messages) | Exponential (60s base) | Long cooldown, tracked separately |
| `capacity` | 503 (capacity/overload) | Exponential (30s base) | Model-level lock |
| `server` | 500, 502, 504 | 5s cooldown | Transient, short backoff |
| `unknown` | Other 4xx/5xx | No backoff | No lock |

### Exponential Backoff

The `BackoffTracker` manages per-model backoff levels with capped exponential growth:

- **Backoff Levels**: 0–15 (capped)
- **Base Delays**: rate_limit=500ms, quota=60s, capacity=30s
- **Jitter**: ±10% per level to prevent thundering herd
- **Reset**: `RecordSuccess` clears backoff state
- **Callback**: `SetBackoffIncrementCallback` for metrics emission (`nenya_backoff_increments_total`)

### Model-Level Locks

Individual model+provider combinations can be locked without tripping the circuit breaker:

| Method | Purpose |
|--------|---------|
| `IsModelLocked(model)` | Check if model is in cooldown |
| `GetModelLockUntil(model)` | Get remaining cooldown duration |
| `UnlockModel(model)` | Manually clear a model lock |
| `GetBackoffLevel(model)` | Query current backoff level |

Locked models are skipped during `BuildTargetList`. Locks auto-clear on `RecordSuccess`.

### Observability

- `/statsz` exposes `circuit_breakers`, `model_locks`, and `backoff_level`
- Prometheus gauges: `nenya_cb_state`, `nenya_cb_state_transitions_total`, `nenya_backoff_increments_total`

## Billing-Aware Routing

Billing tracking is fully integrated with routing decisions across four stages: target building, exhaustion filtering, scoring, and dispatch.

### Account Attribution

When a provider has multiple accounts configured (via `providers.<name>.accounts`), the gateway selects an account once at target-build time using `AccountSelector.SelectCredentialForModel()`. The selected `AccountID` is threaded through to:

- **Spend recording**: `BillingTracker.RecordSpend(ctx, SpendEntry{ProviderName, AccountName, ...})`
- **Quota polling**: One goroutine per `(provider, account)` pair in `QuotaFetcher`
- **Exhaustion detection**: `BillingTracker.IsExhausted(provider, account)` filters targets before scoring
- **Observability**: `/statsz` and `nenya_billing_*` metrics include `account` label

### Four-Stage Routing Pipeline

| Stage | Location | Behavior |
|-------|----------|----------|
| **1. Target Building** | `BuildTargetList()` | - Strip paid models from `free_only` providers via `isPaidModelOnFreeOnlyProvider()`<br>- Select credential/account via `AccountSelector` (stored on `UpstreamTarget.Credential` / `AccountName`) |
| **2. Exhaustion Filtering** | `filterExhaustedTargets()` | Remove targets where `BillingTracker.IsExhausted()` returns `true`. Runs **before** scoring to prevent routing to exhausted accounts. |
| **3. Scoring** | `SortTargetsByBalanced()` | - Free-only providers: forced economy mode (×1.5 cost weight)<br>- Mixed providers: free models get +0.4 scoring bonus via `isModelFreeInProvider()`<br>- Subscription/credit: use configured cost weight |
| **4. Budget Enforcement** | `prepareAndSend()` | Check `agent.BudgetLimitUSD` before dispatch. If spend ≥ limit, skip target and emit `nenya_budget_limit_rejected` metric. |

### Free Model Detection

Three-tier priority for determining if a model is free (for scoring vs filtering):

| Use Case | Priority Order | Rationale |
|----------|----------------|-----------|
| **Scoring** (`isModelFreeInProvider`) | Config list → name suffix → pricing | Optimistic — false positives on +0.4 bonus are harmless |
| **Filtering** (`isPaidModelOnFreeOnlyProvider`) | Config list → pricing → name suffix | Conservative — false positives waste money |

### Quota Polling

`QuotaFetcher` runs one goroutine per `(provider, account)` pair, polling at `quota_interval`:

- **Sources**: `none` (manual reset), `api` (fetch from URL), `headers` (extract from response)
- **Extraction modes**: `simple_json` (JSON pointer), `max_from_array` (array max), `headers` (header names)
- **Backoff**: Exponential with jitter, capped at `quota_backoff_max_seconds` (default 5min)
- **Timeout**: `quota_timeout_seconds` per provider (default 10s)

On balance ≤ 0, `BillingTracker.MarkExhausted()` is called, filtering the account from all future routing.

### Per-Agent Budgets

Agents can enforce spend limits via `budget_limit_usd` in agent config. This is independent of provider-level exhaustion — even non-exhausted accounts are rejected if the agent's total spend ≥ limit.

### Metrics

| Metric | Labels | Description |
|--------|--------|-------------|
| `nenya_billing_spend_usd` | `provider`, `account` | Total spend in cents |
| `nenya_billing_exhausted` | `provider`, `account` | Number of times account was marked exhausted |
| `nenya_budget_limit_rejected` | `model` | Number of targets rejected due to agent budget limit |

### /statsz Billing Data

```json
{
  "billing": {
    "accounts": [
      {
        "provider": "openrouter",
        "account": "account-1",
        "total_spend": 12.34,
        "is_exhausted": false
      }
    ],
    "total_spend_usd": 18.01,
    "exhausted_count": 1,
    "total_requests": 1234
  }
}
```

## Graceful Shutdown

1. **Signal Handling**: `SIGTERM`/`SIGINT` triggers `Shutdown(ctx)`
2. **In-Flight Requests**: 5s grace period for HTTP server
3. **Upstream Connections**: In-flight SSE streams complete normally
4. **MCP Clients**: `Close()` on all MCP connections with 10s timeout
5. **Response Cache**: Background evictor goroutine stops via `sync.WaitGroup` with timeout
6. **Hot Reload**: Uses atomic pointer swap for zero-downtime config changes

## Debug Profiling

When `debug.pprof_enabled` is `true` (default: `false`):

| Endpoint | Description |
|----------|-------------|
| `GET /debug/pprof/goroutine` | Goroutine stack traces |
| `GET /debug/pprof/heap` | Heap allocation profile |
| `GET /debug/pprof/profile?seconds=30` | CPU profile (30s capture) |

**Security**: All pprof endpoints require auth. **Not recommended for production.**

## Graceful Degradation

- **Best-effort pipeline**: Any pipeline failure logs a warning and forwards the original payload
- **Skip on engine failure**: When Ollama is down, requests proceed without summarization
- **Exhaustive fallback**: Non-retryable errors from one provider still try the next
- **Client disconnect cleanup**: Aborts upstream connection, 5s goroutine timeout
- **Empty-stream detection**: Zero-byte responses treated as errors (configurable)
- **MCP degradation**: Unreachable MCP servers are skipped; tool calls timeout at 30s

## IDE Compatibility

Nenya detects IDE clients via `User-Agent` and adapts the pipeline:
- **Text compaction**: Skipped entirely for IDEs (preserves whitespace/line refs)
- **Tool call pruning**: Skipped for IDEs
- **Truncation**: Code-boundary-aware (snaps to blank-line boundaries)
- **Engine summarization**: Code-preserving prompt (never restructures code)

## See Also

- [[Configuration]] — Config reference
- [[Routing]] — Circuit breaker, fallback chains
- [[Providers]] — Provider capabilities
- [[Model Discovery]] — Dynamic catalog fetching
- [[Demo]] — Test the pipeline
