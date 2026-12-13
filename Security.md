# Security Policy

## Supported Versions

| Version          | Supported |
| ---------------- | --------- |
| Latest on `main` | Yes       |
| Older releases   | No        |

## Reporting a Vulnerability

If you believe you have found a security vulnerability in Nenya, please report it responsibly.

**Do not** open a public GitHub issue for security vulnerabilities.

Instead, please email the maintainer directly:

- **Email**: `rgumieri@gmail.com` with the subject line `[Nenya Security] <brief description>`

Include as much information as possible:

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Any suggested fix (optional)

## What to Expect

1. **Acknowledgment** within 48 hours
2. **Initial assessment** within 5 business days
3. **Resolution timeline** communicated based on severity
4. **CVE assignment** for critical vulnerabilities
5. **Coordinated disclosure** once a fix is released

## Secure Memory Storage

Nenya stores all authentication tokens (client token, provider API keys, API key tokens) in RAM-locked memory to prevent sensitive data from being written to disk:

- **mlock/mmap**: All tokens are allocated using `syscall.Mmap` with `syscall.Mlock`, keeping them in physical RAM and preventing swapping to disk
- **Read-only sealing**: After all tokens are stored, the memory region is locked to read-only via `syscall.Mprotect`. Any accidental write (e.g., buffer overflow, use-after-free) triggers an immediate `SIGSEGV`
- **Core dump prevention**: The systemd service unit sets `LimitCORE=0` to prevent crash-dump exposure. On macOS, core dumps are handled by the system's crash reporter (see platform notes below)
- **Zero-fill on destroy**: Memory is explicitly zeroed before release via `syscall.Munmap`. Sealed memory is temporarily toggled to writable for zeroing, then unmapped. A centralized `util.ZeroBytes()` helper in `internal/util/zero.go` provides a reusable zeroing primitive for other subsystems
- **Constant-time comparison**: Token comparison uses `subtle.ConstantTimeCompare` to prevent timing side-channel attacks
- **No string copies**: Tokens are stored as `[]byte` slices, not Go strings (avoids GC-promoted copies that are hard to erase)

### Secure Memory Default

Starting from version 0.1.0, `secure_memory_required` defaults to `true` in the configuration. If `mlock` is unavailable (e.g., missing `CAP_IPC_LOCK` or `LimitMEMLOCK` ulimit), the gateway fails to start.

To opt out (e.g., for development environments), set `"secure_memory_required": false` in the server config. This logs a warning and falls back to heap storage.

### Provider API Key Protection

Provider API keys are stored in the same mlock-protected memory as the client token. When a request requires authentication, the key is retrieved from secure memory, added to the outgoing HTTP header, and the temporary buffer is left for GC collection. This ensures provider keys never persist as Go strings in the heap.

### Deployment Requirements

For secure memory to work properly, the process needs:

- **Linux**: `CAP_IPC_LOCK` capability or `LimitMEMLOCK=infinity` in systemd (see below)
- **macOS**: Default soft limit is 512KB per process. For typical token counts, run `ulimit -l unlimited` before starting, or use `"secure_memory_required": false` to opt out

Configure systemd with:

```ini
[Service]
LimitMEMLOCK=infinity
LimitCORE=0
```

Without `LimitMEMLOCK=infinity` (Linux) or sufficient mlock limit (macOS), `mlock` will fail and the gateway reports `ErrMLockFailure`. Without `LimitCORE=0`, a crash could dump locked memory to a core file on disk.

See `deploy/nenya.service` for a complete hardened unit file.

### macOS mlock Limits (512KB)

On macOS, the default `RLIMIT_MEMLOCK` soft limit is 512KB per process for non-root users. If your token storage needs exceed this, you have two options:

1. **Increase the limit** (recommended for development):

   ```bash
   ulimit -l unlimited  # or a higher value like 8192 (8MB)
   ```

2. **Disable secure memory** (for testing only):
   ```json
   {
     "server": {
       "secure_memory_required": false
     }
   }
   ```

On Linux with systemd, `LimitMEMLOCK=infinity` in the service unit automatically grants the required capability.

### Platform Behavior

| Platform | mlock unavailable                        | Gateway behavior                                                                                   |
| -------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Linux    | Missing `CAP_IPC_LOCK` or `LimitMEMLOCK` | **Fails to start** with error, log points to `docs/SECURITY.md`                                    |
| macOS    | Default 512KB limit exceeded             | **Fails to start** with error, log points to `docs/SECURITY.md` and suggests `ulimit -l unlimited` |

