# Nenya AI Gateway

A lightweight, zero-dependency AI API Gateway written in Go. Nenya sits between your AI coding clients and upstream LLM providers, adding secret redaction, context management, agent routing, and MCP tool integration — all with transparent SSE streaming. Security-hardened: non-root execution, mlock for secrets, seccomp + no-new-privileges.

**Compatible with any provider that implements the OpenAI or Anthropic Chat Completions API.** For 23 providers we ship built-in adapters with specialized handling.

![go-version](https://img.shields.io/badge/Go-1.26-00ADD8?logo=golang&logoColor=white) ![License](https:[REDACTED]=apache&logoColor=white) ![zero-deps](https://img.shields.io/badge/Dependencies-0-2EA043?logo=golang&logoColor=white)

**Current release: [v0.22.0](https://github.com/gumieri/nenya/releases/tag/v0.22.0)** (2026-12-13) — **the gateway-hardening release**: exchanged/short-lived provider credentials (RFC 8693 token exchange with pre-rotation proactive refresh); upstream MCP OAuth wired onto the transports (single-flight refresh, grant-slot re-claim, `needs_auth` surfacing); per-identity output ceilings; `POST /v1/messages/count_tokens` (the gateway's own calibrated estimate — no upstream call); failover attribution headers (`X-Nenya-Attempted-Failovers` / `X-Nenya-Failover-Reason`); client-facing SSE keepalive before the first token; MCP stale-catalog resilience (last-known tools served through outages); live identity strip + identity-in-prompt hygiene screen; cross-target stream continuation; cache-stable tool declarations; 1h cache-write pricing; gzip request bodies; HTTP/2 liveness + idle-connection pool floor; and a metric-honesty rename (decode-budget backpressure 503s now record `reason="decode_failed"` — migrate external alerts). Everything is opt-in/default-off unless noted. The prior **v0.21.0** (2026-12-02) was the privacy-wave release: reversible declared-term **pseudonyms** with an identity layer and restore in streamed tool-call arguments; **identifier-stem cloaking** for Go, Python, JavaScript/TypeScript, and Java code; the streamed **tool-call argument assembler** with ExfilGuard/canary enforcement; the **`/v1/responses` security pipeline**; regional PII packs; a **dispatch verification** pass; a tamper-evident redaction audit log (`nenya audit-verify`); and the STRIDE + LINDDUN **threat model** (`docs/THREAT_MODEL.md`).

## How Nenya handles the requests

```mermaid
flowchart TD
    CLIENT["Client<br/>Cursor / OpenCode / Aider / etc.<br/>POST /v1/chat/completions · /v1/messages<br/>Bearer token"]

    subgraph GW["Nenya Gateway"]
        direction TB
        AUTH["Auth + RBAC"]
        RESOLVE["Parse body · resolve agent + targets<br/>strategy: fallback · round-robin · sticky"]
        CACHE{"Response cache"}
        MCPINJ["MCP auto-search + tool injection"]
    end

    CHAIN["Interceptor chain<br/>redact → spotlight → injection → entropy → TF-IDF → bouncer<br/><i>security stages fail closed; token-saving fail open</i>"]
    TRIM["Token budget trim (hard limit)"]

    subgraph LOOP["Dispatch loop — per target"]
        direction TB
        GUARDS["Circuit breaker · rate limits · cost guard"]
        MODES["A standard forward<br/>B MCP multi-turn tool loop<br/>C context-limit retry"]
    end

    UPSTREAM["Upstream LLM providers<br/>23 built-in adapters"]

    subgraph SSE["SSE pipeline"]
        direction TB
        PROBE["Stream-head probe (pre-header)<br/>empty / early-error failover"]
        XFORM["Adapter transforms · format conversion"]
        WATCH["Stall watchdog · stream continuation"]
        ACCT["Usage accounting · cache capture · MCP auto-save"]
    end

    OUT["Client receives transparent SSE"]

    CLIENT --> AUTH --> RESOLVE --> CACHE
    CACHE -- "HIT → replay" --> OUT
    CACHE -- "miss" --> MCPINJ --> CHAIN --> TRIM --> GUARDS --> MODES --> UPSTREAM
    UPSTREAM --> PROBE --> XFORM --> WATCH --> ACCT --> OUT
    PROBE -. "failover → next target" .-> GUARDS

    classDef io fill:#e8ebf0,stroke:#57606a,color:#1f2328
    classDef gw fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef pipe fill:#fff8c5,stroke:#9a6700,color:#1f2328
    classDef sse fill:#dafbe1,stroke:#1a7f37,color:#1f2328

    class CLIENT,OUT io
    class GW,LOOP gw
    class CHAIN,TRIM pipe
    class SSE sse
```

Flow notes:
- `/v1/*` endpoints require client bearer auth; `/healthz`, `/statsz`, `/metrics` do not.
- Pipeline failures degrade gracefully and forward the request instead of returning a 500.
- MCP-enabled agents can run local/remote tools without exposing MCP complexity to the client.
- Sticky strategy pins a session (agent + system prompt + first user message) to one provider/model, keeping provider-side prefix caches warm across turns.
- Upstream streams are probed before headers commit: empty streams or early SSE errors fail over to the next target, and interrupted streams are auto-resumed via stream continuation.

## Features

### Routing & Agents
- **Config-driven provider registry** — add providers via JSON, zero code changes
- **23 built-in providers** with specialized adapters for wire format differences
- **Dynamic model discovery** — fetches live model catalogs from providers at startup and on reload
- **Model registry** — reference models by string shorthand with automatic provider/context resolution
- **Multi-provider model resolution** — when a model exists in multiple providers, all are added to the agent's fallback chain
- **Three-tier model resolution** — config overrides > discovered models > static registry
- **Per-model wire format** — models from multi-format gateways (OpenCode Zen) auto-convert between OpenAI, Anthropic, and Gemini wire formats
- **Agent fallback chains** — round-robin or sequential with circuit breaker and automatic failover
- **Latency-aware routing** — auto-reorder targets by historical median response time with ±5% jitter to prevent thundering herd
- **Cache-state-aware reorder tie-break** (NENYA-190) — latency near-ties prefer the target whose prompt cache is observed warm (`context.auto_reorder_prefer_warm_cache`), since a cold-cache switch re-ingests the whole prefix at first-turn rates
- **Per-agent `cache_aware` dispatch** — skip history-wide rewrites on providers that cache prefixes automatically, and opt-in automatic Anthropic breakpoint anchoring (NENYA-185) for clients that send no marks
- **Multi-account provider selection** — LRU-based account pool with per-account credential, error classification, and backoff
- **Exchanged/short-lived provider credentials** (v0.22.0) — RFC 8693 token exchange for providers that hand out short-lived STS tokens: the gateway exchanges at boot, refreshes proactively before rotation, reconciles reloads (a still-configured exchanged credential going credential-less refuses the reload), and refuses the subject fallback in exchange-aware auth injection
- **Per-identity output ceilings** (v0.22.0) — per-API-key output ceilings with an admin-surface permission sweep
- **Billing-aware routing** — per-account spend tracking, quota polling (API/headers), exhaustion filtering, free model scoring bonuses, and per-agent budget limits
- **Per-agent system prompts** — inline or file-based

### Security & Privacy
- **Tier-0 regex secret filter** — always-on redaction of AWS keys, GitHub tokens, passwords, etc.
- **Pluggable Interceptor Chain** — priority-ordered pipeline (regex redaction, spotlighting, injection detection, entropy filtering, TF-IDF relevance scoring, engine summarization); security stages fail closed (503 on fault), token-saving stages fail open
- **Prompt-injection defense** — deterministic detection/sanitization, untrusted-content spotlighting, and an advisory two-tier classifier (see [[Injection Defense]])
- **Output egress control** — ExfilGuard URL policy and canary tripwires on every egress channel
- **3-Tier content pipeline** — pass-through, engine summarization, or TF-IDF relevance-scored truncation
- **Context window compaction** — sliding window summarization with configurable engine
- **Stale tool call pruning** — compact old assistant+tool response pairs to save tokens
- **Thought pruning** — strip reasoning blocks from assistant message history
- **Input validation** — strict body limits, JSON sanitization, header filtering
- **Graceful degradation** — with `bouncer.fail_open=true` (the default), engine and token-saving pipeline failures never block requests; security interceptors fail closed by design (503) so a broken defense cannot silently pass content
- **Role-Based Access Control (RBAC)** — per-API key roles (admin, user, read-only) with agent and endpoint restrictions
- **Bring-your-own-key** (opt-in, `governance.byok`, NENYA-195) — a permitted caller funds its own traffic via a credential header; fail-closed gates, never cached, writes no shared-account state
- **Secure memory** — mlock-protected token storage, read-only sealing, core dump prevention

### Hardening (Deployment Security)
- **Secure memory (default)**: All tokens stored in mlock-protected RAM, sealed read-only after init, core dumps disabled
- **Non-root execution** — runs as UID 65532 with dropped capabilities
- **Memory protection** — `LimitMEMLOCK=infinity` and `LimitCORE=0` in systemd
- **Read-only filesystem** — immutable root + private `/tmp`
- **Seccomp + no-new-privileges** — restricted syscalls, prevents privilege escalation
- **Zero-trust secrets** — loaded via systemd credentials or container mounts, never to disk
- **Socket activation** — seamless restarts with zero dropped connections

### Reliability
- **Zero external dependencies** — Go standard library only
- **Hot reload** — `systemctl reload nenya` for zero-downtime config changes
- **Circuit breaker** — per agent+provider+model with automatic failover, exponential backoff, and semantic error classification
- **Rate limiting** — per upstream host (RPM/TPM) with per-provider overrides
- **Response cache** — in-memory LRU with SHA-256 fingerprinting
- **Context-Limit Auto-Retry** — automatic summarization via engine and retry on upstream context-length errors
- **Client-facing SSE keepalive** (v0.22.0) — `: keepalive` comment frames during upstream silence before the first token (`server.stream_keepalive_interval_seconds`), so idle-timeout intermediaries do not cut slow-thinking requests
- **Failover attribution** (v0.22.0) — `X-Nenya-Attempted-Failovers` / `X-Nenya-Failover-Reason` response headers; exhaustion answers 503 with `targets_failed`/`targets_skipped` (skipped targets stay off the headers)
- **Cross-target stream continuation** (v0.22.0, opt-in) — a cut stream resumes on the next eligible failover candidate with the partial answer prefilled
- **Local Engine Lifecycle** — preload and unload local Ollama models with LRU eviction
- **Graceful shutdown** — 30s grace period for in-flight requests, MCP client cleanup

### MCP Tool Integration
- **Tool discovery** — connect to MCP servers for automatic tool injection
- **Multi-turn execution** — intercept tool calls, execute against MCP servers, forward results
- **Auto-search** — pre-fetch relevant context from MCP servers before forwarding
- **Auto-save** — persist assistant responses to MCP memory servers
- **Upstream OAuth** (v0.22.0) — `mcp_servers.<name>.oauth`: authorization-code flow (discovery, PKCE, dynamic registration) with an AES-256-GCM sealed token store; single-flight refresh out of the request path, `needs_auth` surfaced after a fenced refresh
- **Stale-catalog resilience** (v0.22.0) — a mid-session outage no longer blanks a server's tools: last-known catalogs keep serving (marked `stale` in `/statsz`) and reconnect lazily; a provably-removed endpoint (404/410) fails closed

## Quick Start

### 1. Install

```bash
curl -fsSL https://raw.githubusercontent.com/gumieri/nenya/main/install.sh | sudo sh
```

### 2. Run with Podman

Create minimal config and secrets:

```bash
mkdir -p config secrets
cat > config/config.json << 'EOF'
{
  "server": { "listen_addr": ":8080" },
  "agents": {
    "default": {
      "strategy": "fallback",
      "models": ["gemini-3-flash"]
    }
  }
}
EOF

cat > secrets/provider_keys.json << 'EOF'
{
  "provider_keys": {
    "gemini": "AIza..."
  }
}
EOF

cat > secrets/client.json << 'EOF'
{
  "client_token": "nk-$(openssl rand -hex 32)"
}
EOF
```

Run the container:

```bash
podman run -d \
  --name nenya \
  -p 8080:8080 \
  -v ./config:/etc/nenya:ro \
  -v ./secrets:/run/secrets/nenya:ro \
  -e NENYA_SECRETS_DIR=/run/secrets/nenya \
  --cap-drop=ALL \
  --cap-add=IPC_LOCK \
  --security-opt=no-new-privileges:true \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64M \
  ghcr.io/gumieri/nenya:latest
```

Test it:

```bash
curl -H "Authorization: Bearer $(jq -r '.client_token' secrets/client.json)" \
  http://localhost:8080/healthz
```

### Runtime Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `8080` | Listening port (overrides `server.listen_addr`) |
| `HOST` | — | Optional bind address (e.g. `127.0.0.1`). Only used when combined with `PORT` |
| `NENYA_CONFIG_DIR` | `/etc/nenya/` | Configuration directory path |
| `NENYA_CONFIG_FILE` | — | Single config file path (takes precedence over `NENYA_CONFIG_DIR`) |
| `NENYA_SECRETS_DIR` | — | Secrets directory (overrides `CREDENTIALS_DIRECTORY`) |

## Navigation

### Getting Started
- [[Quick Start]] — Detailed installation and first run
- [[Client Setup]] — Configure OpenCode, Cursor, and other clients
- [[Deployment]] — Bare metal (systemd), container, and Kubernetes guides

### Core Concepts
- [[Configuration]] — Full config reference with examples
- [[Providers]] — All 23 providers, capabilities, and special behaviors
- [[Routing]] — Latency-aware routing and fallback chains
- [[Architecture]] — Package overview, request lifecycle, circuit breaker
- [[MCP Integration]] — Model Context Protocol server integration
- [[Injection Defense]] — Threat model, defense stack, rollout playbook

### Reference
- [[API Endpoints]] — Endpoint reference with auth requirements (includes `/v1/messages` for Anthropic clients)
- [[Passthrough Proxy]] — Raw provider endpoint proxying
- [[Secrets]] — Systemd credentials, env var fallback, container/K8s deployment
- [[Model Discovery]] — Dynamic model catalog fetching
- [[Adapters]] — Provider adapter system
- [[Billing]] — Billing-aware routing and quota tracking
- [[Caching]] — Exact-match and semantic caching
- [[Provider Capabilities]] — Service kinds matrix
- [[Unknown MaxContext]] — Unknown context window behavior

### Operations
- [[Demo]] — Step-by-step testing of all pipeline tiers
- [[Troubleshooting]] — Common issues and solutions
- [[FAQ]] — Frequently asked questions
- [[Security]] — Security policy and vulnerability reporting

### Project
- [[Roadmap]] — Planned features and improvements
- [[Disclaimer]] — Legal disclaimer and usage terms

---

[Nenya on GitHub](https://github.com/gumieri/nenya) | Apache 2.0 License
