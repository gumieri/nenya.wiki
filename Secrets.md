# Secrets

Nenya loads secrets from JSON files. Multiple sources are supported with priority ordering. All JSON files support the same structure. Fields can be split across multiple files.

## Secret Paths (Priority Order)

| Priority | Path | Description |
|----------|------|-------------|
| 1 | `$CREDENTIALS_DIRECTORY/secrets` | systemd single file (highest priority) |
| 2 | `$CREDENTIALS_DIRECTORY/*.json` | systemd directory |
| 3 | `$NENYA_SECRETS_DIR/*.json` | configurable via env var |
| 4 | `/run/secrets/nenya/*.json` | K8s/Docker standard path |

The first path that exists is used. If multiple JSON files exist in a directory, they are merged alphabetically (last-wins for duplicate keys).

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
| `client_token` | string | Yes | Admin bearer token for `/v1/*` endpoints |
| `provider_keys` | object | No | Map of provider name → API key |
| `api_keys` | object | No | Map of key ID → `ApiKey` config (RBAC) |
| `secret_values` | array | No | Operator-declared literal values (NENYA-350) redacted VERBATIM from every redacted surface — chain incl. JSON-aware + confusable passes, output stream filter, MCP tool results, upstream error logs — in addition to the presets, without disabling preset expansion. Entries are `env:`/`file:` references (fail-closed resolution at boot and every SIGHUP reload) or inline literals; resolved serving values are length-gated (≥8 bytes, ≤256 entries). |

MCP server headers additionally support `{secret:<path>}` references composed into values (closed set: `provider_keys.<name>`, `api_keys.<name>.token`, `client_token`) — see [[Configuration]] `mcp_servers.<name>.headers` (NENYA-372).

## Generate Tokens

### Client token

```bash
openssl rand -hex 32
# Output: nk-abc123def456... (prefix + 48 hex chars)
```

### API keys (RBAC)

```bash
# Generate key with roles (alias: a2a)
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
| `name` | string | Yes | Human-readable key identifier (for logging/metrics) |
| `token` | string | Yes | API key token (minimum 16 characters, prefix `nk-` recommended) |
| `roles` | []string | Yes | One or more: `"admin"`, `"user"`, `"read-only"` |
| `allowed_agents` | []string | No | Agent names this key can access (empty = all agents) |
| `allowed_endpoints` | []string | No | HTTP method + path allowlist (empty = role-based defaults) |
| `created_at` | string | No | ISO 8601 timestamp for audit trail |
| `expires_at` | string | No | ISO 8601 timestamp for key expiration |
| `enabled` | bool | No | Enable/disable key without deletion |
| `cache_salt` | string | No | Tenant isolation salt injected as `cache_salt` for vLLM/OpenAI-compatible providers. Overrides the agent-level `cache_salt`. Max 64 characters (validation applied). |
**Roles:**

| Role | Permissions | Agent Access | Endpoint Access |
|------|-------------|--------------|-----------------|
| `admin` | Full access (bypasses RBAC) | All agents | All endpoints |
| `user` | Chat, models, embed | Scoped by `allowed_agents` (or all if empty) | All non-admin endpoints |
| `read-only` | Models, metrics only | Scoped by `allowed_agents` (or all if empty) | GET requests only |

**Examples:**

**Read-only key for model catalog:**
```json
{
  "api_keys": {
    "model-reader": {
      "name": "Model Catalog Reader",
      "token": "nk-abc123...",
      "roles": ["read-only"],
      "allowed_agents": [],
      "enabled": true
    }
  }
}
```

**User key scoped to specific agents with endpoint allowlist:**
```json
{
  "api_keys": {
    "build-agent-user": {
      "name": "Build Agent User",
      "token": "nk-def456...",
      "roles": ["user"],
      "allowed_agents": ["build", "test"],
      "allowed_endpoints": ["GET /v1/models", "POST /v1/chat/completions", "POST /v1/embeddings"],
      "enabled": true
    }
  }
}
```

**Admin key with expiration:**
```json
{
  "api_keys": {
    "ops-admin": {
      "name": "Operations Admin",
      "token": "nk-ghi789...",
      "roles": ["admin"],
      "expires_at": "2026-12-31T23:59:59Z",
      "enabled": true
    }
  }
}
```

## Provider Keys

The `provider_keys` object maps provider names to their API keys. See [[Providers]] for the full list of built-in providers.

**Legacy single-key format:**

```json
{
  "provider_keys": {
    "openai": "sk-proj-..."
  }
}
```

**Multi-account format (recommended for high-volume providers):**

For providers with multiple API keys or credentials, use the `accounts` field in the provider config instead:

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

### Multi-Account Behavior

- **LRU Selection**: Least-recently-used strategy with mutex-guarded access
- **Error Classification**: 6 error classes (auth, rate_limit, quota, capacity, server, unknown) with semantic cooldowns
- **Exponential Backoff**: Failed accounts receive exponentially increasing backoff (±10% jitter) up to level 15
- **Model Locks**: Individual model+provider combinations locked during cooldown
- **Account State Persistence**: State persisted in `<provider>.accounts.json` files in config directory

At least one provider key must be present for the corresponding provider to work. If `accounts` is configured, it takes precedence over `provider_keys` for that provider.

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

## systemd

### Single file

```bash
# Create secrets file
cat > /etc/nenya/secrets.json << 'EOF'
{
  "client_token": "nk-$(openssl rand -hex 32)",
  "provider_keys": {
    "deepseek": "sk-...",
    "gemini": "AIza..."
  }
}
EOF

