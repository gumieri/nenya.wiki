# Research: Prefix-Cache-Aware Routing — State of the Art vs Nenya's Shipped Design

*NENYA-202 research spike (2026-10-27). Read-only study; no code changed. Anchors: vllm-project/production-stack `router/` (read from `main`), llm-d precise prefix-cache routing docs, and the 2025–2026 server-side agentic-cache literature. Question asked: **does the state of the art say anything that should change the cache-economics machinery nenya already shipped** (`cache_aware` dispatch, NENYA-190 warm-cache tie-break, NENYA-185 auto-anchoring, sticky session pinning)?*

---

## TL;DR — the four answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Prefix-tracking v2 (chunk-trie residency model)? | **No-go.** Structurally impossible to do precisely for SaaS providers (no residency events), and the approximate trie's core assumption (no eviction) is exactly what real providers violate. The observation-based hit-ratio tracker is self-correcting; a residency model is not. |
| 2 | Replace NENYA-190's fixed ±5% jitter with a β-weighted score? | **Keep the mechanism** — it already implements RFC #59's "affinity as a weight boost, not strict selection." Make the **band tunable** and add a **token floor** (the `kv_aware_threshold` lesson). β-weighting per-request is a different problem shape (homogeneous replicas) that doesn't transfer. |
| 3 | Should pins survive cooldown for cache-rich sessions? | **No — they currently don't, and that's the real finding.** `promoteToFirstActive` *migrates* the pin to the fallback target while the pinned one cools, converting a 60 s cooldown into a full prefix re-ingest *and* abandoning the warm target after recovery. The literature's "TTL pinning priced by reload cost" maps exactly onto a pin-hold-through-transient-cooldown candidate for `cache_aware` agents. |
| 4 | Cache-routing v2? | **No-go as a v2.** Go for a small *cache-economics polish* issue: tunable band, token floor, TTL-aware warmth window. |

---

## 1. What the state of the art actually does

### 1.1 production-stack (vLLM) — six routing logics, one file

Read from `src/vllm_router/routers/routing_logic.py` (`main`, 2026-10):

