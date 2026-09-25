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