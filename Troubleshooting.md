# Troubleshooting

## Ollama Connection Refused

Ensure Ollama is running and accessible:

```bash
curl http://127.0.0.1:11434/api/version
```

If the engine is unreachable, Nenya logs a warning and forwards the request unchanged (when `skip_on_engine_failure` is `true`, the default).

## Authentication Failures

1. Verify the `client_token` in secrets matches the `Authorization: Bearer` header
2. Ensure upstream API keys are valid and have sufficient quota
3. Check that the secrets files are readable by the service user:
   ```bash
   ls -la /etc/nenya/secrets.d/*.json
   chmod 600 /etc/nenya/secrets.d/*.json
   ```

## Rate Limiting

Adjust limits in config or set to `0` to disable:

```json
{
  "governance": {
    "ratelimit_max_tpm": 0,
    "ratelimit_max_rpm": 0
  }
}
```

## Empty Upstream Responses

If you receive empty assistant messages, Nenya detected a zero-byte response from the upstream. When `empty_stream_as_error` is `true` (default), an SSE error payload is emitted triggering client-side retry.

Check the provider's status and quota. Disable empty-stream detection for backward compatibility:

```json
{
  "governance": {
    "empty_stream_as_error": false
  }
}
```

## Hot Reload Failures

```bash
systemctl reload nenya
```

If reload fails:
1. Check config syntax: `./nenya -validate`
2. The gateway continues serving with the old config
3. Check logs for validation errors

## Secure Memory (mlock) Errors

If the gateway fails to start with `secure memory allocation failed`:

```bash
# Check mlock limit
ulimit -l

# Ensure systemd has LimitMEMLOCK=infinity
grep LimitMEMLOCK /etc/systemd/system/nenya.service
```

## Client Connection Drops

Nenya handles client disconnect gracefully — the upstream connection is aborted. If clients frequently disconnect mid-stream:
- Check client-side timeouts
- Verify network stability
- IDE clients (Cursor, OpenCode) inherently behave this way and Nenya handles it

## UTF-8 Handling

Nenya counts **runes** (Unicode code points), not bytes. Non-ASCII characters count as one rune each. The 3-tier pipeline thresholds (`soft_limit`, `hard_limit`) are in runes.

## Common Configuration Mistakes

### Model not found in registry
Error: `model "xxx" not found in registry`
- Use string shorthand only for models in the [[Providers|built-in registry]]
- For custom/local models, use object notation:
  ```json
  { "provider": "ollama", "model": "my-custom-model" }
  ```

### Provider not configured
Error: `provider "openai" is not configured`
- Add the provider in `providers` section
- Ensure the API key is in secrets under `provider_keys`

### Agent not found
Error: `agent "xxx" not found`
- Define the agent in the `agents` config section
- Ensure at least one model in the agent's model list

## See Also

- [[FAQ]] — Frequently asked questions
- [[Demo]] — Step-by-step testing
- [[Configuration]] — Config reference