# Configure systemd
cat > /etc/systemd/system/nenya.service << 'EOF'
[Service]
LoadCredential=secrets:/etc/nenya/secrets.json
EOF
```

The gateway reads from `$CREDENTIALS_DIRECTORY/secrets`.

### Directory (merged)

```bash
mkdir -p /etc/nenya/secrets.d

cat > /etc/nenya/secrets.d/01-client.json << 'EOF'
{"client_token": "nk-..."}
EOF

cat > /etc/nenya/secrets.d/02-providers.json << 'EOF'
{"provider_keys": {"deepseek": "sk-...", "gemini": "AIza..."}}
EOF

cat > /etc/nenya/secrets.d/03-api-keys.json << 'EOF'
{"api_keys": {...}}
EOF
```

No systemd change needed — gateway auto-detects `secrets.d/*.json`.

## Container / Kubernetes

### Docker Compose

Mount secrets as files. Use `NENYA_SECRETS_DIR` to point to the mount point:

```yaml
services:
  nenya:
    image: ghcr.io/gumieri/nenya:latest
    ports:
      - "8080:8080"
    volumes:
      - ./config:/etc/nenya:ro
      - ./secrets:/run/secrets/nenya:ro
    environment:
      NENYA_SECRETS_DIR: /run/secrets/nenya
    restart: unless-stopped
```

Example secrets directory:

```bash
secrets/
├── 01-client.json     -> {"client_token": "nk-..."}
├── 02-providers.json  -> {"provider_keys": {"deepseek": "sk-..."}}
└── 03-keys.json       -> {"api_keys": {...}}
```

### Kubernetes

Mount a Secret as files. Use `NENYA_SECRETS_DIR` env var:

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
  03-keys.json: |
    {"api_keys": {"dev-user": {...}}}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nenya
spec:
  replicas: 1
  template:
    spec:
      containers:
        - name: nenya
          image: ghcr.io/gumieri/nenya:latest
          env:
            - name: NENYA_SECRETS_DIR
              value: "/run/secrets/nenya"
          volumeMounts:
            - name: config
              mountPath: /etc/nenya
              readOnly: true
            - name: secrets
              mountPath: /run/secrets/nenya
              readOnly: true
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
      volumes:
        - name: config
          configMap:
            name: nenya-config
        - name: secrets
          secret:
            secretName: nenya-secrets
```

**Note:** `NENYA_SECRETS_DIR` is optional. If unset, the gateway falls back to `/run/secrets/nenya`.

## Security Notes

### Weak-Credential Refusal (Fail-Closed Boot)

At startup Nenya refuses to serve traffic when a credential from the secrets document fails its strength class. The primary `client_token` and enabled `api_keys` entry tokens get the full rule set: empty, publicly known placeholders (`changeme`, `test-client-token`, `your-api-key-here`), unexpanded templates or shell variables (`<your-token>`, `$CLIENT_TOKEN`, `$(openssl ...)` pasted literally), trivial word+digit values (`password123`), repeated single characters, or shorter than 16 characters. Provider keys are checked for the placeholder, template, and repeated-character classes only — no length floor, because local and proxy upstreams legitimately use short shared secrets, and an empty value means "no credential for this upstream". The same classes apply to credentials in the config file itself (`providers.<name>.api_key`, `providers.<name>.accounts[].credential`) — placeholder/template values refuse boot.

The refusal error names the credential, the secrets source, and the remediation (e.g. `nenya secret set --client-token`). `NENYA_ALLOW_WEAK_SECRETS=1` waives the strength pass (structural validation still applies; a warning prints once per process) — for throwaway local experiments and the demo, never production. `nenya -validate` surfaces config-file credential refusals without starting the gateway.

Scope note (NENYA-183): credentials in `mcp_servers.<name>.headers` are plain config strings and are **not** covered by the secrets strength checks or secure memory — there is no MCP section in secrets documents. Nenya mitigates the consequences rather than moving the storage: header values are redacted from `nenya describe --json` (as is any URL userinfo — NENYA-295), `nenya config set` preserves a config file's existing permissions (default `0644`; `chmod 600` it if it carries a token), a server may declare `required_headers` so a missing token fails the request closed (`503 error_kind=mcp_unavailable`), and a server refusing the configured credential (401/403) is recorded as unavailable. At-rest encryption of MCP headers is deliberately **not** implemented: treat the config file as a secret file (restrict permissions, never commit it), or front the MCP server with a local authenticating proxy.

### Secret References (env:/file:)

A `provider_keys` value may be a live reference instead of a literal credential:

```json
{"provider_keys": {"openai": "env:OPENAI_API_KEY", "anthropic": "file:/run/secrets/anthropic.key"}}
```

References are resolved at boot and re-resolved on every SIGHUP reload, so rotating the underlying secret requires no restart. `env:NAME` reads the environment (missing/empty refuses); `file:PATH` reads a trimmed file — absolute, or relative under the config root in directory mode. The path guard is symlink-aware (NENYA-297): a relative path escaping the root is rejected, the containment check compares the RESOLVED real path (a link inside the root pointing outside is rejected, while a config root that is itself a symlink still works; the root itself and the filesystem root are never acceptable targets). Every read is bounded by `governance.secret_resolution_timeout_seconds` (default 2s) — a hanging source (an open FIFO) is refused, never wedging boot, reload, or shutdown. A resolution failure fails the whole load (and thus the reload), and the RESOLVED value gets the same strength validation as a literal — a rotation that became weak refuses instead of serving. Literal provider keys are unaffected; `client_token` and `api_keys` values are never references.

`nenya config set` notes when a write targets a provider credential leaf (`providers.<name>.api_key`, NENYA-300): an `env:`/`file:` value is written VERBATIM (reference resolution runs only over secrets.json `provider_keys`, never the config file — a literal api_key there is a valid serving credential via the provider's default account); a JSON `null` removes the config-file credential only (the `provider_keys` credential is unaffected, and if the leaf was the serving credential, serving falls back to it).

### Path traversal rules

- Never commit secrets to version control
- Set `chmod 600` on secrets files
- Use systemd credential mechanism for secure in-memory storage
- Rotate tokens periodically
- Path traversal (`..`) is rejected for relative secret paths (directory mode)
- Symlinks are resolved: a relative `file:` reference whose real path escapes the config root is rejected, even when the link itself lives inside it (NENYA-297; a config root behind a symlink still works)

### Secure Memory (mlock)

Nenya uses `mlock` to keep tokens in RAM, preventing them from swapping to disk. Requires:

```ini
[Service]
LimitMEMLOCK=infinity
LimitCORE=0
```

If this setting is missing, Nenya will fail to start with error:
```
secure memory allocation failed
```

See [[Security]] for implementation details.

## Migration from Environment Variables

If you previously used `NENYA_CLIENT_TOKEN` and `NENYA_PROVIDER_KEY_*` environment variables, migrate to JSON files:

**Before (deprecated):**
```bash
export NENYA_CLIENT_TOKEN="nk-..."
export NENYA_PROVIDER_KEY_DEEPSEEK="sk-..."
export NENYA_PROVIDER_KEY_GEMINI="AIza..."
```

**After:**
```json
// 01-client.json
{"client_token": "nk-..."}

// 02-providers.json
{"provider_keys": {"deepseek": "sk-...", "gemini": "AIza..."}}
```

Environment variables are no longer supported. Use JSON files only.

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
