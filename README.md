# isolated-vpn-ssh

English | [简体中文](./README_zh.md)

An Agent Skill (compatible with Antigravity and other `SKILL.md`-based coding agents) for connecting from a macOS machine—especially one already inside a corporate VPN or managed DNS environment—to SSH servers inside a **second private intranet** via a containerized VPN client (**Sangfor aTrust / EasyConnect**).

## Why?

Installing intrusive VPN clients directly on macOS often:
- Hijacks broad private subnets (e.g. `10.0.0.0/8`, `198.18.0.0/16`) and conflicts with your primary corporate VPN.
- Breaks macOS system DNS (`mDNSResponder`) when combined with enterprise DNS proxies.
- Modifies browser managed policies (`/Library/Managed Preferences/com.google.Chrome.plist`).

This skill isolates the secondary VPN inside **OrbStack / Docker**, exposes only a localhost SOCKS5 proxy (`127.0.0.1:1080`), and scopes routing to specific SSH hosts in `~/.ssh/config` via `ProxyCommand`.

## Architecture

```text
Host macOS (Primary VPN / Browser / DNS untouched)
  │
  ├── All normal traffic ──▶ Host network / Primary VPN
  │
  └── ssh target-host (ProxyCommand nc -X 5 -x 127.0.0.1:1080 %h %p)
        │
        ▼
  Docker / OrbStack Container (hagb/docker-atrust)
        │  [isolated tun + routes + DNS]
        ▼
  Target Intranet Server (SSH)
```

## Installation as an Antigravity Global Skill

Copy `SKILL.md` into your global Antigravity skills directory:

```bash
mkdir -p ~/.gemini/config/skills/isolated-vpn-ssh
cp SKILL.md ~/.gemini/config/skills/isolated-vpn-ssh/SKILL.md
```

## Quick Start with Docker Compose

1. Edit `docker-compose.yml` and set your own `PASSWORD` for VNC.
2. Start the container:
   ```bash
   docker compose up -d
   ```
3. Open `vnc://127.0.0.1:5901` in macOS Screen Sharing and log in to your VPN portal once.
4. Add your target host to `~/.ssh/config`:
   ```sshconfig
   Host target-host
     HostName <target_ip>
     User <username>
     ProxyCommand nc -X 5 -x 127.0.0.1:1080 %h %p
     ServerAliveInterval 60
   ```
5. Connect with `ssh target-host`.
