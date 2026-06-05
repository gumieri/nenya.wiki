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

### 2. Prepare secrets

```bash
mkdir -p creds
cat > creds/secrets << 'EOF'
{
  "client_token": "test-client-token",
  "provider_keys": {
    "gemini": "your-gemini-key",
    "deepseek": "your-deepseek-key"
  }
}
EOF
```

### 3. Run

```bash
CREDENTIALS_DIRECTORY=$(pwd)/creds ./nenya -config example.config.json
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

## Response Cache

```bash
curl -v -X POST http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer test-client-token" \
  -H "Content-Type: application/json" \
  -d '{"model":"gemini-3-flash","messages":[{"role":"user","content":"Say hello"}]}'
```

- First request: `X-Nenya-Cache-Status: MISS`
- Second identical request: `X-Nenya-Cache-Status: HIT`

To bypass cache, send the header `x-nenya-cache-force-refresh: true`.

Cache hits use the `StatusNoContent` sentinel internally (204 No Content) to signal "already handled, return early" — this prevents error frame serialization and ensures clean replay.

## Circuit Breaker

Check state:

```bash
curl http://localhost:8080/statsz | jq '.circuit_breakers'
```

```json
{
  "build:gemini:gemini-3-flash": "closed",
  "build:deepseek:deepseek-reasoner": "open",
  "plan:zai:glm-5-turbo": "half_open"
}
```

## See Also

- [[Quick Start]] — Install and first run
- [[Configuration]] — Pipeline configuration
- [[API Endpoints]] — Endpoint reference