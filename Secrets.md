# Secrets

Nenya loads secrets from JSON files. Multiple sources are supported with priority ordering.

## Secret Paths (Priority Order)

| Priority | Path | Description |
|----------|------|-------------|
| 1 | `$CREDENTIALS_DIRECTORY/secrets` | systemd single file |
| 2 | `$CREDENTIALS_DIRECTORY/secrets.d/*.json` | systemd directory |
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
openssl rand -hex 32
# Output: abc123def456... (48 hex chars)
```

Prefix with `nk-` for convention:

```bash
echo "nk-$(openssl rand -hex 32)"
```

### API keys (RBAC)

Nenya supports **role-based access control (RBAC)** via per-API key configuration. Keys defined in `api_keys` have roles, agent allowlists, and endpoint allowlists.

**Generate a key:**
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

**Roles:**
- `admin` — Unrestricted access (bypasses RBAC)
- `user` — Access to configured agents, all non-admin endpoints
- `read-only` — GET requests only (`/v1/models`, `/healthz`, `/statsz`, `/metrics`)

**Agent Scoping:**
- `allowed_agents` list restricts which agents the key can access
- Empty list grants access to all agents (backward compatible)
- Admin keys bypass agent restrictions

**Endpoint Restrictions:**
- `allowed_endpoints` list allows fine-grained allowlisting (method + path)
- Overrides default role-based permissions when set
- Empty list uses role-based default permissions
- Admin keys bypass endpoint restrictions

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

```bash
secrets/
├── 01-client.json     → {"client_token": "nk-..."}
├── 02-providers.json  → {"provider_keys": {"deepseek": "sk-..."}}
└── 03-keys.json       → {"api_keys": {...}}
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
```

See [[Security]] for implementation details.

## Migration from Environment Variables

Environment variables (`NENYA_CLIENT_TOKEN`, `NENYA_PROVIDER_KEY_*`) are no longer supported. Migrate to JSON files.

**Before (deprecated):**
```bash
export NENYA_CLIENT_TOKEN="nk-..."
export NENYA_PROVIDER_KEY_DEEPSEEK="sk-..."
```

**After:**
```json
// 01-client.json
{"client_token": "nk-..."}

// 02-providers.json
{"provider_keys": {"deepseek": "sk-..."}}
```

## Platform Secret Hardening

### Linux (systemd Deployment)

```bash
# Restrict secrets directory to root/nenya user
sudo mkdir -p /etc/nenya
sudo chown root:nenya /etc/nenya
sudo chmod 750 /etc/nenya

# Load credentials via systemd (prevents file reads by other processes)
sudo mkdir -p /etc/nenya/secrets.d
sudo chmod 700 /etc/nenya/secrets.d
cat > /etc/nenya/secrets.d/01-client.json << 'EOF'
{"client_token": "nk-..."}
EOF
sudo chmod 600 /etc/nenya/secrets.d/*
```

The `LoadCredential` mechanism in systemd passes files via memfd (anonymous memory), avoiding disk reads after boot.

### Linux (Standalone Binary)

When running outside systemd, protect the secrets file manually:

```bash
mkdir -p creds
chmod 700 creds
cat > creds/secrets.json << 'EOF'
{"client_token": "nk-...", "provider_keys": {"gemini": "..."}}
EOF
chmod 600 creds/secrets.json
CREDENTIALS_DIRECTORY=$(pwd)/creds ./nenya -config config.json
```

### macOS

macOS does not support systemd credentials. Recommended approaches:

**Option A: Named file with strict permissions**

```bash
mkdir -p ~/.config/nenya/secrets.d
chmod 700 ~/.config/nenya/secrets.d
cat > ~/.config/nenya/secrets.d/01-client.json << 'EOF'
{"client_token": "nk-...", "provider_keys": {"gemini": "..."}}
EOF
chmod 600 ~/.config/nenya/secrets.d/*
CREDENTIALS_DIRECTORY=~/.config/nenya/secrets.d ./nenya -config config.json
```

**Option B: macOS Keychain (preferred)**

Store the full JSON blob as a generic password in the login keychain:

```bash
security add-generic-password -s "nenya-secrets" -a "$USER" \
  -w "$(cat creds/secrets.json)" -U
```

Retrieve at runtime (note: no helper script yet — use a wrapper):

```bash
#!/usr/bin/env bash
# wrapper.sh — retrieve secret from Keychain, then launch nenya
export CREDENTIALS_DIRECTORY=$(mktemp -d)
security find-generic-password -s "nenya-secrets" -a "$USER" -w \
  > "$CREDENTIALS_DIRECTORY/secrets"
chmod 600 "$CREDENTIALS_DIRECTORY/secrets"
exec ./nenya -config config.json
```

Keychain storage encrypts the secret at rest with the user's login password and prevents accidental exposure via file reads or version control.

## See Also

- [[Security]] — Security policy and vulnerability reporting
- [[Deployment]] — Container and Kubernetes deployment
- [[Configuration]] — Config reference