- **`session`** — consistent-hash ring on a session id (uhashring); no session id → least-QPS. This is nenya's sticky pinning in its purest form.
- **`prefixaware`** — a **hash trie** (`HashTrie`) mapping prompt prefixes → endpoints. The docstring is honest: *"we assume that there is no eviction of prefix cache."* Requests below `prefix_min_match_length` go least-in-flight with a random tiebreak **but still seed the trie** (issue #990), so a later turn can pin. There is no eviction model at all.
- **`kvaware`** — *precise* residency: an LMCache controller lookup (`LookupMsg` over the KV-cache event bus) returns which instance holds the longest cached prefix; below a 2000-token threshold it falls back to session-hash/QPS.
- **`loadaware`** (the post-RFC-#59 design) — subclasses kvaware and replaces only the selection step:
  ```
  score(i) = min(matched_tokens(i), prompt_tokens)/prompt_tokens − β · (load(i) − mean)/max(1, mean)
  ```
  `DEFAULT_LOADAWARE_BETA = 1.0` — documented as *"an endpoint sitting 100% above fleet-average load is docked one full cache hit's worth of preference"*, chosen because **both terms are dimensionless**, making 1.0 a defensible default rather than a per-cluster calibration. Tunable live via `LOADAWARE_BETA`. Load = in-flight prefill+decode from the *event-driven* request stats (the scraped engine stats are explicitly distrusted as lagged). Guards: `min()` against chunk-boundary over-matching, deterministic lexicographic tiebreak, fallback to session-hash/QPS whenever the controller knows nothing.
- **`disaggregated_prefill`**, **`priority`** — out of scope for nenya (server-internal placement).

The RFC #59 critique that produced `loadaware`: strict prefix affinity hot-spots one replica while peers idle — *"affinity should be a weight boost on the load balancer, not a strict selection."*

### 1.2 llm-d — precise residency as a well-lit path

Pods publish **KV-cache events over ZMQ** (`--kv-events-config`, one socket per pod, 10k-event replay buffer); every router replica subscribes to every pod and maintains a **block-hash index of resident KV blocks** (vLLM block hashes, the rolling-hash chaining `hash(h(i−1), chunk_i)` that RFC #59 sketched). The EPP plugin chain then:

1. `precise-prefix-cache-producer` — looks the request's block hashes up in the index;
2. `prefix-cache-affinity-filter` — keeps each prefix group on cache-warm endpoints, **gated by a calibrated `peakPrefillThroughput`** (affinity is dropped when prefill is cheap relative to capacity);
3. `token-load-scorer` — least token-loaded among the survivors.

Numbers claimed: up to 57× TTFT improvement on hits, 87% hit rate / 88% faster TTFT (Red Hat write-up), 75–80% hit rates at Snap. An **estimation mode** (predict residency from routing history, no engine support) exists but is explicitly the lower-accuracy fallback; Alibaba's ACK GIE ships the same two-mode split.

**The structural fact for nenya:** precise mode requires the serving engine to emit KV events. SaaS providers (Anthropic, DeepSeek, OpenAI, OpenRouter) never will. Nenya's ceiling is therefore *estimation mode* — forever.

### 1.3 The agentic-cache literature — eviction is the enemy, not routing

- **Turn-boundary loss dominates** (Copilot telemetry, Liu et al.: 13.5M sessions, 760M calls/week): the prefix cache serves most of the prompt *within* a turn but loses much of it *at the turn boundary* — when the user is reading, thinking, or away. Median call: 68K prompt tokens in, 247 out; 87% of calls are agent-initiated.
- **Workload-agnostic LRU collapses under concurrency** (Yuan et al. 2026, *Agentic AI Workload Characteristics*): Qwen3.6-27B on Terminal-Bench 2.0 — concurrency 15 → **98.85%** prefix-cache hit rate; concurrency 25 (thrashing) → **19.21%**, throughput 30 → 10 tok/s/request, prefill time explodes.
- **The fixes are server-side retention policies**: priority-aware eviction protecting shared system-prompt prefixes and tool-output prefill (restores ≈90% in replay); eviction by predicted steps-to-execution; **TTL pinning across tool calls priced by reload cost and queueing delay** (Li et al. 2025); program pause/restore across nodes (ThunderAgent).
- Gateway-relevant corollary (AgentSysBench): in agentic stacks, tools and sandboxes dominate latency in half the applications — the *gateway's* pause exposure is the MCP multi-turn loop, where the session idles on tool execution between dispatches.

**Every one of those fixes lives inside the serving system.** A gateway cannot pin another operator's KV cache; it can only avoid *needlessly switching* targets and avoid *needlessly rewriting* prefixes — which is what `cache_aware` and NENYA-185 already do.

## 2. The four questions, answered for nenya

### Q1 — Should `CacheStateTracker` v2 inherit the chunk-trie residency model?

**No.** Three independent reasons:

1. **The signal doesn't exist.** Precise tracking needs KV events; SaaS providers emit only `usage` payloads (cached-token counts per request). That is llm-d's *estimation mode* — which llm-d itself classifies as the low-accuracy fallback.
2. **The approximate trie's failure mode is fatal here.** production-stack's trie assumes no eviction. Real providers LRU-evict under concurrency (98.85% → 19.21% at the thrash point) and age prefixes at turn boundaries. A tracker whose residency model only ever grows would assert warmth that no longer exists — **strictly worse** than nenya's current design, where every request's `usage` payload *re-observes* actual cached tokens and the hit ratio self-corrects within one turn.
3. **The cost asymmetry already has a cheaper fix.** The trie's real value is knowing the *cold-switch price* (how many tokens re-ingest if you switch). Nenya can approximate that from data it already records: `cache_creation_tokens` (the miss-side volume) per (model, provider). If a cold-switch cost estimate is ever wanted, export that — no trie required.

**Verdict: no-go on residency tracking.** The hit-ratio + last-hit tracker is the right design for an observer that cannot see evictions.

### Q2 — Is NENYA-190's fixed ±5% jitter right, or should it be β-weighted?

**Keep the mechanism; make the band tunable and add a token floor.**

NENYA-190 already implements the RFC #59 principle: warmth never *overrides* latency (never a strict selection), it only breaks **near-ties** within the ±5% latency band. The β design is not an alternative to that — it is the same tradeoff in a different problem shape: per-request scoring over *homogeneous replicas* where cache benefit and load are both per-request dimensionless quantities and load is a first-class routing target. Nenya routes *heterogeneous providers* where load is one signal among price/quota/health, and the decision is per-*conversation* (the cold-switch cost amortizes over turns), not per-request. Importing β would couple the reorder to in-flight request counts that mean different things across providers with different concurrency plans.

What *does* transfer:

- **The band is a β in disguise.** The ±5% band width decides how much latency difference warmth is worth — exactly the role β plays in `score = benefit − β·load`. production-stack's default rationale ("both terms dimensionless → 1.0 defensible") suggests nenya's default of 5% is fine, but a deployment with expensive tokens and cheap latency headroom may want 15%; a latency-SLO-bound one may want 2%. **Make it configurable** (`context.auto_reorder_warm_cache_band_pct`, default 5) rather than changing the mechanism.
- **The token floor** (`kv_aware_threshold = 2000`): don't chase affinity for matches too small to matter. The warm-cache tie-break is worthless for a 500-token one-shot prompt (nothing to re-ingest) and most valuable for a 100K-token conversation. Gate the tie-break on the request's token estimate (already computed pre-dispatch) — e.g. apply only above a configurable floor (suggest 8K default). This also removes the tie-break from the one-shot path where NENYA-185 deliberately stands down.

### Q3 — Should pins survive cooldown for cache-rich sessions?

**The pause half is already right; the cooldown half is where nenya loses caches — by design, and worth revisiting.**

- *Pause survival is already solved.* Session pins are **idle-TTL** (`sticky_session_ttl_seconds`, default 1h idle, refreshed per request) — an MCP tool loop pausing 40–60% of wall-clock time does not age the pin at all. The dominant loss point in the literature (turn-boundary loss while the user reads/thinks) is already covered, and the idle-TTL design is exactly the "TTL pinning across tool calls" shape the papers advocate. Same for account drift: `promoteOnFrontDrift` re-pins only the *account* when a sibling account served — the provider (and its warm prefix) stays pinned.
- *Cooldown is where it breaks — the pin migrates.* When the pinned provider/model is cooling (or otherwise filtered), `promoteToFirstActive` **promotes the pin to the first active target**: the session's affinity deliberately follows the traffic. The consequences for a cache-rich session are worse than one cold turn: (1) the fallback turn re-ingests the whole prefix on the new target at first-turn rates; (2) the pin now names the cold target, so when the original recovers the session does **not** snap back — it stays on the alternative until that one fails or the pin expires. A 60 s `cooldown_seconds` bench therefore converts into a permanent (TTL-length) migration away from the warm target. This is the sharpest finding of the spike: the cost is documented in the reordering work (NENYA-190's "cold-switch re-ingests at first-turn rates") but the pin-migration path bypasses the tie-break that was built to prevent it.
- *What the literature says:* retention policies are server-side (the provider owns the KV cache), but Li et al.'s **TTL pinning across pauses, priced by reload cost** is precisely a *routing-layer* policy — hold the affinity through the pause, priced against what re-ingest would cost. Nenya has all the inputs: it knows the pinned target's remaining cooldown, the conversation's token volume (the re-ingest price), and whether the provider is cache-aware (`cache_aware` resolution).
- *Candidate (the spike's one behavioral proposal):* **pin-hold through transient cooldown for cache-aware agents.** While the pinned target's unavailability is a cooldown-class bench (not exhaustion/removal), keep the pin, ride the fallback for the turn (reorder only moves *active* targets, so correctness is unchanged), and let the session snap back on recovery. Gate: `cache_aware`-resolved providers only (the re-ingest price is the point), and the existing idle-TTL still bounds the hold. Without it, operators serving agentic workloads on sticky+deepseek/anthropic chains pay a full prefix re-ingest per transient provider hiccup, twice: once on the detour, once in lost warmth afterward.

### Q4 — Go/no-go for a "cache-routing v2"?

**No-go on a v2; go on three concrete, small follow-ups.** Nothing in the state of the art says the shipped architecture (observe hit ratios → break latency ties → pin sessions → skip history rewrites → anchor breakpoints) is wrong; the literature independently validates each piece (affinity-as-boost ≡ NENYA-190; idle-TTL pins ≡ session strategy; skip-rewrites-while-fitting ≡ `cache_aware`). The deltas worth taking:

1. **Pin-hold through transient cooldown** for `cache_aware` agents (Q3 — the one behavioral change; converts the literature's priced-TTL-pinning into nenya's routing layer).
2. **Tunable warm-cache band** (`context.auto_reorder_warm_cache_band_pct`, default unchanged at 5) — the band is a β in disguise; let operators price it.
3. **Token floor for the tie-break** (suggest 8K default, tunable) — production-stack's `kv_aware_threshold` lesson: don't chase affinity for prompts too small to re-ingest.
4. *Optional, observability-only:* export per-(model,provider) `cache_creation_tokens` in `/statsz` `cache_state` so operators can see cold-switch cost directly; and a provider-TTL-aware warmth window (5m/1h/unknown → 10 min default) so a paused 1h-TTL session isn't misread as cold.

## 3. Code verification (nenya side, read 2026-10-27)

- `internal/infra/cache_state.go`: `CacheWarmRatio = 0.5`, `CacheWarmMaxAge = 10 * time.Minute` (flat constants; `Warm` = ratio ≥ threshold AND last hit within max age) — feeds the NENYA-190 tie-break and `/statsz` `cache_state`.
- `internal/proxy/chat.go` (`applyStickyRouting`): pin reorders the chain when present; `promoteOnFrontDrift` re-pins only the *account* on same-provider drift (provider affinity survives); **`promoteToFirstActive` promotes the pin to the first active target when the pinned provider/model is cooling, filtered, or removed** — the migration finding of Q3.

## 4. Sources

- vllm-project/production-stack, `src/vllm_router/routers/routing_logic.py` (`main`, read 2026-10-27): `LoadAwareRouter` (β design, `DEFAULT_LOADAWARE_BETA = 1.0`, dimensionless-terms rationale), `PrefixAwareRouter` (HashTrie, no-eviction assumption, #990 sub-threshold seeding), `KvawareRouter` (LMCache precise lookup, 2000-token threshold), `SessionRouter` (hash ring).
- vllm-project/production-stack RFC #59 — the "weight boost, not strict selection" critique.
- llm-d: *Enable Precise Prefix-Cache Aware Routing* (ZMQ KV events, block-hash index, producer → affinity filter gated by `peakPrefillThroughput` → token-load scorer); *KV-Cache Wins You Can See* (57× TTFT); Red Hat Developer, *Master KV cache aware routing with llm-d* (87% hit / 88% TTFT); Google Cloud, *llm-d 1.0* (Snap: 75–80% hit rates).
- Yuan, Kundu, Talati et al., *Agentic AI Workload Characteristics* (arXiv 2605.26297): concurrency 15 → 98.85% hit vs 25 → 19.21% (thrash), decode-dominated when cached.
- Copilot telemetry characterization (Liu et al., via the *A Hit Rate Is a Retention Policy* survey): turn-boundary cache loss; 68K-token median prompts; 87% agent-initiated calls.
- Li et al. 2025 (TTL pinning across tool calls priced by reload cost), Pan et al. 2025 (steps-to-execution eviction), Biswas et al. 2026 (priority-aware eviction ≈90%), Kang et al. 2026 / ThunderAgent (program pause/restore) — all server-side retention policies, per the same survey.
- AgentSysBench (Aug 2026): tools/environments dominate latency in 5 of 10 agentic apps — the gateway's pause exposure is the tool loop.

## See also

- [[Caching]] — the shipped cache-economics design (policy-scoped keys, `cache_aware`, NENYA-185, warmth tracker)
- [[Architecture]] — NENYA-190 tie-break, sticky session routing
- [[Routing]] — agent strategies (`sticky`, `sticky_provider`)