Set `"secure_memory_required": false` to opt out (development only).

## Auth Metrics

The gateway exposes Prometheus counters for authentication events:

| Metric                     | Labels                                                                        | Description                    |
| -------------------------- | ----------------------------------------------------------------------------- | ------------------------------ |
| `nenya_auth_success_total` | `type` (client_token, api_key), `key` (name)                                  | Successful authentications     |
| `nenya_auth_failure_total` | `type` (missing_header, client_token_mismatch, api_key_mismatch)              | Failed authentication attempts |
| `nenya_auth_denials_total` | `key_name` (the authenticated key's name, or `redacted`), `reason` (`agent`, `endpoint`, `disabled`, `expired`, `invalid_expiry`, `missing_model`, `invalid_key`, `rate_limited`, `decode_failed`, `admin_required`, `key_budget`, `provider_budget`, `payload_too_large`, `invalid_body`, `byok`) | RBAC authorization denials — vocabulary completed in v0.22.0 |

**Migration (v0.22.0):** the decode-budget backpressure 503 now records `reason="decode_failed"` instead of the previously odd `rate_limited` — a decompression-budget refusal is not a rate limit; genuine per-key RPM denials keep `rate_limited`. The shipped Grafana dashboard groups denials by `reason` and needs no change; external dashboards or alerts hardcoded to the old value must switch to `decode_failed`.

## Telemetry Endpoints

`/statsz` and `/metrics` require authentication (any role — `read-only` suffices for monitoring scrapers) and `/statsz` reports per-key usage keyed by key name, so they must not be exposed unauthenticated (NENYA-131). The default listen address is loopback (`127.0.0.1:8080`) for the same reason. Operators who need the legacy behavior (e.g. a scraping daemon on a loopback-only listener) can set `server.telemetry_unauthenticated: true` — in that mode `/statsz` omits the per-key section entirely and auth metrics replace `key_name` label values with `redacted`, so key names never leave the process (a startup warning fires if the flag is combined with a non-loopback listener). `/healthz` is always unauthenticated by design.

## Outbound Transport Policy (NENYA-137)

Every outbound HTTP transport (provider dispatches, model discovery, billing quota fetches, MCP connections, local Ollama) carries an explicit TLS 1.2 floor. `providers.<name>.ca_bundle` / `network.ca_bundle` append a private CA to the system roots — private CAs grant trust without disabling system trust. `providers.<name>.proxy_url` / `network.proxy_url` route dispatches through an http/https/socks5/socks5h egress proxy; when unset, the standard `HTTPS_PROXY`/`NO_PROXY` environment variables apply. CA paths and proxy schemes are validated at startup and the startup gate fails on an invalid policy.

## Rate Limiting

Authentication attempts are rate-limited per client IP to prevent brute-force attacks. The rate limiter is shared with the token-per-minute governor in `governance.ratelimit_max_rpm`.

## Privacy Wave (v0.21.0)

The v0.21.0 release shipped the four-module privacy wave (NENYA-343–367) — all opt-in, default-off:

- **Reversible pseudonyms (Module C)**: declared terms (company/person/domain/identifier/custom) become deterministic salt-scoped pseudonyms in request text and restore on response text and streamed tool-call arguments — the model never sees real values, the conversation stays coherent, and nothing persists (the mapping is derived from salt+terms). An identity layer derives separator/domain/name-token aliases. `governance.pseudonym` in [[Configuration]].
- **Identifier-stem cloaking (Module C, NENYA-360/361)**: project-specific identifier stems inside Go/Python/JS-TS/Java code surfaces are replaced with shape-preserving deterministic cloaks — the model reads your source carrying none of its names, and its replies restore. `governance.pseudonym.code.languages`.
- **Redaction hardening (Module B)**: JSON-aware redaction inside tool-call arguments, confusable/hidden-text candidate matching, literal-value lists via secret references, an outbound invisible-text guard, and regional PII preset packs (Aadhaar / China resident ID / Japan My Number — checksum-gated).
- **Egress coverage (Module A)**: the streamed tool-call argument assembler with ExfilGuard/canary enforcement, the `/v1/responses` security pipeline, content policy for non-chat endpoints, tool-capability egress policy, and an optional DNS-reachability check.
- **Verification (Module D)**: dispatch verification (a final scan of the marshaled upstream body), a tamper-evident redaction audit log (`nenya audit-verify`), an admin-only pipeline preview endpoint, a request-frame field policy, a package-hallucination advisory, and the STRIDE + LINDDUN threat model (`docs/THREAT_MODEL.md` in the repo).

## Hardening Wave (v0.22.0)

The v0.22.0 release shipped the gateway-hardening wave (Gateway Hardening II) — opt-in/default-off unless noted:

- **Identity defenses**: a live identity strip on streaming surfaces (cross-round span bookkeeping) and an identity-in-prompt hygiene screen (session-identity disclosure, rune-safe holdback), with `identity_screen` spotlight rows.
- **Per-surface ExfilGuard hold-back (NENYA-427)**: a withheld reasoning tail held back in the exfil channel can never reach the answer channel — per-surface flush attribution and per-key window isolation.
- **Mid-stream failure semantics (NENYA-406/407/434)**: mid-stream in-band terminals carry structured `error_kind`; live upstream mid-stream error frames forward as structured retryable terminals; the gateway error `error_kind` is hoisted to the top level and `ErrTooLong` blames `provider_error`.
- **Refusal taxonomy (5 rounds)**: policy refusals never charge provider health — sticky carve-out, phrase gap, embedded-200 guard, head-error probe-slot release, failover on the wired sites, empty-body fail reason.
- **Summary validation (default ON)**: locally generated summaries are structurally validated before replacing history — see [[Configuration]] `governance.summary_validation`.
- **Canary marker fix**: the emitted tripwire marker no longer doubles its prefix.
- **Metric honesty**: decode-budget backpressure 503s record `decode_failed` (see Auth Metrics above).

## Security Architecture

### Deployment Hardening

- **Non-root execution**: Runs as UID 65532 with dropped capabilities
- **Memory protection**: `IPC_LOCK` for mlock; prevents secrets from swapping
- **Read-only filesystem**: Immutable root + private `/tmp`
- **Seccomp + no-new-privileges**: Restricted syscalls, prevents privilege escalation
- **Socket activation**: Seamless restarts with zero dropped connections

### Pipeline Security

- **Tier-0 regex filter**: Always-on redaction of AWS keys, GitHub tokens, passwords, etc.
- **Body limits**: `MaxBytesReader` prevents memory exhaustion
- **Header sanitization**: Hop-by-hop headers stripped before proxying

### Role-Based Access Control (RBAC)

Nenya enforces per-API key access controls via RBAC. API keys defined in `secrets.json` under `api_keys` support:

**Roles:**

- `admin` — Unrestricted access to all agents and endpoints (bypasses RBAC checks)
- `user` — Access to configured agents and all non-admin endpoints
- `read-only` — Read-only access: GET requests only (e.g., `/v1/models`, `/healthz`, `/statsz`, `/metrics`)

**Agent Scoping:**

- `allowed_agents` list restricts which agents the key can access
- Empty list grants access to all agents (backward compatible)
- Admin keys bypass agent restrictions

**Endpoint Restrictions:**

- `allowed_endpoints` list allows fine-grained HTTP method + path allowlisting (e.g., `GET /v1/models`, `POST /v1/chat/completions`)
- Overrides default role-based permissions when set
- Empty list uses role-based default permissions
- Admin keys bypass endpoint restrictions

**Example:**

```json
{
  "api_keys": {
    "dev-user": {
      "name": "dev-user",
      "token": "nk-...",
      "roles": ["user"],
      "allowed_agents": ["build", "plan"],
      "allowed_endpoints": ["GET /v1/models", "POST /v1/chat/completions"],
      "expires_at": "2026-12-31T23:59:59Z",
      "enabled": true
    }
  }
}
```

**Metrics:** `nenya_auth_denials_total` with reason label.

See [[Secrets]] for configuration examples.

### Bring-Your-Own-Key (BYOK, NENYA-195)

Nenya can serve a request with the **caller's own upstream credential** instead of a shared provider key. Off by default, gated at four independent fail-closed points — any failure is closed, never a silent fallback to the shared key:

1. **Global switch** — `governance.byok.enabled` (default `false`).
2. **Key permission** — the presented API key must hold the `byok` permission: admin implicitly; `user`/`read-only` via `permissions.byok: true`. Without it: `403`, not dispatched.
3. **Provider opt-in** — only providers declaring `providers.<name>.allow_byok: true` accept a caller credential; the target list narrows to them, and none left is `422 unsupported_combination`.
4. **Header-only delivery** — the credential rides `governance.byok.header` (default `X-Nenya-Upstream-Key`, validated canonical, `Authorization` rejected). Query parameters are never read; a malformed value is `400` — never replaced by the shared key.

**Isolation guarantees** — a BYOK request is treated as not having used a shared account at all: **never cached** (no lookup, no store — a caller-funded response must not be replayed to another caller); **never charged to shared state** (the shared account's breaker/cooldown writes, success records, session pin, billing/spend, quota marks, provider daily budget, and the breaker gate all stand down — a caller's failures cannot cool a shared account, its spend cannot exhaust its budget); **no part in session affinity** (the pin is neither read nor written). Documented exceptions: the shared account selector still runs for routing order (nothing charged), and the session-identity affinity store updates as for any request. **Never logged by value** — the credential appears in no log line or metric label; the audit surface is `nenya_byok_requests_total{provider}` plus one Info line naming the provider and key name only.

## Advisory Judgment Layer and Egress Screen

Nenya's deterministic output controls (ExfilGuard URL policy, canary tripwire,
inbound entropy redaction) are exact and cheap, but a model can exfiltrate
through **encoded or paraphrased** content that no deterministic rule catches.
The advisory judgment layer adds a bounded LLM adjudication for output that has
**already tripped a deterministic egress signal** — it never scans the general
response, only the flagged surface:

