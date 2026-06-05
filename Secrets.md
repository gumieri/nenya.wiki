# Secrets

Nenya loads secrets from JSON files. Multiple sources are supported with priority ordering.

## Secret Paths (Priority Order)

| Priority | Path | Description |
|----------|------|-------------|
| 1 | `$CREDENTIALS_DIRECTORY/secrets` | systemd single file |
| 2 | `$CREDENTIALS_DIRECTORY/*.json` | systemd directory |
| 3 | `$NENYA_SECRETS_DIR/*.json` | configurable via env var |
| 4 | `/run/secrets/nenya/*.json` | K8s/Docker standard path |

If multiple JSON files exist in a directory, they are merged alphabetically (last-wins for duplicate keys).

## JSON Format

```json
{
  "client_token": "nk-...",
  "provider_keys": {
    "gemini": "AIza...",
    "deepseek": "sk-...",
    "openai": "sk-proj-..."
  },
  "api_keys": {
    "dev-user": {
      "name": "dev-user",
      "token": "nk-...",
      "roles": ["user"],
      "allowed_agents": ["build", "plan"],
      "enabled": true
    }
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `client_token` | string | Yes | Bearer token for `/v1/*` endpoints |
| `provider_keys` | object | No | Provider name → API key |
| `api_keys` | object | No | Client RBAC keys |

## Generate Tokens

### Client token

```bash
echo "nk-$(openssl rand -hex 32)"
```

### API keys (RBAC)

```bash
go run ./cmd/nenya keygen --name "dev-user" --roles user,read-only --agents build,plan
```

**Manual configuration:**
```json
{
  "api_keys": {
    "dev-user": {
      "name": "dev-user",
      "token": "nk-...",
      "roles": ["user"],
      "allowed_agents": ["build", "plan"],
      "allowed_endpoints": ["GET /v1/models", "POST /v1/chat/completions"],
      "enabled": true
    }
  }
}
```

**ApiKey Field Reference:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Human-readable key identifier |
| `token` | string | Yes | API key token (min 16 chars, `nk-` prefix recommended) |
| `roles` | []string | Yes | One or more: `"admin"`, `"user"`, `"read-only"` |
| `allowed_agents` | []string | No | Agent names this key can access (empty = all) |
| `allowed_endpoints` | []string | No | HTTP method + path allowlist (empty = role defaults) |
| `created_at` | string | No | ISO 8601 timestamp for audit trail |
| `expires_at` | string | No | ISO 8601 timestamp for key expiration |
| `enabled` | bool | No | Enable/disable key without deletion |

**Roles:**

| Role | Permissions | Agent Access | Endpoint Access |
|------|-------------|--------------|-----------------|
| `admin` | Full access (bypasses RBAC) | All agents | All endpoints |
| `user` | Chat, models, embed | Scoped by `allowed_agents` | All non-admin endpoints |
| `read-only` | Models, metrics only | Scoped by `allowed_agents` | GET requests only |

## Multi-Account Per-Provider Keys

For high-volume providers with multiple API keys, use the `accounts` field in provider config:

```json
{
  "providers": {
    "openai": {
      "url": "https://api.openai.com/v1/chat/completions",
      "accounts": [
        { "id": "account-1", "type": "apikey", "credential": "sk-proj-xxxxx" },
        { "id": "account-2", "type": "apikey", "credential": "sk-proj-yyyyy" }
      ],
      "ratelimit_max_rpm": 500
    },
    "google": {
      "url": "https://generativelanguage.googleapis.com/v1beta/openai/chat/completions",
      "accounts": [
        { "id": "oauth-dev", "type": "oauth", "credential": "ya29.a0..." }
      ]
    }
  }
}
```

### AccountPool Behavior

- **LRU Selection**: Least-recently-used strategy with mutex-protected access
- **Error Classification**: 6 error classes (auth, rate_limit, quota, capacity, server, unknown) with semantic cooldowns
- **Exponential Backoff**: Failed accounts receive exponentially increasing backoff (±10% jitter) up to level 15
- **Model Locks**: Individual model+provider combinations locked during cooldown
- **Account State Persistence**: State persisted in `<provider>.accounts.json` files in config directory

### Supported Credential Types

| Type | Description |
|------|-------------|
| `apikey` | Standard API key (most providers) |
| `oauth` | OAuth bearer token |
| `cookie` | Cookie-based authentication |

### Account Status

| Status | Behavior |
|--------|----------|
| `active` | Normal operation, eligible for selection |
| `error` | Last request failed (short cooldown) |
| `disabled` | Permanently excluded from rotation |

If `accounts` is configured, it takes precedence over `provider_keys` for that provider.

## systemd

### Single file

```ini
[Service]
LoadCredential=secrets:/etc/nenya/secrets.json
```

### Directory (merged)

```bash
mkdir -p /etc/nenya/secrets.d
cat > /etc/nenya/secrets.d/01-client.json << 'EOF'
{"client_token": "nk-..."}
EOF
cat > /etc/nenya/secrets.d/02-providers.json << 'EOF'
{"provider_keys": {"deepseek": "sk-...", "gemini": "AIza..."}}
EOF
```

## Container / Kubernetes

### Docker Compose

```yaml
services:
  nenya:
    volumes:
      - ./secrets:/run/secrets/nenya:ro
    environment:
      - NENYA_SECRETS_DIR=/run/secrets/nenya
```

### Kubernetes

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: nenya-secrets
type: Opaque
stringData:
  01-client.json: |
    {"client_token": "nk-..."}
  02-providers.json: |
    {"provider_keys": {"deepseek": "sk-...", "gemini": "AIza..."}}
```

Mount at `/run/secrets/nenya` and set `NENYA_SECRETS_DIR` env var.

## Security Notes

- Never commit secrets to version control
- Set `chmod 600` on secrets files
- Use systemd credential mechanism for secure in-memory storage
- Rotate tokens periodically
- Path traversal (`..`) is rejected for all secret paths

### Secure Memory (mlock)

Nenya uses `mlock` to keep tokens in RAM, preventing them from swapping to disk. Requires:

```ini
[Service]
LimitMEMLOCK=infinity
LimitCORE=0
```

See [[Security]] for implementation details.

## Migration from Environment Variables

Environment variables (`NENYA_CLIENT_TOKEN`, `NENYA_PROVIDER_KEY_*`) are no longer supported. Migrate to JSON files.

## Platform Secret Hardening

### Linux (systemd Deployment)

```bash
sudo mkdir -p /etc/nenya
sudo chown root:nenya /etc/nenya
sudo chmod 750 /etc/nenya
```

The `LoadCredential` mechanism passes files via memfd (anonymous memory), avoiding disk reads after boot.

### macOS

macOS does not support systemd credentials. Recommended approaches:

**Option A: Named file with strict permissions**

```bash
mkdir -p ~/.config/nenya/secrets.d
chmod 700 ~/.config/nenya/secrets.d
CREDENTIALS_DIRECTORY=~/.config/nenya/secrets.d ./nenya -config config.json
```

**Option B: macOS Keychain (preferred)**

```bash
security add-generic-password -s "nenya-secrets" -a "$USER" \
  -w "$(cat creds/secrets.json)" -U
```

## See Also

- [[Security]] — Security policy and vulnerability reporting
- [[Deployment]] — Container and Kubernetes deployment
- [[Configuration]] — Config reference
