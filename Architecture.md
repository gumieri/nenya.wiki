# Architecture

## Package Dependency DAG

```
util, tiktoken -> config -> infra -> discovery -> stream -> pipeline -> resilience -> providers -> adapter -> routing -> local -> gateway -> proxy -> mcp
```

Each layer may only import from layers to its left. This prevents circular dependencies and keeps the codebase testable in isolation. Leaf dependencies (`util`, `tiktoken`) contain shared utilities. The `local` package manages Ollama model lifecycles.

## Package Overview

| Package                | Responsibility                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cmd/nenya/`           | Entry point, server bootstrap with graceful shutdown                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `internal/util/`       | Shared utilities: overflow-safe integer arithmetic, ID generation, string formatting, error helpers, retry primitive (`DoWithRetry`)                                                                                                                                                                                                                                                                                                                                                                                                            |
| `internal/tiktoken/`   | cl100k_base BPE token counter for prompt token estimation (zero external dependencies)                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `config/`              | Configuration types, JSON loading, model/provider registries, defaults, validation, engine reference resolution                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `internal/infra/`      | Structured logging, thought signature cache, Prometheus metrics, rate limiter, usage tracker, latency tracker (sorted-buffer median with incremental insertion), response cache, structured errors (`ErrorKind`, `ErrorResponse`)                                                                                                                                                                                                                                                                                                               |
| `internal/discovery/`  | Dynamic model catalog discovery from upstream providers, three-tier merge (config > discovered > static), per-provider response parsers                                                                                                                                                                                                                                                                                                                                                                                                         |
| `internal/stream/`     | SSE transforming reader, sliding window stream filter, ExfilGuard output URL policy, egress canary watcher                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `internal/pipeline/`   | Client classification, code fence detection, interceptor chain (Redact/Spotlight/Injection/Entropy/TF-IDF/Bouncer — security stages fail closed), tier-0 regex secret redaction, prompt-injection detection with optional LLM escalation, untrusted-content spotlighting, Shannon entropy redaction, TF-IDF relevance-scored truncation, middle-out truncation (code-boundary-aware for IDEs), text compaction, stale tool call pruning, thought pruning, context window compaction, engine calls with fallback chains, canary token generation |
| `internal/resilience/` | Circuit breaker with Closed/Open/HalfOpen states, exponential backoff                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `internal/providers/`  | Provider capability specs (stream_options, auto_tool_choice, content_arrays), per-provider sanitization, response transformers                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `internal/adapter/`    | Provider Adapter pattern: request mutation, auth injection, response mutation, error classification, bidirectional OpenAI↔Anthropic format conversion                                                                                                                                                                                                                                                                                                                                                                                          |
| `internal/routing/`    | Dynamic provider resolution, agent fallback chains, latency-aware reordering with jitter (thundering herd prevention), upstream request transformation, API key injection, format detection                                                                                                                                                                                                                                                                                                                                                     |
| `internal/local/`      | Local Ollama model lifecycle management: GPU load/unload, session tracking with LRU eviction, startup preloading                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `internal/mcp/`        | MCP client (HTTP+SSE transport, retry, host pinning) plus the tool-call argument guard: minimal JSON-schema validation, argument size cap, URL destination policy with per-server allowlists                                                                                                                                                                                                                                                                                                                                                    |
| `internal/gateway/`    | NenyaGateway struct, HTTP client configuration, token counting, MCP client initialization, MCP tool index                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `internal/billing/`    | Billing-aware routing: quota tracking, spend limits, account selection                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `internal/auth/`       | Authentication (token validation, RBAC enforcement with agent scoping and endpoint allowlists)                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `internal/security/`   | Secure memory: mlock-protected token storage, read-only sealing, core dump prevention                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `internal/version/`    | Build metadata injection: version, commit, build time                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `internal/proxy/`      | HTTP handlers, content pipeline orchestration, upstream forwarding with retry, transparent SSE streaming, MCP multi-turn tool call loop, buffered SSE response, empty-stream detection with SSE error payload, structured error normalization                                                                                                                                                                                                                                                                                                   |

## Request Lifecycle

```
Client Request
  │
  ├─ POST /v1/chat/completions
  │   ├─ Auth check (Bearer token)
  │   ├─ RBAC enforcement (agent scoping, endpoint allowlists, role-based permissions)
  │   ├─ Parse JSON body, extract model, detect source format (OpenAI/Anthropic)
  │   ├─ Classify client (IDE detection via User-Agent)
  │   ├─ Resolve agent or provider
  │   ├─ Response cache lookup (if enabled)
  │   │   └─ HIT → replay cached SSE, done
  │   ├─ MCP auto-search (if agent has mcp.auto_search, queries MCP server)
  │   │   └─ Inject relevant context as system message before last user message
  │   ├─ MCP tool injection (if agent has MCP servers configured)
  │   │   ├─ Inject MCP tools as OpenAI function tools into request
  │   │   └─ Inject system prompt instructing LLM to use MCP tools for memory retrieval
  │   ├─ Content pipeline (security interceptors fail closed — see Interceptor Chain):
  │   │   ├─ Prefix cache optimizations
  │   │   ├─ Interceptor chain execution (priority order):
  │   │   │   ├─ RedactInterceptor (Priority 10): Tier-0 regex secret redaction
  │   │   │   ├─ SpotlightInterceptor (Priority 12): untrusted-content enveloping
  │   │   │   ├─ InjectionInterceptor (Priority 15): prompt-injection detection
  │   │   │   ├─ EntropyInterceptor (Priority 20): Shannon entropy redaction
  │   │   │   ├─ TFIDFInterceptor (Priority 30): TF-IDF relevance-scored truncation
  │   │   │   └─ BouncerInterceptor (Priority 50): 3-tier engine interception (soft/hard limits)
  │   │   ├─ Text compaction (skipped for IDE clients)
  │   │   ├─ Stale tool call pruning (if enabled, skipped for IDE clients)
  │   │   ├─ Thought pruning (if enabled — strip <think.../think> reasoning blocks. reasoning_content field is preserved in shared pipeline and stripped per-target for non-reasoning providers)
  │   │   ├─ Window compaction (if enabled)
  │   │   ├─ Token budget trimming (if enabled, trims oldest messages to fit context window)
  │   │   └─ JSON minification
  │   ├─ MCP routing decision:
  │   │   ├─ Agent has MCP tools → MCP multi-turn loop (see below)
  │   │   └─ No MCP tools → standard forwarding (see below)
  │   └─ Standard forwarding (no MCP):
  │       ├─ Agent fallback loop:
  │       │   ├─ Circuit breaker check (skip if Open/ForceOpen)
  │       │   ├─ Circuit breaker re-check before send (skip if tripped during queue wait)
  │       │   ├─ Rate limiter check
  │       │   ├─ adapter.MutateRequest() (payload transform)
  │       │   ├─ adapter.InjectAuth() (header signing)
  │       │   ├─ HTTP POST to upstream
  │       │   ├─ Error classification (adapter.NormalizeError)
  │       │   │   ├─ ErrorRetryable → exponential backoff, retry
  │       │   │   ├─ ErrorRateLimited → cooldown, retry with delay
  │       │   │   ├─ ErrorQuotaExhausted → long cooldown
  │       │   │   ├─ ErrorContextExceeded → context-limit retry with summarization
  │       │   │   └─ ErrorPermanent → try next target (or return error if no more targets)
  │       │   └─ On success → circuit breaker.RecordSuccess()
  │   └─ MCP multi-turn forwarding:
  │       ├─ Buffer upstream SSE response completely
  │       ├─ Extract tool_calls from response
  │       ├─ Partition into MCP tools vs client tools:
  │       │   ├─ Has MCP tools → execute via MCP client (parallel), append results, re-send
  │       │   ├─ Has client tools only → replay to client
  │       │   └─ Mixed → resolve MCP, re-send (LLM may re-request client tools)
   │       └─ Loop until: content response or max iterations reached
   │           ├─ Content response → replay to client
   │           └─ Max iterations → replay last response
   ├─ SSE stream pipeline:
   │       ├─ stallReader (300s idle timeout, 600s during thinking)
   │       ├─ SSETransformingReader (adapter.MutateResponse per chunk, thinking detection)
   │       ├─ Bidirectional format conversion (OpenAI ↔ Anthropic for Anthropic clients)
   │       ├─ OnContent callback (capture assistant response for memory storage)
   │       ├─ OnThinking callback (extends stall timer during reasoning phases)
   │       ├─ StreamFilter (blocked execution patterns)
   │       ├─ immediateFlushWriter (Flush after every Write)
   │       ├─ sseTeeWriter (capture for response cache)
   │       └─ Empty-stream detection (if enabled, emit SSE error payload on zero-byte response)
   │           └─ Async MCP auto-save (if agent has mcp.auto_save)
   │           └─ POST to MCP server with assistant content (best-effort, tool name configurable)
   ├─ GET /v1/models
  ├─ POST /v1/embeddings
  ├─ POST /v1/responses (transparent passthrough, no content pipeline)
  ├─ /proxy/{provider}/* (arbitrary endpoint passthrough, auth injection, SSE auto-detect)
  ├─ GET /healthz
  └─ GET /statsz
```

## Interceptor Chain

The interceptor chain (`internal/pipeline/interceptor.go`) implements the **Chain of Responsibility** pattern. Execution is deterministic by priority (lower numbers run first). Failure semantics are per-interceptor: token-saving interceptors fail open (log + continue), security interceptors fail closed (abort the request with a structured error), and enforcement decisions (`RejectError`) always abort regardless of strictness. The chain-level `SetStrictMode` remains as a build-time global fail-closed override.

See [[Injection Defense]] for the threat model behind the security interceptors.

### Interface

```go
type Interceptor interface {
    Name() string
    CanHandle(ctx context.Context, req *InterceptRequest) bool
    Process(ctx context.Context, req *InterceptRequest) (*InterceptResult, error)
    Priority() int
}

// Optional extension: implement to declare fail-closed semantics.
type StrictInterceptor interface {
    Interceptor
    Strict() bool // true: operational Process errors abort the request
}
```

### Registered Interceptors

| Priority | Interceptor            | File                                         | Purpose                                                                                                                                                                                                     | Error semantics                                                                                                        |
| -------- | ---------------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 10       | `RedactInterceptor`    | `internal/pipeline/redact_interceptor.go`    | Tier-0 regex pattern matching for secrets, tokens, and credentials across the entire payload                                                                                                                | **Strict** (fail-closed) — secret redaction must not fail silently                                                     |
| 12       | `SpotlightInterceptor` | `internal/pipeline/spotlight_interceptor.go` | Untrusted-content enveloping (spotlighting) of tool-role history                                                                                                                                            | **Strict** (fail-closed)                                                                                               |
| 15       | `InjectionInterceptor` | `internal/pipeline/injection_interceptor.go` | Deterministic prompt-injection detection: warn+sanitize by default, per-agent strict rejection (`RejectError`, 403 `injection_detected`); tier-2 escalation failures fall back to the deterministic verdict | **Strict** (fail-closed on unexpected faults)                                                                          |
| 20       | `EntropyInterceptor`   | `internal/pipeline/entropy_interceptor.go`   | Shannon entropy redaction — identifies and redacts high-entropy strings (potential secrets)                                                                                                                 | **Strict** (fail-closed)                                                                                               |
| 30       | `TFIDFInterceptor`     | `internal/pipeline/tfidf_interceptor.go`     | TF-IDF relevance scoring — prunes content blocks by relevance to user query when `governance.tfidf_query_source` is set                                                                                     | Fail-open (token-saving)                                                                                               |
| 50       | `BouncerInterceptor`   | `internal/proxy/bouncer_interceptor.go`      | Engine interception: summarization + redaction above the soft limit, trim above the hard limit                                                                                                              | Governed by `bouncer.fail_open` (default `true` = skip on engine failure; `false` = `RejectError` 403 `bouncer_error`) |

### Execution

`InterceptorChain.Execute()` walks interceptors in priority order. Each successful interceptor mutates the request's `Payload` map in-place. On error: `*RejectError` (policy decision) aborts immediately with 403; an operational error from an interceptor whose `Strict()` is true (or under chain-level `StrictMode`) aborts with `*StrictError`, rendered by the proxy as 503 with `error_kind=internal_error`; other operational errors log a warning and fall through (fail-open). Context cancellation is checked at each interceptor boundary.

### Abort Error Types

- `RejectError` (`{Err, Kind, Message}`) — an enforcement _decision_ (e.g. strict injection rejection, bouncer fail-closed). Rendered as 403 with the producer's `error_kind`. Never carries the interceptor error metric (decisions are not faults).
- `StrictError` (`{Err, Kind, Interceptor, Message}`) — an operational failure under fail-closed semantics. Rendered as 503 `internal_error`; the interceptor error metric IS recorded (faults must be observable).

### InterceptRequest / InterceptResult

`InterceptRequest` carries the full payload, parsed messages slice, canonical agent identity (`AgentName`, falling back to the payload's `model` field), the resolved agent config (`Agent *config.AgentConfig`, nil-safe), client profile, soft/hard limits, and current token count. `InterceptResult` returns the modified payload, a truncated flag, new token count, reason string, and skip flag.

### Metrics

Each interceptor reports duration, error count, and applied count via Prometheus metrics (`nenya_interceptor_duration_seconds`, `nenya_interceptor_errors_total`, `nenya_interceptor_applied_total`). The security layers add `nenya_injection_detections_total{action,category}`, `nenya_injection_escalations_total{verdict}`, and `nenya_spotlighted_total{source}`.

### Harness Envelope Exemption (NENYA-186)

Coding-agent harnesses splice imperative scaffolding into their own messages (`<system-reminder>`, `<env>`, `<command-*>`, `<additional_tools>`). `pipeline.ClassifyHarnessEnvelope` recognizes scaffolding only when the surface's ENTIRE content (whitespace aside) is one or more well-formed envelopes, it arrives as a client-authored plain-string `system`/`user` message, and every detection is imperative-wording (hidden-text/encoded/custom carriers keep it actionable); the exemption then counts the detections but excludes the content from the tier-1 action and the tier-2 escalation excerpts — the harness's imperative wording is never judged as user content. Structurally bounded so it cannot bypass the scanner: tool-role output, assistant turns, multimodal arrays, unterminated or attribute-bearing tags, spotlight-wrapped envelopes, text mixed with real user content, and tool-call arguments (always scanned and rewritten) remain fully actionable. Counted in `nenya_harness_envelopes_total{kind}`. The dispatch funnel also normalizes harness quirks: conflicting duplicate parameter spellings resolve to the canonical field (token caps keep the smaller value; `nenya_duplicate_params_total{param}`), and top-level fields no format path consumes are reported (`nenya_unknown_request_fields_total{format}`).

### Stage Audit: Client-Driven vs Target-Driven (NENYA-179)

Every request-mutating stage is classified by whose state decides it: **target-driven** (model resolution, provider sanitize hooks, capability gates, param-compat, cache injection, system-prompt hoisting, max-output clamp), **target-agnostic protocol repair** (message ordering, hop-by-hop headers), and **pair-driven** (client format × target executor): the harness normalization — a numeric coercion or surviving token-cap spelling is decided by the target rule alone (`param_compat.token_field`/`int_typed_params`, operator-declared; no built-in rename ships because a model-ID prefix is not evidence about the executor behind it), with the client's source format recorded, not decisive. The Anthropic conversion and `util.EffectiveOutputTokens` read BOTH cap spellings, so a cap can never be lost or escape the output reservation because of its name.

## Output-Side Defenses (Stream Path)

The upstream SSE stream flows through pluggable egress filters before reaching the client: provider response transformations (adapter system), the optional **ExfilGuard** URL policy (markdown links/images and bare URLs, sliding-window over deltas so a construct straddling chunk boundaries is still evaluated), and the **canary tripwire** watcher (exact-substring echo of the per-request marker on `stream`, `buffered`, and tool-args channels). Both can terminate the response with a structured SSE error frame (`error_kind=exfil_blocked` / `exfil_detected`) or rewrite content in place (`strip` / log-mode scrubbing). Buffered (non-streaming) bodies run the same policies via a full-body inspection. See [[Injection Defense]] for configuration and limitations.

## Advisory Judgment Layer

The content pipeline is deterministic by default. On top of it, Nenya exposes a
**typed advisory-judgment layer** (`internal/pipeline/judge.go`): bounded,
fail-closed LLM adjudications at specific ambiguous bands and buffered
checkpoints. The layer never replaces the deterministic tier — it can only
strengthen its verdict.

### Design rules

- **Code-owned, engine-agnostic contracts.** A `JudgmentContract` fixes the
  versioned system prompt and the closed verdict enum; configuration selects
  only the engine and budgets (`governance.judgments.*`, `governance.tfidf_rerank`,
  `governance.spotlight.risk_tiers`). The advisory model is never assumed to
  emit provider-native structured output — the reply is parsed to the contract
  enum (or read structurally on the System One transport) and any parse failure
  is an operational failure.
- **Strengthen-only.** A judgment verdict may tighten (reject, block, datamark,
  keep) a deterministic decision, never loosen it. `OK == false` (engine
  failure, timeout, budget exhaustion, contract violation, truncated excerpt)
  always falls back to the deterministic tier-1 verdict.
- **Placement rule.** Judgments run only at ambiguous bands and buffered
  checkpoints — never per SSE delta. Streaming paths that cannot buffer (the
  raw streaming response, the MCP buffered replay) are deliberately out of
  scope.
- **Fail-closed parsing.** The verdict must be a member of the contract enum;
  a nonzero `Truncated` flag makes a favorable verdict inconclusive (the tail
  was never examined).

### Sites

| Site               | Tier-1 basis                                                     | Judgment role                                                                    |
| ------------------ | ---------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `summary_fidelity` | window summarization                                             | `insufficient` under `strict` replaces the summary with deterministic truncation |
| `egress_screen`    | ExfilGuard flag, canary hit, entropy redaction, flagged MCP args | `exfil` blocks (strict) or is recorded (log)                                     |
| `tfidf_rerank`     | TF-IDF keep/drop cutoff                                          | `relevant` rescues a borderline dropped block                                    |
| `spotlight_tier`   | marker/plain heuristics                                          | resolves the ambiguous band; fails closed to datamarking                         |
| `injection`        | deterministic detector score band                                | classifier can clear surfaces; never weakens tier-1                              |

### Transports

The Judge drives `CallEngineChainObserved`, so a site can chain multiple
engines (agent alias, `provider/model`, inline). A target whose provider
declares `api_format: "systemone"` receives the contract as a typed `choice`
question (TypeSafe Jev, or a local Laya sidecar) and its typed answer is read
structurally; chat targets in the same chain keep the chat transport. Typed
answers below `escalate_below_confidence` cascade to the next target —
**confidence routes, never decides policy**. The typed state is capped at 2048
bytes and only marks `Truncated` when the System One target answers. See
[SYSTEM_ONE.md](SYSTEM_ONE.md#4-advisory-judgment-transport-shipped).

### Self-loop guard

Because every engine target is an outbound HTTP call, configuration validation
rejects any engine/judgment target — primary URL or any `format_urls` value —
that points at the gateway's own listen address and a `/v1/*` or `/proxy/*`
path (`config.validateSelfLoopGuard`): such a target would make the gateway
proxy to itself and deadlock under load.

### Metrics

`nenya_judgments_total{judgment,verdict,engine}` and
`nenya_judgment_duration_seconds{judgment}` cover all sites; site-specific
outcomes add `nenya_summary_gate_fallbacks_total{action}`,
`nenya_exfil_detections_total{reason,action}`, `nenya_tfidf_rescues_total`,
`nenya_spotlight_tiers_total{tier,source}`, and
`nenya_judgment_cascades_total{judgment}`.

## Context-Limit Retry

When an upstream provider returns an HTTP 400 with a `context_length` or `max_tokens` error, Nenya can automatically retry with a summarized payload (`internal/proxy/retry.go:318`).

### Trigger

The error classification in `handleContextLimitError` (`internal/proxy/retry.go:318`) checks:

1. `util.IsContextLengthError(statusCode, body)` — inspects status code and body for context limit patterns
2. `governance.auto_retry_on_context_limit` — must be enabled (default: true in config)

### Flow

1. **Detection**: Upstream returns 400 with context-limit error body
2. **Summarization**: `attemptContextLimitSummarization` parses the original payload, extracts messages, and calls `summarizeMessages` which invokes `CallEngineChain` with the configured engine targets
3. **Single attempt**: Only one summarization is attempted per request to prevent loops (`summarized` flag on `retryLoop`)
4. **Engine fallback**: Uses the full engine fallback chain (local Ollama → remote provider), same as the Bouncer
5. **Retry**: If summarization succeeds, the summarized payload is re-sent through the standard `retryLoop`. If it fails, the original error is returned to the client

### Configuration

Controlled by `governance.auto_retry_on_context_limit` (boolean, default `false`). Requires at least one configured engine target in `bouncer.engine`.

### Metrics

- `nenya_context_limit_errors_total{agent, provider, model}` — incremented on each context-limit error
- `nenya_summarization_retries_total{agent, provider, model}` — incremented on successful summarization and retry

## Local Engine Lifecycle

The `internal/local/` package manages the lifecycle of local Ollama models, handling load/unload from GPU memory, session tracking, and LRU eviction.

### Architecture

```
EngineManager (internal/local/manager.go:13)
  ├─ SessionManager (internal/local/session.go)
  │   ├─ model-loading/unloading via Ollama API
  │   └─ session state per model (loaded, loading, failed)
  └─ LRU eviction when MaxSessions exceeded
```

### Key Design Decisions

**Standard routing path**: Local models are NOT routed through a separate code path. They flow through the existing `retryLoop` → `prepareAndSend` → `streamResponse` pipeline as standard `UpstreamTarget`s. The `SessionManager` only handles load/unload lifecycle; chat completions are proxied by the existing Ollama provider adapter and `OllamaTransformer`.

**Startup preloading**: `EngineManager.Startup()` (`internal/local/manager.go:37`) loads all models in `config.local_engine.startup_models` sequentially at gateway startup. Failures are logged as warnings — the gateway continues without the local model.

**LRU eviction**: When `MaxSessions` is reached and a new model needs loading, the oldest session is evicted via `evictLRU` (`internal/local/manager.go:106`). Eviction creates a 30s context timeout for unloading.

**Thread safety**: Two mutexes with strict ordering: `EngineManager.mu` is acquired BEFORE `SessionManager.mu` to prevent deadlocks. All exports are goroutine-safe.

**Lock ordering**: `em.mu` (EngineManager) → `sm.mu` (SessionManager). Must be maintained in all methods.

### Configuration

```json
{
  "local_engine": {
    "base_url": "http://localhost:11434",
    "max_sessions": 3,
    "timeout_seconds": 120,
    "startup_models": ["qwen2.5-coder:7b"]
  }
}
```

## Cost Model (Peak/Off-Peak & Cached Input)

Cost is a first-class, privacy-neutral signal: per-model rate cards carry a standard (off-peak) input/output baseline, an optional peak pair, and an optional cache-read input rate. Providers may declare peak windows in UTC (`provider.peak_windows`, half-open, `weekdays_only`; DeepSeek declares two weekday blocks). `CalculateCost(PricingUsage{Input, CachedInput, Output, Peak})` prices cache hits at the cached rate, the remaining input and output at the window rate, with per-dimension peak fallback and clamps.

Used by: billing (buffered + streaming, window resolved at the recording instant; streaming prices cumulative usage and records the delta), the `max_cost_per_request` guard (peak, worst case), routing (standard baseline, time-invariant), discovery/merge (static pricing surfaces as catalog pricing on every path; an attached feed overrides baseline but preserves static peak/cached), and the operator surface (`nenya_cost_micro_usd_total{model,window}`, `/statsz` `cost_model`). See [COST_MODEL.md](COST_MODEL.md).

**Usage normalization invariants (NENYA-167).** Every upstream usage object is reduced to one canonical shape (`stream.NormalizeUsageTotals`), so streaming and buffered paths agree: **prompt is the total input including the cache dimensions** — Anthropic-native shapes (`input_tokens` excluding `cache_read_input_tokens`/`cache_creation_input_tokens`) get the cache counters folded in, which keeps a cache-write token from being counted twice; **completion is the total output including reasoning** — Gemini's native `thoughtsTokenCount` sits outside `candidatesTokenCount` and is added. Every placement is read (top-level OpenAI `usage` including usage-only final chunks, Anthropic `message_start`/`message_delta`, Gemini `usageMetadata`), and usage is committed at the first extraction point — before format conversion — so the per-TTL `cache_creation` breakdown survives conversions.

**Estimation drift (NENYA-135).** The embedded cl100k_base vocabulary drifts against non-OpenAI tokenizers (Gemini, CJK-heavy DeepSeek/Mistral: 20–100%). The gateway learns a per-model decaying `actual/estimated` ratio (`governance.token_calibration`) from dispatch estimates paired with real upstream `prompt_tokens`, and applies it to budget-critical estimates (context-window trim, input budget). Billed tokens are always the upstream-reported ones; `max_cost_per_request` and the rate limiter keep the raw client estimate. Known bias: failed dispatches leave estimates unpaired, deflating ratios for failure-prone models. Observed ratios: `/statsz` → `token_calibration`.

**Silent substitution (NENYA-173).** Aggregators sometimes return a different model than routed. When the upstream reports a model, a mismatch is warned once per dispatch and counted (`nenya_model_substitutions_total{requested,served}`); cost is attributed to the SERVED model's rate card when one exists, so rate cards and budgets stay honest (each model books its own cumulative — never a negative delta). Token counters and the calibration loop deliberately stay on the ROUTED model. A provider that always reports a versioned id (`gpt-4o-2024-11-20` for routed `gpt-4o`) warns on every request — use the exact id to avoid the noise.

**Single-claim semantics (NENYA-193).** A request's cost is booked **exactly once** across failovers, retries, and stream continuations: each attempt's usage is recorded as its own cumulative delta, a failed attempt that already booked usage is not re-billed by its successor, and the end-of-stream writer cannot charge a different key than the authenticated one.

## Structured Error Handling

Nenya uses a typed error system for client-facing diagnostics and internal retry decisions (`internal/infra/errors.go`, `internal/proxy/errors.go`, `internal/proxy/error_normalizer.go`).

### ErrorKind

The `ErrorKind` type (`internal/infra/errors.go:4`) categorizes errors into semantic classes:

| Kind                 | HTTP Mapping                                                                                 | Description                                                                                             |
| -------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `context_exceeded`   | 400                                                                                          | Upstream context-length exceeded                                                                        |
| `rate_limited`       | 429                                                                                          | Rate limit hit                                                                                          |
| `auth_failed`        | 401/403                                                                                      | Authentication failure                                                                                  |
| `model_not_found`    | 404                                                                                          | Model unavailable                                                                                       |
| `provider_timeout`   | 504                                                                                          | Upstream timeout                                                                                        |
| `provider_error`     | 502                                                                                          | Generic upstream failure                                                                                |
| `network_error`      | 502                                                                                          | Transport-level failure                                                                                 |
| `payload_too_large`  | 413                                                                                          | Request exceeds size limits                                                                             |
| `invalid_request`    | 400                                                                                          | Malformed or invalid request                                                                            |
| `user_request_timeout` | 408                                                                                          | Upstream 408: the request was delivered too slowly — the client's pacing fault, request-scoped, never retried or failed over (v0.23.0, NENYA-488)                        |
| `bouncer_error`      | 403                                                                                          | Engine interception failure with `bouncer.fail_open=false`, or oversized rich content under fail-closed |
| `injection_detected` | 403                                                                                          | Strict injection policy rejection (`pipeline.RejectError`)                                              |
| `exfil_blocked`      | 403 buffered; SSE frame on the already-committed 200 for streams                             | ExfilGuard `block` action                                                                               |
| `exfil_detected`     | 403 buffered; SSE frame on stream; tool-result error (no HTTP status) for refused tool calls | Canary tripwire `block` action                                                                          |
| `internal_error`     | 503 for strict security-interceptor faults and service-unavailable paths; 500 otherwise      | Gateway internal error                                                                                  |

### GatewayError

The structured `GatewayError` (`internal/proxy/error_normalizer.go:37`) wraps provider errors with:

- **Type**: `provider_error`, `rate_limit_error`, `invalid_request_error`, `authentication_error`, `not_found_error`, `gateway_error`, `bouncer_error`
- **OpenAI-compatible envelope**: `{"error": {"type": ..., "message": ..., "param": ..., "code": ...}}`
- **Provider context**: `Provider` field for multi-provider diagnostics
- **Error classification**: `Retryable()` and `ShouldFailover()` methods on `ErrorKind` for automated decisions

### Normalization

`ParseProviderError` (`internal/proxy/error_normalizer.go:189`) converts raw HTTP responses from upstream providers into `GatewayError` instances. It handles:

- Body parsing with 64KB limit (`maxErrorBodySize`)
- OpenRouter wrapper error unwrapping (metadata.raw extraction)
- Provider-specific error details (param, code fields)
- Body redaction for logging (secrets stripped before writing to logs)

### SSE Error Payloads

For streaming requests, `writeGatewayStreamError` (`internal/proxy/error_normalizer.go:369`) emits an OpenAI-compatible error as an SSE event followed by `[DONE]`, ensuring clients receive a properly terminated stream on failure.

## MCP Multi-Turn Tool Call Flow

When an agent has MCP servers configured, the LLM may respond with `tool_calls` targeting MCP tools. Nenya intercepts these locally:

```
Request with MCP tools injected
  │
  ├─ Buffer entire SSE response (no streaming to client yet)
  ├─ Parse response for tool_calls
  ├─ Reconstruct assistant message (with content or tool_calls) from buffered SSE
  ├─ No tool_calls → replay buffered response to client, done
  ├─ Only client tool_calls → replay to client, done
  └─ Has MCP tool_calls:
      ├─ Execute MCP tool calls in parallel
      ├─ Append assistant message + tool results to messages
      └─ Re-send to upstream (loop up to max_iterations)
```

**Buffered mode**: When MCP tools are present, responses are buffered in memory rather than streamed to the client. This allows inspection for tool calls before the client sees anything. The final response (with no tool calls) is replayed as a complete SSE stream. Buffer size is bounded by `MaxBodyBytes`.

**Tool name namespacing**: MCP tools are injected with the pattern `server__tool` (e.g., `mempalace__mempalace_search`). Non-MCP tool calls (from the client like `file_edit`) pass through unmodified.

**Mixed tool calls**: If the LLM calls both MCP and client tools in the same response, MCP tools are resolved first and the entire response is re-sent. The LLM may re-request client-only tools in the next iteration.

## Engine Reference System

Both `bouncer.engine` and `window.engine` use the `EngineRef` type which supports two JSON forms:

| Form            | Syntax                                          | Resolution                                                                                     |
| --------------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Agent reference | `"engine": "agent-name"`                        | Looks up `agents["agent-name"]`, builds one `EngineTarget` per model in the agent's model list |
| Inline object   | `"engine": {"provider": "...", "model": "..."}` | Single `EngineTarget` using the specified provider/model                                       |

Resolution happens once at config load time (`resolveEngineRefs` in `internal/config/engine_resolve.go`). The resolved `[]EngineTarget` slices are cached on the `EngineRef` struct — zero per-request overhead.

### `CallEngineChain`

`internal/pipeline/engine.go` implements `CallEngineChain` which iterates the target list:

1. For each target, selects the appropriate HTTP client (regular vs Ollama) based on provider `ApiFormat`
2. Applies per-target timeout from `EngineConfig.TimeoutSeconds` (falls back to provider's `timeout_seconds`, then hard default `60`)
3. On failure, logs a structured warning and tries the next target
4. Returns on first success; on all failures, returns the last error

All engine calls log `caller` (`bouncer` or `window`), `agent` name (or `inline`), `provider`, `model`, and `attempt`/`total` for observability.

## Model Discovery

Nenya dynamically fetches model catalogs from upstream providers at startup and on SIGHUP reload, replacing the static ModelRegistry with a three-tier priority system.

### Three-Tier Model Resolution

When resolving a model (for routing, `/v1/models` catalog, or `max_tokens` injection), Nenya uses this priority order:

1. **Config overrides** — Agent model entries with explicit `provider`, `max_context`, or `max_output` fields
2. **Discovered models** — Models fetched from provider `/v1/models` endpoints at startup/reload
3. **Static registry** — Built-in ModelRegistry fallback for known models

This allows:

- Custom local models (Ollama) to be discovered automatically
- Provider-specific overrides without code changes
- Graceful fallback when discovery fails (static registry still works)

### Discovery Process

At startup and on `systemctl reload nenya`:

1. **Concurrent fetch** — For each configured provider with an API key, fetch `/v1/models` in parallel (10s timeout per provider)
2. **Provider-specific parsing** — Each provider has a dedicated parser for its response format:
   - OpenAI-compatible: `{"data": [{"id": "..."}]}`
   - Anthropic: `{"data": [{"id": "...", "display_name": "..."}]}`
   - Gemini: `{"models": [{"name": "models/...", "inputTokenLimit": ..., "outputTokenLimit": ...}]}`
   - Ollama: `{"models": [{"name": "..."}]}`
3. **Merge with static registry** — Discovered models are merged with built-in ModelRegistry (config overrides take precedence)
4. **Update catalog** — The merged catalog is stored in `Gateway.ModelCatalog` and used for all subsequent model resolution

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

### `/v1/models` Endpoint

The `/v1/models` catalog endpoint now returns actual discovered models instead of wildcards:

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

Models are filtered to only show those with valid API keys configured. Agent names are also included as models (for agent-based routing).

### Thread Safety

- **ModelCatalog** — Internal `sync.RWMutex` protects all reads/writes
- **Gateway hot-swap** — `Proxy` uses `atomic.Pointer[gateway.NenyaGateway]` for zero-downtime reloads
- **Concurrent discovery** — Provider fetches run in parallel with proper goroutine lifecycle management and concurrency-limited health checks (configurable, default 5 concurrent)

### Graceful Degradation

If discovery fails for any provider:

- The provider is skipped with a warning log
- Static registry models for that provider still work
- Other providers' discovered models are still used
- `/v1/models` endpoint shows only successfully discovered models

This ensures Nenya never breaks due to discovery failures — it's a best-effort enhancement on top of the static registry.

## Capability Data: Advertised Modalities (NENYA-160)

Discovery payloads often advertise more than an ID. The OpenAI-shaped parser merges aggregator-structured fields — `architecture.input_modalities`/`output_modalities` (OpenRouter-style) and `context_length` — into the discovered model: vision/audio capabilities land in `ModelMetadata` (case-insensitive; unknown spellings ignored, never guessed) and the context length rides `MaxContext`. The record is SEEDED from the model-ID heuristics in `InferCapabilities` and the modalities overlay it, so an aggregator advertising only `["text"]` cannot erase the capabilities the ID implies; a modality-less entry carries no metadata record, so an empty record can never mask the heuristics. Related degradation signal: `nenya_empty_responses_total{model, provider, kind}` (`kind=stream|buffered`) counts upstream HTTP-200 responses with no content — the always-on early-warning for provider degradation.

## Capability-Gated Image Blocks (NENYA-149)

Image content is gated on the routed target before it leaves, instead of taking hard 400s from vision-less upstreams. Request side (`routing.DropUnsupportedVisionContent`, run in `SanitizePayload` with the target format): message content arrays lose image parts the routed model cannot accept — every image when the model lacks `vision`, a shape-unsendable image for the format (Anthropic message-content images are copied verbatim by the adapter and hard-400: `format_shape`; a remote URL where the converter only carries `data:`: `format_remote_url`), or a media type outside the format's table. An array emptied by the filter keeps a visible `[image omitted: ...]` text part. Tool-result side: MCP tool-result images ride as OpenAI `image_url` data URLs ONLY through the vision gate (primary target's model + format; 4 MiB/image cap; zero gate context = fail-closed drop). Every drop is counted in `nenya_vision_content_dropped_total{site, reason}` and debug-logged — never failing the request. Gate covers the chat dispatch builder only: `/v1/responses`, `/v1/embeddings`, `/proxy/*` forward images ungated (pre-existing behavior).

## Token Estimation (NENYA-157)

`NenyaGateway.CountRequestTokens` is the seed for per-target input budgets, trimming, and pipeline savings, and composes everything the request actually sends: message text (cl100k_base BPE; image placeholders excluded so an image is priced once), 4 tokens of framing per message, serialized tool/`response_format` declarations (+8 framing each), and each image by pixel area — Anthropic's published `(width × height) / 750` read from the container header inside the inlined base64 (PNG IHDR, JPEG frame header, GIF screen descriptor, WebP VP8X/VP8L) through a bounded 64 KiB probe, clamped to `[85, 1590]`, default 1105 when unmeasurable (remote URL, unknown container) — never zero. If the embedded vocabulary cannot load, `EstimateByClass` answers instead of zero: a class-weighted estimator calibrated against the real encoder (over-estimates indentation/prose/code/JSON; can under-estimate dense punctuation and some CJK — a safety net, not the budget source of record). The residual cl100k drift is corrected per model by the calibration loop (NENYA-135).

Client-supplied JSON schemas are budget-checked before routing (`jsonschema.CheckToolListBudget`/`CheckResponseFormatBudget`: nodes/depth/bytes → 400 `invalid_request`, counted in `nenya_schema_budget_rejections_total`) — untrusted schemas cannot exhaust the parser.

## Circuit Breaker

Each agent+provider+model combination is tracked independently by a circuit breaker.

### States

| State         | Behavior                                                                                                                                                             |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Closed**    | Normal operation. Tracks consecutive failures with semantic error classification. Trips to Open after `failure_threshold` failures (or immediately for auth errors). |
| **Open**      | All requests skipped. After `cooldown_seconds`, transitions to HalfOpen.                                                                                             |
| **HalfOpen**  | Allows up to `halfOpenMaxRequests` (3) probe requests. All succeed → Closed. Any fail → Open.                                                                        |
| **ForceOpen** | Immediately opened (used for HTTP 429 rate limits). Extends cooldown for quota exhaustion patterns.                                                                  |

The circuit breaker is checked twice per target: once during target list construction (`BuildTargetList`) and again immediately before sending the request (`prepareAndSend`). This prevents sending requests to providers that tripped while queued behind other targets.

### Semantic Error Classification

Failures are classified into 7 error classes for appropriate circuit breaker and backoff decisions (`model_not_found` is checked before the generic 4xx classes: an upstream that does not serve the requested model is a **target** fault, not a malformed client request, so the target is cooled down and locked for that model and the sweep moves on — NENYA-168):

| Error Class  | HTTP Status             | Backoff                               | Lock Behavior                     |
| ------------ | ----------------------- | ------------------------------------- | --------------------------------- |
| `auth`       | 401, 403                | 2 min cooldown                        | Trip to Open                      |
| `rate_limit` | 429                     | Exponential (500ms base, ±5% jitter) | Model-level lock with cooldown    |
| `quota`      | 400/402 (quota messages) | Exponential (60s base)              | Long cooldown, tracked separately |
| `capacity`   | 5xx (capacity/overload) | Exponential (30s base)               | Model-level lock                  |
| `model_not_found` | 404, or a 4xx naming a missing model (NENYA-168) | 60s cooldown | Model-level lock |
| `server`     | 500, 502, 504           | 1s cooldown                          | Transient, short backoff          |
| `context_limit` | 400/413/422 (overflow patterns) | none                      | No lock (a summarization retry handles it) |
| `unknown`    | any other status        | unmatched 400/413/422: 5s, no lock; otherwise 30s + lock |

`classifyHTTPError(status, body, backoffLevel)` parses provider-specific error messages for quota/capacity keywords and returns `CooldownDecision` with the appropriate class.

### Slow Calls as Failures (NENYA-153)

A breaker that only counts errors never trips on a provider that answers but takes minutes. With `governance.slow_call_threshold_seconds` (per-agent override `agents.<name>.slow_call_threshold_seconds`), a call slower than the threshold is charged with `RecordFailure` **instead of** `RecordSuccess` — the client still receives the answer, only the breaker sees the failure (a slow call never closes a half-open circuit — it re-opens it). The clock is the time-to-first-effective-output on streaming paths (NENYA-178), so a slow-thinking model is not punished for reasoning time, and the whole call on buffered paths; measured once per target attempt (a failover to another target is measured on its own). Metric: `nenya_slow_calls_total`; circuit state visible in `/statsz`.

### Exponential Backoff

The `BackoffTracker` manages per-model backoff levels with capped exponential growth:

- **Backoff Levels**: 0–15 (capped at max)
- **Base Delays**: rate_limit=500ms, quota=60s, capacity=30s
- **Jitter**: ±10% per level to prevent thundering herd
- **Increment**: `RecordFailureWithStatus` calls `cb.Increment(model)` which increments the backoff level
- **Reset**: `RecordSuccessWithModel` calls `cb.Reset(model)` which clears the backoff state
- **Callback**: `SetBackoffIncrementCallback(onIncrement func(key string, level int))` for metrics emission (`nenya_backoff_increments_total`)

### Model-Level Locks

Individual model+provider combinations can be locked (skipped) without tripping the circuit breaker:

| Method                     | Purpose                                 |
| -------------------------- | --------------------------------------- |
| `IsModelLocked(model)`     | Check if model is in cooldown           |
| `GetModelLockUntil(model)` | Get remaining cooldown duration         |
| `UnlockModel(model)`       | Manually clear a model lock             |
| `GetBackoffLevel(model)`   | Query current backoff level for a model |

Model locks are checked during `BuildTargetList` — locked models are skipped before dispatch. Locks are automatically cleared when `RecordSuccessWithModel` is called.

### Observability

- `/statsz` endpoint exposes `circuit_breakers` map with per-key state, plus `model_locks` and `backoff_level` from `SnapshotDetailed`
- State transitions are logged: WARN on trip, INFO on recovery/probe
- Prometheus gauges:
  - `nenya_cb_state{key, state}` — 0/1 for Closed/Open per circuit key
  - `nenya_cb_state_transitions_total{key, from, to}` — state change counter
  - `nenya_backoff_increments_total{key, provider, model, level}` — backoff level distribution

### Configuration

| Field                    | JSON Key                 | Default | Description                                           |
| ------------------------ | ------------------------ | ------- | ----------------------------------------------------- |
| `failure_threshold`      | `failure_threshold`      | `5`     | Consecutive failures before circuit trips             |
| `success_threshold`      | `success_threshold`      | `1`     | Consecutive successes in HalfOpen to recover          |
| `max_retries`            | `max_retries`            | `0`     | Cap on retry attempts per request (0 = unlimited)     |
| `cooldown_seconds`       | `cooldown_seconds`       | `60`    | Duration to wait before transitioning Open → HalfOpen |
| `half_open_max_requests` | `half_open_max_requests` | `3`     | Max probe requests in HalfOpen state                  |

### Per-Provider Multi-Account Handling

For providers with multiple credential accounts (configured via `accounts[]` in the config), circuit breaker tracking is scoped to `provider + model` only — not the individual account. This allows automatic account rotation when a specific account hits a rate limit, while tracking failures across the entire provider. The `UpstreamTarget` includes the `AccountKey` field for credential selection, but circuit breaker keys omit it.

### Backoff and Threshold Enhancements

The circuit breaker integrates with the `BackoffTracker` for exponential backoff on rate-limit and quota errors. `calculateBackoff` (`internal/proxy/retry.go:50`) implements base 500ms exponential doubling with ±750ms jitter, capped at 8 seconds. Per-provider `RetryableStatusCodes` allow custom retry policies beyond the standard defaults (429, 500, 502, 503, 504, 529, 520–526).

### Idempotency-Key Forwarding

A provider that declares `providers.<name>.idempotency_header` (built-in: `anthropic` → `Idempotency-Key`) receives an idempotency key on chat dispatch, so a gateway-initiated retry of the SAME request body is exactly-once where the upstream dedups instead of billed twice. The key is bound to the **dispatched body**: every attempt that re-sends an identical body — retry-in-place, failover between accounts of the same provider — presents the SAME key (the double-billing case), while a re-dispatch whose body differs (MCP multi-turn iteration, stream continuation, corrective param-strip/summarization retry) is re-keyed. The value is the client's `Idempotency-Key` (trimmed, visible ASCII, ≤255 chars) for the first dispatched body, else `nenya-<hash>` from the body digest + per-request nonce. Admission clears any client-supplied binding, so a client cannot pin a key to a body of its choosing. Scope: every dispatch through the shared dispatch builder (chat routes, passthrough endpoints, the extensions family); engine/judgment dispatches carry no key.

## Unsendable-Content Reporting (NENYA-176)

A translation between wire shapes only ever carries what the target shape can represent — the no-silent-drop rule: what a faithful representation exists for is surfaced (Anthropic `thinking` text becomes `reasoning_content` on the OpenAI shape; an OpenAI upstream's `reasoning_content` rides as visible `[reasoning]` text toward Anthropic-native clients); everything else (`redacted_thinking`, the unrepresentable `signature` blob, `document`, web-search tool results, unmapped block types) is recorded on a per-translation `adapter.DropReport`, and `flattenContentArrays` marks image/attachment parts inline with `[unsendable content: <type>]` for models without content arrays. A non-empty report emits a Warn log, counts `nenya_unsendable_content_total{kind}`, and sets the client-visible `X-Nenya-Dropped-Content` header (merged across translations). A report never fails the request; it annotates fidelity loss instead of hiding it.

## Trace Parentage & Usage Attributes (NENYA-187)

`internal/tracing` is OTel-lite (spans as structured slog records, W3C traceparent propagation). Parentage is a policy: the **request span adopts** the client's inbound `traceparent` (the client's trace is continued, propagated upstream, echoed on the response), while **gateway-initiated work** — the MCP multi-turn loop and engine/judgment calls — **roots its own trace and links the client's context** (`StartGatewaySpan`, `linked_trace_id`/`linked_span_id`), so gateway-rooted spans always use gateway-generated ids. The Info-level `request trace` summary carries GenAI-semconv usage attributes (`gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`/`output_tokens`, plus cache/reasoning details when non-zero), so provider cache spellings fold into one attribute set on both paths.

### Policy Refusal Failover (NENYA-191)

A provider can decline generated content without failing: a policy-worded rejection payload, or a clean stream terminal with a refusal-class stop reason (`refusal`, `content_filter`, `safeguard`, `safety`; Gemini `SAFETY`/`PROHIBITED_CONTENT`/`RECITATION`/…). Neither is a provider fault, so the phase decides: **pre-content** (nothing delivered) fails over to the next target synchronously WITHOUT charging cooldown/breaker (`nenya_stream_bootstrap_total{outcome="refusal_failover"}`; the /v1/messages route shares the taxonomy); **post-content** (renderable output delivered — an OpenAI `refusal` delta *is* output) is terminal: never re-dispatched, never cached (NENYA-27). On the last target a pre-content refusal is forwarded so the client sees it. On a `sticky_provider` agent a policy refusal is its own fail reason: the default policy allows failover, `lenient` allows it without benching the target (it is not a fault), `strict` still stops the sweep.

## Provider Adapter Pattern

The `internal/adapter` package implements the Adapter Pattern to manage provider-specific wire format differences. See [[Adapters]] for full details.

## SSE Streaming Pipeline

The streaming pipeline is built from composable `io.Reader` and `io.Writer` wrappers:

| Component               | Direction                | Purpose                                                                                                                                                                                                                                                                                                                                                                                                     |
| ----------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `stallReader`           | Read from upstream       | Aborts after 300s of no data (stall detection), extends to 600s during thinking/reasoning phases when SSETransformingReader detects thinking events (OpenAI `reasoning_content` deltas, Anthropic `content_block_start` with type `thinking` or `content_block_delta` with type `thinking_delta`). Per-provider override available via `providers.<name>.stream_idle_timeout_seconds`.                      |
| client-facing keepalive | Write to client         | With `server.stream_keepalive_interval_seconds` > 0 (v0.22.0), the stall reader's idle tick emits an SSE comment line (`: keepalive`) to the CLIENT between dispatch and the first effective output so idle-timeout intermediaries do not cut the connection. The frame rides the upstream `stallReader` tick AS READ DATA (scanner-safe); emission stops at the first effective output via the reader's own hook chain (continuation attempts stop emitting too), and a keepalive write re-arms the NENYA-155 per-write client deadline deliberately — `client_stalled` then means the client cannot receive even keepalives, while upstream silence stays bounded by the stall timer. Requires `stream_idle_timeout_seconds` > 0; chat streaming routes only (`/v1/responses` and `/proxy/*` SSE are not armed). Capped at `86400` (24h). |
| `SSETransformingReader` | Read from upstream       | Parses SSE frames, calls `adapter.MutateResponse()` per chunk, extracts usage, fires `OnContent` and `OnThinking` callbacks. Handles bidirectional format conversion (OpenAI ↔ Anthropic) when `SourceFormat` is `"anthropic"` via `AnthropicAdapter.ConvertAnthropicToOpenAI()`. Thinking detection via `ExtractThinkingSignal()` prevents false stall positives during extended silent reasoning phases. |
| `StreamFilter`          | Read                     | Kills stream if blocked execution patterns detected                                                                                                                                                                                                                                                                                                                                                         |
| `immediateFlushWriter`  | Write to client          | Wraps `http.ResponseWriter`, calls `Flush()` after every `Write()`                                                                                                                                                                                                                                                                                                                                          |
| `sseTeeWriter`          | Write to client + buffer | Captures response bytes for response cache storage                                                                                                                                                                                                                                                                                                                                                          |
| `emptyStreamSSE`        | Write to client          | Emits SSE error payload when upstream returns 200 with empty body (when `empty_stream_as_error` is enabled)                                                                                                                                                                                                                                                                                                 |

Buffer pooling via `sync.Pool` (32KB buffers) reduces GC pressure under high concurrency.

**Streaming usage attribution (v0.22.0):** on streaming dispatches to stream_options-capable OpenAI-shape targets the gateway injects `stream_options.include_usage=true` — usage accounting (billing, `/statsz`, TPM) never depends on client opt-in. OpenAI-shape clients therefore receive the standard terminal usage chunk (empty `choices` + `usage`) even when they did not ask; Anthropic-shape clients are unaffected (the converter consumes the frame), `openai-responses` targets carry usage natively (excluded from the injection), and incapable targets keep the strip.

## Graceful Shutdown

The gateway supports graceful shutdown with a configurable context deadline:

### Shutdown Process

1. **Signal Handling**: `SIGTERM` / `SIGINT` triggers `Shutdown(ctx)` on the gateway and proxy
2. **In-Flight Requests**: HTTP server accepts new connections for 5s grace period, then stops accepting
3. **Upstream Connections**: In-flight SSE streams complete normally; clients receive full responses
4. **MCP Clients**: `Shutdown` calls `Close()` on all MCP client connections with a 10s timeout
5. **Response Cache**: Background evictor goroutine stops
6. **Metrics**: Final metrics flush before exit

### Implementation

- **Gateway**: `func (g *NenyaGateway) Shutdown(ctx context.Context) error` — closes HTTP client, MCP clients, clears secure memory
- **Proxy**: `func (p *Proxy) Shutdown(ctx context.Context) error` — shuts down HTTP server with grace period
- **Hot Reload**: `Reload()` uses atomic pointer swap (`atomic.StorePointer`) for zero-downtime config changes without shutdown

## Debug Profiling

When `debug.pprof_enabled` is `true` (default: `false`), Nenya exposes Go's `net/http/pprof` endpoints:

| Endpoint                              | Description                |
| ------------------------------------- | -------------------------- |
| `GET /debug/pprof/`                   | Profiling index            |
| `GET /debug/pprof/goroutine`          | Goroutine stack traces     |
| `GET /debug/pprof/heap`               | Heap allocation profile    |
| `GET /debug/pprof/threadcreate`       | Thread creation profile    |
| `GET /debug/pprof/block`              | Goroutine blocking profile |
| `GET /debug/pprof/mutex`              | Mutex contention profile   |
| `GET /debug/pprof/allocs`             | Allocation profile         |
| `GET /debug/pprof/profile?seconds=30` | CPU profile (30s capture)  |

**Security**: All `/debug/pprof/*` endpoints require `Authorization: Bearer <client_token>` or valid API key (same as `/v1/*`).

**Configuration**:

```json
{
  "server": {
    "log_level": "info"
  },
  "debug": {
    "pprof_enabled": false
  }
}
```

Enabling debug profiling is **not recommended for production** — use only during development or performance troubleshooting.

## Response Cache

In-memory LRU cache with deterministic SHA-256 fingerprinting. See [[[Configuration]]](CONFIGURATION.md#response_cache) for configuration.

- **Cache key**: SHA-256 of canonical JSON subset (`model`, `messages`, `temperature`, `top_p`, `max_tokens`, `tools`, `tool_choice`, `response_format`, `stop`, `stream`)
- **Storage**: Completed SSE streams captured via `sseTeeWriter`
- **Replay**: Cache hits replay the stored SSE stream with `X-Nenya-Cache-Status: HIT`
- **Bypass**: `x-nenya-cache-force-refresh` header forces cache miss
- **Eviction**: Background goroutine sweeps expired entries every `evict_every_seconds`

## Empty-Stream Detection

When an upstream provider returns `200 OK` with a zero-byte body, the SSE stream completes without any data events. If `governance.empty_stream_as_error` is enabled (default: `true`), Nenya treats this condition as a failure:

1. **Detection** — After `copyStream` completes, the number of bytes written is checked. Zero bytes with no error signals an empty stream.
2. **SSE Error Payload** — An SSE error chunk is emitted to the client:
   ```json
   data: {"type":"error","error":{"code":"empty_response","message":"empty upstream SSE"}}
   data: [DONE]
   ```
   This structured payload is recognized by OpenCode's `parseStreamError` as a retryable `APIError`, triggering the client-side retry mechanism.
3. **Metrics** — The counter `nenya_empty_stream_total{model,provider}` is incremented, allowing operators to identify problematic providers.
4. **Circuit Breaker** — The failure is recorded via `AgentState.RecordFailure`, contributing to cooldown and circuit breaker state.

When the flag is disabled, empty streams are treated as a successful response and the client receives a `200 OK` with no SSE events, preserving backward compatibility.

## Early Stream-Error Detection

Some providers return `200 OK` with SSE headers, then immediately emit a terminal error payload inside the stream — e.g. an OpenAI-style `{"error":{"message":"Streaming response failed: [502] ...","type":"server_error"}}` or an Anthropic `event: error` block. Because headers are already committed, Nenya historically forwarded these bytes to the client, interrupting the agent workflow mid-turn instead of failing over. When `governance.early_stream_error_failover` is enabled (default: `true`), Nenya probes the stream head before committing headers:

1. **Probe** — Before `http.Flusher`/`WriteHeader`, the proxy reads the first chunk (up to the body-read buffer size, default 4096 bytes) from the upstream body.
2. **Classification** — `classifyStreamHead` (`internal/proxy/stream_probe.go`) scans the chunk:
   - **Empty** — zero bytes → empty-stream path (see above).
   - **Error** — the first significant line is an OpenAI `{"error":...}`, an `event: error` SSE line, or any data payload carrying a flat `"type"` field ending in `_error` (e.g. `"type":"server_error"`). Content events before the error keep the stream classified as normal.
   - **Normal** — an SSE `data:` payload or any content chunk → treat the stream as healthy.
   - **Undetermined** — a partial JSON fragment that cannot yet be classified (no complete line). The stream is treated as normal and bytes are preserved; a true error would still be surfaced via the observer path below.
3. **Action**
   - **Error + next target exists** → close the upstream body, cancel the request, record a failure via `AgentState.RecordFailure` (feeding cooldown/circuit breaker), increment `nenya_stream_early_errors_total{model,provider,outcome="failover"}`, and return an empty stream result so the retry loop moves to the next target. The client never sees the error bytes.
   - **Error + last target** → the error payload is forwarded to the client unchanged and `nenya_stream_early_errors_total{model,provider,outcome="forwarded_last_target"}` is incremented — no infinite failover loop.
4. **Byte Preservation** — Any bytes read during the probe are replayed through a `prefixedReadCloser` so non-empty/non-error streams are forwarded exactly as received.

**Mid-stream errors (after headers are committed)** are handled separately: `internal/stream/reader.go` classifies data payloads as errors via `IsStreamErrorPayload` (`internal/stream/errors.go`) and notifies the upstream observer with an `"error"` event, so the per-target circuit breaker records failures even when failover at the probe stage already occurred or when the probe was disabled. This keeps cooldown/circuit-breaker state accurate for future requests.

When `early_stream_error_failover` is disabled, the probe still detects empty streams (driven by `empty_stream_as_error`), but SSE error payloads are forwarded to the client untouched.

## Stream Continuation

Providers sometimes truncate an SSE stream mid-generation: the client has received content deltas, but the stream ends without a terminal `finish_reason` and without `data: [DONE]`. Historically this surfaced to the agent as a cut-off assistant message. When `governance.stream_continuation` is enabled (default: `true`), Nenya transparently resumes the interrupted generation:

1. **Detection** — When an upstream stream ends with content already streamed but no terminal event, the recovery layer (`internal/proxy/stream_recovery.go`) classifies the ending. A tool call in flight disables continuation entirely (partial tool-call payloads cannot be safely resumed).
2. **Re-dispatch** — The gateway re-sends the request to the **same target** with the partial assistant message appended to the `messages` array (including partial `reasoning_content` when `stream_continuation.include_reasoning` is set, default `false`). The model continues from where it stopped.
3. **Attempt budget** — `stream_continuation.max_attempts` (default `2`, capped at `5`) bounds the total attempts _including_ the original request, so amplification is bounded.
4. **Transparency** — Continuation chunks are appended to the same SSE stream; the client sees one seamless response.

Metrics: `nenya_stream_interrupts_total{model,provider,reason}` counts interrupted upstream streams (`reason="timeout"`), and `nenya_stream_continuations_total{model,provider,reason}` counts continuations by outcome: `recovered`, `gave_up_no_content`, `gave_up_tool_call`, `gave_up_redispatch`, or `gave_up_exhausted`.

Cross-model fallback resume is not implemented: `stream_continuation.same_model_only` defaults to `true`, and an explicit `false` currently opts out of continuation entirely.

## Sticky Session Routing (SessionRouter)

The `sticky` agent routing strategy (`agents.<name>.strategy`) pins a conversation to a single provider/model so provider-side prefix caches stay warm across turns. Implementation lives in `internal/routing/session.go`:

- **Session key** — SHA-256 over `agent name + system prompt + first user message`. Semantically identical conversations map to the same pin; unrelated conversations spread via the agent request counter (same rotation as `round-robin`).
- **Pin store** — In-memory LRU map capped at 512 pins. Each pin records the chosen target, the serving account ID, and a last-seen timestamp; idle pins expire after `sticky_session_ttl_seconds` (default `3600`, max `86400`) and the session re-pins on its next request.
- **Account pinning** — On multi-account providers, target build resolves the pinned account first via `AccountManager.SelectAccountByID` and prefers it over LRU selection for the pinned provider/model entry. Health gates: present in the pool, active, not rate-limited (cooldown), not model-locked, and not billing-exhausted (`BillingTracker.IsExhausted`, checked at the gateway layer). Any miss falls back to the normal LRU path. Single-account (legacy `api_key`) providers are unaffected.
- **Failover behavior** — If the pinned account goes cooling, model-locked, or billing-exhausted mid-session, target build silently selects a sibling account (LRU) for the same provider/model and the pin follows the sibling (recorded as `reason="failover"`). If the whole pinned target is lost (cooling, filtered by billing exhaustion, or no longer context-compatible), the session re-pins to the next healthy target. A pin whose provider/model **and account** still match the served target is never re-pinned; account drift re-pins the session to the served sibling, except when the served target carries no account (resolution failed entirely), in which case the pin is preserved for recovery.
- **Reload survival** — Pins are held outside the agent config objects and survive SIGHUP configuration reloads.

Metrics: `nenya_session_active` (gauge, non-expired pins) and `nenya_session_pin_changes_total{reason}` with reasons `new`, `failover`, `expired` (idle TTL), and `evicted` (LRU cap).

See [[Routing#Agent Routing Strategies]] for configuration.

## Latency Tracker

`infra.LatencyTracker` tracks per-model response times for latency-aware routing. When `context.auto_reorder_by_latency` is enabled, targets are sorted by historical median latency (fastest first) before routing.

### Implementation

- **Sorted buffer**: Samples are maintained in sorted order via incremental binary-search insertion — O(n) per `Record()` instead of O(n log n) full sort. The median is a direct index lookup (`buf[len/2]`).
- **Sliding window**: At most 100 samples per model/provider key. When the buffer overflows, the oldest sample is dropped via explicit copy to a new slice (prevents the underlying array from leaking memory).
- **Eviction**: Stale entries (no updates for 1 hour) are evicted on each `Record()` call.
- **Jitter**: `LatencyTracker.SortByLatency` applies ±5% random jitter to median latencies before comparison to prevent thundering herd — all clients hitting the same fastest provider simultaneously. The jitter function is injectable for deterministic testing.

## Graceful Degradation

Nenya is designed to never break the flow between AI coding clients (OpenCode, Aider) and upstream providers. The following mechanisms ensure resilience:

### Best-Effort vs Fail-Closed Content Pipeline

The token-saving stages (prefix cache, compaction, tool-call/thought pruning, window, TF-IDF truncation) and engine interception under `bouncer.fail_open=true` run best-effort: a failure is logged and the request proceeds with the interceptor output.

The **security** stages do not: `RedactInterceptor`, `SpotlightInterceptor`, `InjectionInterceptor`, and `EntropyInterceptor` implement `Strict()` and fail closed on operational faults — the request aborts with `503 error_kind=internal_error` rather than forwarding unprocessed content (see [[Architecture#interceptor-chain|Interceptor Chain]]). Policy decisions always abort too: strict injection rejections and bouncer fail-closed rejections return `403` with their specific `error_kind`.

### Skip on Engine Failure

When `bouncer.fail_open` is `true` (default):

- **Soft limit** (Tier 2): Engine summarization fails → original payload forwarded unchanged
- **Hard limit** (Tier 3): Engine summarization fails → original payload forwarded unchanged (not truncated). When `tfidf_query_source` is set and TF-IDF reduces the payload below `soft_limit`, the engine call is skipped entirely.

This means users without a local Ollama instance can use Nenya purely as a routing proxy with regex-based secret redaction.

### Exhaustive Fallback

For agents with multiple models in a fallback chain, non-retryable errors (e.g., HTTP 400, 401) from one provider still try the next provider before returning an error to the client. Only when all targets are exhausted does the gateway return an error.

### Client Disconnect Cleanup

When a client disconnects during SSE streaming, the upstream connection is aborted and a 5-second timeout ensures the stream copy goroutine doesn't leak indefinitely.

### Empty-Stream Detection

When an upstream provider returns `200 OK` with a zero-byte body, Nenya can optionally treat this as a failure (when `governance.empty_stream_as_error` is enabled, default `true`). A structured SSE error payload is emitted to the client, which OpenCode recognizes as a retryable error, allowing fallback to the next target in the agent chain. This prevents the client from hanging on an empty response and provides observability via the `nenya_empty_stream_total` metric. When disabled, empty streams are treated as successful responses for backward compatibility.

### MCP Graceful Degradation

MCP integration follows the same best-effort philosophy:

- **Server unreachable**: If an MCP server is unreachable at startup, tools from that server are not injected. A warning is logged. Other MCP servers and the request itself proceed normally.
- **Server goes down mid-session**: The MCP client's HTTP+SSE transport detects the disconnection. The tool index is still available from cache, but new tool calls to that server will fail with an error result. The error is returned as a tool result to the LLM, which can decide to retry or inform the user.
- **Argument policy rejection**: A call whose arguments fail the guard (schema, size cap, URL policy) is returned to the model as an error tool result; auto-search rejections surface as a failed search and auto-save rejections fall back to the next server. The client response is unaffected.
- **Timeout**: Each MCP tool call has a 30s timeout (configurable per-server). Timeouts are returned as error results.
- **Max iterations**: The MCP multi-turn loop has a configurable max iteration count (default: 10). When exhausted, the last buffered response is replayed to the client.

## Context Package Usage

Nenya follows Go context best practices for request-scoped values, cancellation, and timeouts:

### Context Propagation

- **Incoming requests**: `r.Context()` from `http.Request` is the root context for each client request
- **Request lifecycle**: Context is threaded through the entire call stack: `handleChatCompletions` → routing → validation → upstream calls
- **Gateway initialization**: Startup/shutdown contexts are created in `main.go` and passed to `gateway.New()` and `Reload()`
- **Validation**: Config/health check validation functions accept `context.Context` to allow cancellation during startup

### Timeout Enforcement

Each outbound call path applies appropriate timeouts:

- **Chat completions**: Uses `provider.TimeoutSeconds` from config (falls back to transport-level timeouts)
- **Embeddings/Responses**: Uses `provider.TimeoutSeconds` from config
- **Passthrough**: Uses `provider.TimeoutSeconds` from config
- **Auto-search**: 10-second timeout to bound MCP search latency
- **Model discovery**: 10-second timeout per provider fetch (concurrent)
- **MCP multi-turn loop**: 5-minute overall deadline to prevent runaway loops
- **MCP tool calls**: 30-second timeout per tool call
- **Health checks**: 5-second timeout for provider availability checks

### Goroutine Lifecycle

All goroutines respect context cancellation or use detached contexts:

- **Stream copying goroutines**: Use request context via `copyStream(ctx, ...)`
- **Discovery goroutines**: Use parent context with per-provider timeout via `context.WithTimeout`
- **Response cache evictor**: Uses `sync.WaitGroup` for clean shutdown on gateway stop
- **MCP auto-save**: Uses `context.Background()` for fire-and-forget semantics (best-effort, outlives request)
- **Background loops**: Use dedicated cancellation channels (`closeCh`, `stopCh`)

### Loop Cancellation

Long-running loops regularly check for cancellation:

- `pipeSSE` → `select { case <-ctx.Done(): }`
- `copyStream` → `if ctx.Err() != nil`
- MCP multi-turn loop → `select { case <-mcpLoopCtx.Done(): }`
- MCP transport loops → `select { case <-closeCh: }`
- Background workers → `select { case <-stopCh: }`

This ensures prompt cleanup during graceful shutdown, client disconnect, or timeout scenarios.

## IDE Compatibility

Nenya detects IDE clients (Cursor, OpenCode) via `User-Agent` header inspection and adapts the content pipeline to preserve code structure. Unknown clients get standard pipeline behavior with zero regression risk.

### Client Classification (`internal/pipeline/client.go`)

`ClassifyClient(headers http.Header)` returns a `ClientProfile{IsIDE, ClientName}`. Inspects multiple headers (`User-Agent`, `Editor-Version`, `Editor-Plugin-Version`). Detection patterns are extensible via the `clientPatterns` registry.

### IDE-Aware Pipeline Behavior

| Stage                    | Non-IDE Clients                                | IDE Clients                                                                                                                                                                     |
| ------------------------ | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Secret redaction**     | Regex on entire text                           | Same — redacts unconditionally including inside code fences                                                                                                                     |
| **Text compaction**      | Collapse blank lines, trim whitespace          | **Skipped entirely** — preserves whitespace and line references                                                                                                                 |
| **Tool call pruning**    | Compact old assistant+tool pairs               | **Skipped entirely** — preserves full tool context for IDE agents                                                                                                               |
| **Thought pruning**      | Strip `<think.../think>` reasoning blocks      | Same — reasoning tokens stripped from assistant history. The `reasoning_content` field is preserved in the shared pipeline and stripped per-target for non-reasoning providers. |
| **Truncation**           | Character-boundary middle-out                  | `TruncateMiddleOutCodeAware` — snaps cuts to blank-line boundaries                                                                                                              |
| **TF-IDF Truncation**    | Same as IDE — when `tfidf_query_source` is set | Same — splits into blocks, scores by relevance, keeps highest-scoring. Pure Go, zero network calls.                                                                             |
| **Engine summarization** | Generic privacy filter prompt                  | Code-preserving prompt — only redacts secrets, never restructures code                                                                                                          |

### Code Fence Detection (`internal/pipeline/code_detect.go`)

`DetectCodeFences(text)` returns `[]CodeSpan{Start, End, Language}` for markdown fenced code blocks (` ``` `). Used by code-boundary-aware truncation and summarization to avoid cutting inside code blocks.

### Structured Content Handling (`internal/gateway/gateway.go`)

`ExtractContentText` handles the full OpenAI content array spec:

- `{type: "text"}` — concatenated as before
- `{type: "image_url"}` — replaced with `[image]` placeholder for token counting
- `{type: "input_json"}` — serialized to JSON for token counting

Tool call fields (`tool_calls`, `tool_call_id`, `function_call`) pass through sanitization unmodified.