- **Threat model.** Deterministic signals are high-recall/low-precision: a
  flagged markdown link, a canary echo, a redaction event, or suspicious MCP
  tool arguments may be benign or a real exfil attempt. The `egress_screen`
  judgment adjudicates the flagged content at the **buffered-response** and
  **MCP tool-args** checkpoints only; streaming deltas and the MCP buffered
  replay are not screened (placement rule).
- **Strengthen-only semantics.** A judgment verdict can only **strengthen** the
  outcome: under `action: "strict"` an `exfil` verdict raises a structured
  `exfil_detected` block (the request is refused); under the default `log`
  action it is recorded as `nenya_exfil_detections_total{reason="llm_screen"}`
  alongside the deterministic detection. A non-verdict (engine failure, timeout,
  budget exhaustion, malformed reply, truncated excerpt) leaves the
  deterministic decision unchanged. The advisory layer can never clear a
  deterministic block or weaken a tier-1 verdict.
- **Budget caps.** Each adjudication is bounded by `max_bytes` (excerpt cap),
  `timeout_seconds` (total chain bound), and a **per-request budget** so a
  request with many flagged surfaces produces at most one judgment call. The
  judgment traffic is an egress event in its own right, so the excerpt is
  size-capped before it leaves the gateway.

All of this rests on the same engine-agnostic contract design as the rest of
the layer (see [ARCHITECTURE.md](ARCHITECTURE.md#advisory-judgment-layer) and
[CONFIGURATION.md](CONFIGURATION.md#governance)).

## Scope

Security vulnerabilities include but are not limited to:

- Authentication/authorization bypasses
- Request smuggling or HTTP desync attacks
- Denial of service (resource exhaustion)
- Information disclosure (leaked secrets, headers, or internal state)
- SSRF or injection vulnerabilities (see [[Injection Defense]] for the anti-poisoning stack: prompt-injection detection, spotlighting, output ExfilGuard, canary tripwires, MCP tool-call argument guards)
- Path traversal attacks on config file loading and prompt file resolution

### File Path Security

Config file loading functions (`LoadConfig`, `LoadSecrets`, `LoadPromptFile`) are hardened against path traversal attacks:

- All user-supplied paths are resolved via `filepath.Abs` and checked against the config directory prefix
- Paths containing `..` segments are rejected
- Absolute paths pointing outside the config root are rejected
- Extensive test coverage in `config/loading_path_security_test.go` validates all traversal vectors

Issues outside scope (feature requests, bugs without security impact) should be reported via [GitHub Issues](https://github.com/gumieri/nenya/issues).

## See Also

- [[Disclaimer]] — Usage terms and liability
- [[Secrets]] — Secure token storage
