# Architecture

## Package Dependency DAG

```
config → infra → discovery → stream → pipeline → resilience → providers → adapter → routing → gateway → proxy → mcp
```

Each layer may only import from layers to its left, preventing circular dependencies.

## Package Overview

| Package | Responsibility |
|---------|---------------|
| `cmd/nenya/` | Entry point, server bootstrap, graceful shutdown |
| `internal/config/` | Config types, JSON loading, model/provider registries, validation |
| `internal/infra/` | Structured logging, Prometheus metrics, rate limiter, usage tracker, latency tracker |
| `internal/discovery/` | Dynamic model catalog discovery, three-tier merge |
| `internal/stream/` | SSE transforming reader, sliding window stream filter |
| `internal/pipeline/` | Client classification, secret redaction, TF-IDF truncation, engine calls with fallback |
| `internal/resilience/` | Circuit breaker, exponential backoff |
| `internal/providers/` | Provider capability specs, per-provider sanitization |
| `internal/adapter/` | Provider adapter pattern: request mutation, auth, error classification |
| `internal/routing/` | Provider resolution, agent fallback chains, latency-aware reordering |
| `internal/mcp/` | MCP client: HTTP+SSE transport, tool discovery and execution |
| `internal/gateway/` | NenyaGateway struct, HTTP client, token counting |
| `internal/proxy/` | HTTP handlers, content pipeline, upstream forwarding, SSE streaming |

## Request Lifecycle

```
Client Request
  │
  ├─ POST /v1/chat/completions
  │   ├─ Auth check (Bearer token)
  │   ├─ Parse JSON body, extract model
  │   ├─ Classify client (IDE detection via User-Agent)
  │   ├─ Resolve agent or provider
  │   ├─ Response cache lookup
  │   ├─ MCP auto-search (if configured)
  │   ├─ MCP tool injection (if configured)
  │   ├─ Content pipeline (best-effort):
  │   │   ├─ Secret redaction + Shannon entropy
  │   │   ├─ Text compaction
  │   │   ├─ Tool call pruning
  │   │   ├─ Thought pruning
  │   │   ├─ Window compaction
  │   │   ├─ 3-tier engine interception
  │   │   └─ JSON minification
  │   ├─ Agent fallback loop with circuit breaker
  │   ├─ SSE stream pipeline
  │   └─ (Optional) MCP auto-save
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

## SSE Streaming Pipeline

Composable `io.Reader` and `io.Writer` wrappers:

| Component | Purpose |
|-----------|---------|
| `stallReader` | Aborts after 120s of no data |
| `SSETransformingReader` | Parses SSE frames, calls `adapter.MutateResponse()`, extracts usage |
| `StreamFilter` | Kills stream if blocked patterns detected |
| `immediateFlushWriter` | Calls Flush() after every Write() |
| `sseTeeWriter` | Captures response bytes for cache |
| `emptyStreamSSE` | Emits SSE error on zero-byte upstream response |

Buffer pooling via `sync.Pool` (32KB buffers) reduces GC pressure.

## Circuit Breaker

Each agent+provider+model combination has an independent circuit breaker with Closed/Open/HalfOpen states. See [[Routing]] for the state machine.

## Graceful Degradation

Nenya is designed to never break the flow between AI coding clients and upstream providers:

- **Best-effort pipeline**: Any pipeline failure logs a warning and forwards the original payload
- **Skip on engine failure**: When Ollama is down, requests proceed without summarization
- **Exhaustive fallback**: Non-retryable errors from one provider still try the next
- **Client disconnect cleanup**: Aborts upstream connection, 5-second goroutine timeout
- **Empty-stream detection**: Zero-byte responses treated as errors (configurable)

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