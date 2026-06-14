# Deployment

Nenya supports three deployment targets: bare metal (systemd), container (Podman/Docker), and Kubernetes (Helm).

## Bare Metal (systemd)

### Installation

The install script sets up the binary, example config, and systemd unit:

```bash
curl -fsSL https://raw.githubusercontent.com/gumieri/nenya/main/install.sh | sudo sh
```

Or build from source:

```bash
git clone https://github.com/gumieri/nenya.git
cd nenya
go build -o nenya ./cmd/nenya/
```

### Systemd Service

The service file is installed at `/etc/systemd/system/nenya.service`:

```ini
[Unit]
Description=Nenya AI Gateway & Bouncer
Requires=nenya.socket
After=nenya.socket

[Service]
Type=simple
DynamicUser=yes
ExecStart=/usr/bin/nenya
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5s

# Capability and privilege restrictions
NoNewPrivileges=yes
LockPersonality=yes
RestrictRealtime=yes
RestrictSUIDSGID=yes
RestrictNamespaces=yes

# Filesystem and process isolation
PrivateTmp=yes
PrivateDevices=yes
ProtectSystem=strict
ProtectHome=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
ProtectClock=yes
ProtectHostname=yes
ProtectProc=invisible
RemoveIPC=yes
UMask=0077

# Network restrictions
RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX

# Memory protection
MemoryDenyWriteExecute=yes

# Allow mlock for secure memory (tokens stored in locked RAM)
LimitMEMLOCK=infinity

# Disable core dumps to prevent locked memory from reaching disk
LimitCORE=0

# Syscall filtering (seccomp)
SystemCallFilter=@system-service
SystemCallFilter=~@mount @privileged @raw-io @reboot @swap

# Secrets loaded via systemd credential
LoadCredential=secrets:/etc/nenya/secrets.json

[Install]
WantedBy=multi-user.target
```

### Socket Activation

Nenya supports systemd socket activation for zero-downtime restarts:

```ini
# /etc/systemd/system/nenya.socket
[Unit]
Description=Nenya AI Gateway Socket

[Socket]
ListenStream=8080
Accept=no

[Install]
WantedBy=sockets.target
```

Enable and start:

```bash
sudo systemctl enable --now nenya.socket
```

The socket holds the listening port (8080) and automatically activates `nenya.service` on the first connection.

### Hot Reload

```bash
systemctl reload nenya
```

Reloads config from the same path used at startup, re-discovers model catalogs, and validates config structure. On validation failure, continues serving with the old config.

### Configuration Directory Layout

```
/etc/nenya/
├── 00-server.json          # server, context, governance, bouncer, compaction
├── 10-providers.json       # provider URL or auth overrides
├── 20-agents.json          # agent definitions
└── secrets.json            # loaded via systemd credentials
```

Secrets are loaded via systemd `LoadCredential` (requires `CREDENTIALS_DIRECTORY`). [[Secrets|See secrets format]].

## Container (Podman/Docker Compose)

### Podman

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

### Docker Compose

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
      - NENYA_SECRETS_DIR=/run/secrets/nenya
    cap_drop:
      - ALL
    cap_add:
      - IPC_LOCK
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64M
```

### Image Verification

```bash
cosign verify ghcr.io/gumieri/nenya:latest \
  --certificate-identity-regexp 'https://github.com/gumieri/nenya/.github/workflows/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Kubernetes (Helm)

Add the Helm repository:

```bash
helm repo add nenya https://gumieri.github.io/nenya
helm repo update
```

Install:

```bash
helm install nenya nenya/nenya \
  --set config.server.listen_addr=":8080" \
  --set secrets.client_token="your-token"
```

### ConfigMap and Secrets

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nenya-config
data:
  config.json: |
    {
      "server": { "listen_addr": ":8080" },
      "agents": {
        "default": {
          "strategy": "fallback",
          "models": ["gemini-2.5-flash"]
        }
      }
    }
---
apiVersion: v1
kind: Secret
metadata:
  name: nenya-secrets
stringData:
  secrets.json: |
    {
      "client_token": "nk-...",
      "provider_keys": {
        "gemini": "AIza..."
      }
    }
```

### Ingress Setup

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nenya
spec:
  rules:
  - host: nenya.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nenya
            port:
              number: 8080
```

## macOS (launchd)

### Installation

```bash
git clone https://github.com/gumieri/nenya.git
cd nenya
go build -o nenya ./cmd/nenya/
sudo cp nenya /usr/local/bin/
```

### launchd Service

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.github.gumieri.nenya</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/nenya</string>
        <string>-config</string>
        <string>/usr/local/etc/nenya</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>ThrottleInterval</key>
    <integer>5</integer>
    <key>WorkingDirectory</key>
    <string>/usr/local/etc/nenya</string>
    <key>EnvironmentVariables</key>
    <dict>
        <key>CREDENTIALS_DIRECTORY</key>
        <string>/usr/local/etc/nenya/secrets.d</string>
    </dict>
    <key>SoftResourceLimits</key>
    <dict>
        <key>Memory</key>
        <integer>1073741824</integer>
    </dict>
</dict>
</plist>
```

Install and load:

```bash
sudo cp com.github.gumieri.nenya.plist /Library/LaunchDaemons/
sudo chown root:wheel /Library/LaunchDaemons/com.github.gumieri.nenya.plist
sudo launchctl load /Library/LaunchDaemons/com.github.gumieri.nenya.plist
```

Unload/stop:

```bash
sudo launchctl unload /Library/LaunchDaemons/com.github.gumieri.nenya.plist
```

### macOS Secret Hardening

macOS does not support systemd credentials. Use a secrets directory with strict permissions or the macOS Keychain:

- **File-based**: `chmod 600` on secrets files under `CREDENTIALS_DIRECTORY` (see [[Secrets#macOS]])
- **Keychain**: Use `security add-generic-password` / `security find-generic-password` for encrypted at-rest storage

### Configuration Directory Layout

```
/usr/local/etc/nenya/
├── 00-server.json          # server, context, governance, bouncer, compaction
├── 10-providers.json       # provider URL or auth overrides
├── 20-agents.json          # agent definitions
└── secrets.d/              # loaded via CREDENTIALS_DIRECTORY
    ├── 01-client.json
    └── 02-providers.json
```

## Security Hardening (All Deployments)

- **Non-root**: Runs as UID 65532 with dropped capabilities (Linux containers/systemd)
- **mlock**: `IPC_LOCK` prevents secrets from swapping to disk (requires `LimitMEMLOCK=infinity` on Linux; not available on macOS)
- **Read-only root**: Immutable filesystem; private `/tmp`
- **Seccomp**: Restricted syscalls via `seccomp=unconfined` (custom profile recommended; Linux only)
- **No new privileges**: `NoNewPrivileges=true` prevents privilege escalation (Linux systemd/containers)
- **macOS hardening**: Use strict file permissions (`chmod 600`) or Keychain for secrets (see [[Secrets#macOS]])

## See Also

- [[Configuration]] — Config reference
- [[Secrets]] — Secrets format and loading
- [[Quick Start]] — Minimal setup to run Nenya