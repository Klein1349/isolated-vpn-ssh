# isolated-vpn-ssh

English | [简体中文](./README_zh.md)

An Agent Skill (compatible with **Antigravity**, **OpenAI Codex**, and other `SKILL.md`-based coding agents) for connecting from a macOS machine—especially one already inside a corporate VPN or managed DNS environment—to SSH servers inside a **second private intranet** via a containerized VPN client (**Sangfor aTrust / EasyConnect**).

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

## Prompt to Let Your AI Install This Skill Automatically

You can paste one of the prompts below directly into **Antigravity** or **Codex**—the agent will download and install the skill for you:

- **For Antigravity:**
  > Please download the `SKILL.md` from `https://github.com/Klein1349/isolated-vpn-ssh` (raw URL: `https://raw.githubusercontent.com/Klein1349/isolated-vpn-ssh/main/SKILL.md`) and install it as my global Antigravity skill at `~/.gemini/config/skills/isolated-vpn-ssh/SKILL.md`. After installing, follow it to set up an isolated VPN container and configure SSH for my target intranet host.

- **For OpenAI Codex:**
  > Please download the `SKILL.md` from `https://github.com/Klein1349/isolated-vpn-ssh` (raw URL: `https://raw.githubusercontent.com/Klein1349/isolated-vpn-ssh/main/SKILL.md`) and install it as my global Codex skill at `~/.agents/skills/isolated-vpn-ssh/SKILL.md`. After installing, use `$isolated-vpn-ssh` to help me set up an isolated VPN container and scoped SSH access.

---

## Manual Skill Installation

### Option 1: Antigravity (Global Skill)

```bash
mkdir -p ~/.gemini/config/skills/isolated-vpn-ssh
curl -fsSL https://raw.githubusercontent.com/Klein1349/isolated-vpn-ssh/main/SKILL.md \
  -o ~/.gemini/config/skills/isolated-vpn-ssh/SKILL.md
```

### Option 2: OpenAI Codex (Global or Repo Skill)

Codex automatically discovers skills in `~/.agents/skills/<skill-name>/SKILL.md` (and maintains compatibility with the legacy `~/.codex/skills/` path):

```bash
# Global (recommended, available across all projects)
mkdir -p ~/.agents/skills/isolated-vpn-ssh
curl -fsSL https://raw.githubusercontent.com/Klein1349/isolated-vpn-ssh/main/SKILL.md \
  -o ~/.agents/skills/isolated-vpn-ssh/SKILL.md

# Optional: if you are on an older Codex build that only checks ~/.codex/skills
mkdir -p ~/.codex/skills/isolated-vpn-ssh
cp ~/.agents/skills/isolated-vpn-ssh/SKILL.md ~/.codex/skills/isolated-vpn-ssh/SKILL.md
```

- **Project-level (optional):** Place the file at `.agents/skills/isolated-vpn-ssh/SKILL.md` inside any repository.
- **How to invoke in Codex:** Start a new Codex session (or run `/skills` to verify it is discovered), then either describe your task naturally or explicitly invoke it with `$isolated-vpn-ssh`.

---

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
