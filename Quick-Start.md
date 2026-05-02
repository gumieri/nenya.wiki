# Quick Start

## 1. Install

```bash
curl -fsSL https://raw.githubusercontent.com/gumieri/nenya/main/install.sh | sudo sh
```

This detects your OS and architecture, downloads the correct binary from GitHub Releases, verifies the checksum, and installs the binary, example config, and systemd unit.

Pinned version:
```bash
curl -fsSL https://raw.githubusercontent.com/gumieri/nenya/main/install.sh | sudo sh -s -- -v 0.1.0
```

Dry run (audit before installing):
```bash
curl -fsSL https://raw.githubusercontent.com/gumieri/nenya/main/install.sh | sh -s -- --dry-run
```

## 2. Run with Podman

Create minimal config and secrets:

```bash
mkdir -p config secrets
cat > config/config.json << 'EOF'
{
  "server": { "listen_addr": ":8080" },
  "agents": {
    "default": {
      "strategy": "fallback",
      "models": ["gemini-2.5-flash"]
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

## 3. Choose Your Deployment

- [[Deployment|Deploy Bare Metal (systemd)]] — Direct binary install, socket activation, hot reload
- [[Deployment|Deploy Container (Podman/Docker Compose)]] — compose.yml, image verification, security hardening
- [[Deployment|Deploy Kubernetes (Helm)]] — Helm chart, ConfigMap/Secret, ingress setup

## See Also

- [[Configuration]] — Full config reference
- [[Demo]] — Test the pipeline tiers
- [[API Endpoints]] — Endpoint reference