# Demo

## Prerequisites

1. Go 1.26+ (or use the binary from releases)
2. Local Ollama instance with `qwen2.5-coder:7b` (or adjust config)
3. API keys for at least one upstream provider (Gemini, DeepSeek, or z.ai)

## Quick Start

### 1. Build

```bash
mise run build
# or
go build -o nenya ./cmd/nenya/
```

### 2. Prepare configuration

```bash
cp example.config.json config.json
```

### 3. Prepare secrets

```bash
mkdir -p creds
cat > creds/secrets << 'EOF'
{
  "client_token": "test-client-token",
  "provider_keys": {
    "gemini": "your-gemini-key",
    "deepseek": "your-deepseek-key",
    "zai": "your-zai-key"
  }
}
EOF
```

### 4. Run

```bash
CREDENTIALS_DIRECTORY=$(pwd)/creds ./nenya -config config.json
```

The demo secrets from the earlier steps are intentionally public placeholders, so export the dev-only escape hatch alongside them (production must never set this):

```bash
CREDENTIALS_DIRECTORY=$(pwd)/creds NENYA_ALLOW_WEAK_SECRETS=1 ./nenya -config config.json
```

Or use the mise task (creates dummy secrets automatically):

```bash
mise run run
```

## Testing the Pipeline

### Tier 1 (Pass-through) – Small payload

```bash
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer test-client-token" \
  -H "Content-Type: application/json" \
  -d '{"model": "gemini-3-flash", "messages": [{"role": "user", "content": "Say hello"}]}'
```

### Tier 1 (Non-Streaming) – Small payload

```bash
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer test-client-token" \
  -H "Content-Type: application/json" \
  -d '{"model": "gemini-3-flash", "messages": [{"role": "user", "content": "Say hello"}], "stream": false}'
```

Note: `stream: false` is the default per the OpenAI spec. Omitting the field or setting it to `false` buffers the response into a complete JSON object.

### Tier 2 (Ollama summarization) – ~5000 runes

```bash
LARGE_PAYLOAD=$(python3 -c "print('x' * 5000)")
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer test-client-token" \
  -H "Content-Type: application/json" \
  -d "$(cat <<EOF
{"model": "deepseek-chat", "messages": [{"role": "user", "content": "$LARGE_PAYLOAD"}]}
EOF
)"
```

### Tier 3 (Truncation + Ollama) – >24000 runes

```bash
HUGE_PAYLOAD=$(python3 -c "print('y' * 30000)")
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer test-client-token" \
  -H "Content-Type: application/json" \
  -d "$(cat <<EOF
{"model": "glm-5", "messages": [{"role": "user", "content": "$HUGE_PAYLOAD"}]}
EOF
)"
```

### Tier 3 (TF-IDF Truncation)

When `tfidf_query_source` is set:

```bash
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer test-client-token" \
  -H "Content-Type: application/json" \
  -d "$(cat <<EOF
{
  "model": "glm-5",
  "messages": [
    {"role": "user", "content": "fix the login handler JWT validation"},
    {"role": "user", "content": "$HUGE_PAYLOAD"}
  ]
}
EOF
)"
```

## Observing Logs

| Log Message | Meaning |
|-------------|---------|
| `Payload within soft limit` | Tier 1 (pass-through) |
| `Payload exceeds soft limit, sending to Ollama` | Tier 2 |
| `Payload exceeds hard limit, applying middle-out truncation` | Tier 3 |
| `TF-IDF truncation enabled` | Tier 3 with TF-IDF |
| `TF-IDF reduced payload below soft limit, skipping engine` | Engine call skipped |
| `[RATELIMIT] RPM limit exceeded` | Rate limiting active |
| `response cache hit` | Cached response replayed |
| `[CIRCUIT BREAKER]` | Circuit tripped or recovering |

## Response Cache

When `response_cache.enabled` is set to `true`, responses are cached and replayed on matching requests.

### Observing Cache Hits

```bash
curl -v -X POST http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer test-client-token" \
  -H "Content-Type: application/json" \
  -d '{"model":"gemini-3-flash","messages":[{"role":"user","content":"Say hello"}]}'
```

- First request: `X-Nenya-Cache-Status: MISS` (or no header on some HTTP clients)
- Second identical request: `X-Nenya-Cache-Status: HIT`

### Forcing Cache Bypass

To bypass cache, send the configured `force_refresh_header` (default: `x-nenya-cache-force-refresh`):

```bash
curl -X POST http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer test-client-token" \
  -H "x-nenya-cache-force-refresh: true" \
  -H "Content-Type: application/json" \
  -d '{"model":"gemini-3-flash","messages":[{"role":"user","content":"Say hello"}]}'
```

This forces a cache miss regardless of whether a cached response exists.

Cache hits use the `StatusNoContent` sentinel internally (204 No Content) to signal "already handled, return early" — this prevents error frame serialization and ensures clean replay.

## Circuit Breaker

Circuit breakers protect against cascading failures by tripping (skipping) models that are failing.

### Observing Circuit State

Check the `/statsz` endpoint for the `circuit_breakers` field:

```bash
curl http://localhost:8080/statsz | jq '.circuit_breakers'
```

Example output:

```json
{
  "build:gemini:gemini-3-flash": "closed",
  "build:deepseek:deepseek-reasoner": "open",
  "plan:zai:glm-5-turbo": "half_open"
}
```

- **closed**: Normal operation
- **open**: Circuit tripped, requests skipped until cooldown expires
- **half_open**: Probing with limited requests to test recovery

### Triggering a Circuit Trip

Repeatedly send a request to a non-existent model or invalid endpoint to trigger failures. After `failure_threshold` (default 5) consecutive failures, the circuit will trip and the gateway will log:

```
[WARN] [CIRCUIT BREAKER] agent:provider:model transitioned from closed to open
```

Subsequent requests to that model will be skipped, falling back to the next model in the agent's chain.

## Systemd Deployment

1. Install the gateway system-wide:

```bash
sudo mise run install
```

2. Place your secrets file at `/etc/nenya/secrets.json` (adjust ownership)

3. Enable and start the service:

```bash
sudo systemctl enable --now nenya
```

4. Check status:

```bash
sudo systemctl status nenya
```

## See Also

- [[Quick Start]] — Install and first run
- [[Configuration]] — Pipeline configuration
- [[API Endpoints]] — Endpoint reference