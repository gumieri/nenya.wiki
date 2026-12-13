# Roadmap

Planned features and improvements for Nenya. Items are grouped by domain — implementation order depends on user demand and technical feasibility.

## API Surface Expansion

### Non-Streaming Chat Completions ✅ *Completed*
Synchronous non-streaming responses (`stream: false`) — buffers upstream SSE into complete JSON response before returning.

### Responses API ✅ *Completed*
Full lifecycle (`/v1/responses`) with GET/POST/DELETE support.

### Embeddings (Enhanced) ✅ *Completed*
Token counting, rate limiting, and usage tracking for embeddings requests.

### File Operations ✅ *Completed*
File CRUD (`/v1/files`): create, list, get, delete, content download.

### Batch Processing ✅ *Completed*
Batch API (`/v1/batches`): submit, check status, cancel, retrieve results.

### Passthrough Proxy ✅ *Completed*
`/proxy/{provider}/*` — arbitrary HTTP method passthrough with auth injection, SSE streaming auto-detect.

### OpenAPI Specification 🔜 *Planned*
Auto-generated spec served at `/openapi.json`.

  ## Intelligence & Routing

### Model Discovery ✅ *Completed*
Dynamic fetch of `/v1/models` from providers at startup and on reload.

### Semantic Caching ✅ *Completed*
Vector-based caching using local embeddings and cosine similarity (zero-dep, in-memory).

### Interceptor Chain ✅ *Completed*
Priority-ordered pipeline (regex redaction, spotlighting, injection detection, entropy filtering, TF-IDF relevance scoring, engine summarization); security stages fail closed, token-saving stages fail open.

### Injection & Exfiltration Defense ✅ *Completed*
Anti-poisoning stack: deterministic prompt-injection detection with advisory two-tier escalation, untrusted-content spotlighting (arXiv:2403.14720), output ExfilGuard URL policy, egress canary tripwires, fail-closed chain semantics, and a tool-call argument guard (schema, size, URL policy) for Nenya-managed MCP servers. Threat model, rollout playbook, and limitations: [[Injection Defense]].

### TF-IDF Relevance Pruning ✅ *Completed*
Relevance-scored content block retention for IDE clients when `tfidf_query_source` is configured.

### Context-Limit Auto-Retry ✅ *Completed*
Automatic summarization via engine and retry on upstream context-length errors.

### Account Pinning (Sticky Routing) ✅ *Completed*
Multi-account providers keep a sticky session on the serving account: the pin carries the account ID, target build prefers it via `SelectAccountByID` (health gates: active, not cooling, not model-locked, not billing-exhausted; LRU fallback), and the pin follows a sibling account when the pinned one goes cooling/exhausted mid-session.

### Local Engine Lifecycle ✅ *Completed*
Preload and unload local Ollama models with LRU eviction.

### Auto-Fallback Intelligence 🔜 *Planned*
Elo rank-based fallback with capability overlap scoring.

### Model Metadata 🔜 *Planned*
External model list with pricing, categories, rankings for cost tracking.

## Billing & Cost

### Billing-Aware Routing ✅ *Completed*
Per-account spend tracking, quota polling, exhaustion filtering, per-agent budget limits, and scoring bonuses for free models.

### Account Attribution ✅ *Completed*
Multi-account provider selection with per-account spend/exhaustion/quota tracking. Accounts thread through target building to all billing operations.

### Quota Fetcher ✅ *Completed*
Per-provider quota polling with multiple sources (API, headers, none), exponential backoff with jitter, and configurable timeouts.

## Admin API (for External Dashboard)

### Usage Analytics API 🔜 *Planned*
Detailed per-agent/model/provider usage breakdowns with time-series data.

### Configuration Management API 🔜 *Planned*
CRUD via API with internal hot-reload — manage agents, providers, and keys without editing JSON.

### Circuit Breaker Management API 🔜 *Planned*
Inspect and manually control circuit breaker state per target.

## Privacy & Security ✅ *Shipped in v0.21.0*

The four-module privacy wave (NENYA-343–367) shipped complete in v0.21.0:

- **Module A — Egress Surface Coverage**: streamed tool-call argument assembler + ExfilGuard/canary enforcement, `/v1/responses` security pipeline, non-chat content policy, tool-capability egress policy, optional DNS check
- **Module B — Redaction Hardening**: evasion corpus, JSON-aware argument redaction, confusable/hidden-text matching, literal-value lists via secret references, invisible-text guard, regional PII packs
- **Module C — Reversible Pseudonyms**: declared-term pseudonyms, restore in streamed tool-call arguments, identity layer, identifier-stem cloaking (Go/Python/JS-TS/Java)
- **Module D — Verification & Policy**: dispatch verification, tamper-evident audit log, pipeline preview endpoint, request-frame policy, package-hallucination advisory, STRIDE/LINDDUN threat model

## Gateway Hardening ✅ *Shipped in v0.22.0*

The hardening wave shipped complete in v0.22.0 (2026-12-13):

- **Credential lifecycle**: RFC 8693 token exchange for short-lived provider credentials (pre-rotation refresh, reload reconciliation), upstream MCP OAuth wired onto the transports (single-flight refresh, grant-slot re-claim, `needs_auth` surfacing)
- **Streaming resilience**: cross-target stream continuation, client-facing SSE keepalive, MCP stale-catalog resilience, HTTP/2 liveness + idle-connection pool floor, mid-stream structured error semantics
- **Client surface**: `POST /v1/messages/count_tokens`, failover attribution headers, per-identity output ceilings
- **Honesty & hygiene**: refusal taxonomy (policy refusals never charge provider health), summary validation, hot-path hygiene batch, the `decode_failed` metric rename, gates run uncached

## Non-Goals

These features are explicitly out of scope for Nenya's single-user, local-first design:

- **Multi-tenancy** — Designed for single-user, local deployment
- **Per-key budgets** — No multi-user isolation needed
- **Cluster mode** — Single-node by design
- **Admin UI** — Admin APIs provided; UI is a separate project
- **Semantic search** — Not relevant for gateway use case
- **Workflow engine** — Agents serve a similar purpose

## Implementation Principles

- **Zero-dependency**: All features maintain Go stdlib-only policy
- **Backward compatibility**: All new features preserve existing streaming behavior
- **Security**: Admin APIs require `client_token` auth
- **Testing**: Each feature includes unit, integration, and fuzz tests

## See Also

- [[Home]] — Project overview and features
- [[Architecture]] — Current architecture
- [[Providers]] — Provider reference