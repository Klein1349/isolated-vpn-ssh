---
name: isolated-vpn-ssh
description: >-
  Guide and runbook for connecting from a macOS host (especially one already on
  a corporate VPN or managed DNS) to SSH hosts inside a second private intranet
  via an isolated Docker/OrbStack VPN container (Sangfor aTrust / EasyConnect)
  exposing only a local SOCKS5 proxy (127.0.0.1:1080), without affecting host
  DNS, routing tables, primary VPN, or browsers.
---

# Isolated VPN (Docker/OrbStack) + Scoped SSH Proxy

## When to Use
- You are on macOS (often already connected to a primary corporate VPN or managed DNS) and need to SSH into one or more hosts inside a **second private intranet** that requires an intrusive VPN client (such as Sangfor **aTrust** or **EasyConnect**).
- Installing the native macOS VPN client directly hijacks `10.0.0.0/8` / `198.18.0.0/16` routes, breaks system DNS (`mDNSResponder`), or injects Chrome policies.
- You want **only** explicitly configured SSH hosts (or single commands) to route through the secondary VPN, leaving all other host traffic untouched.

## Hard Rules
- **Never** install or start the native host aTrust/EasyConnect client to solve secondary-intranet access when container isolation is available.
- **Never** write plaintext SSH or VPN passwords into `~/.ssh/config`, `SKILL.md`, or repository files. Recommend SSH key authentication (`ssh-copy-id` / `authorized_keys`) for non-interactive agent workflows.
- Always bind container ports strictly to `127.0.0.1` so the SOCKS5/VNC ports are not exposed to the LAN.

---

## Step 1: Ensure a Container Runtime Is Installed (macOS)

Check for an existing runtime:
```bash
for cmd in docker orb colima podman; do which "$cmd" 2>/dev/null; done
```

If none is installed, install **OrbStack** (lightweight, includes `docker` CLI and Rosetta for `linux/amd64` on Apple Silicon):
```bash
ARCH=$(uname -m)
URL="https://orbstack.dev/download/stable/latest/$([ "$ARCH" = "arm64" ] && echo arm64 || echo amd64)"
curl -fL --retry 3 -o /tmp/OrbStack.dmg "$URL"
MOUNT_DIR=$(hdiutil attach /tmp/OrbStack.dmg -nobrowse -plist | python3 -c "import sys, plistlib; d = plistlib.loads(sys.stdin.buffer.read()); print(next(e['mount-point'] for e in d['system-entities'] if 'mount-point' in e))")
cp -R "$MOUNT_DIR/OrbStack.app" /Applications/
hdiutil detach "$MOUNT_DIR" -quiet || true
rm -f /tmp/OrbStack.dmg
open /Applications/OrbStack.app
```

Note: In non-login shells, the OrbStack Docker binary is at `~/.orbstack/bin/docker`.

---

## Step 2: Pull & Launch the Isolated VPN Container

If Docker Hub requires a local HTTP proxy to pull images, temporarily configure OrbStack's proxy during the pull and reset it back to `auto` afterward:
```bash
export PATH="$HOME/.orbstack/bin:$PATH"
# Optional: only if Docker Hub needs a local proxy to pull
# orb config set network_proxy http://127.0.0.1:<proxy_port>

docker pull hagb/docker-atrust:latest
# (Use hagb/docker-easyconnect:latest if the target intranet uses EasyConnect)

# Reset proxy if it was changed above
# orb config set network_proxy auto
```

Start the container with ports bound to `127.0.0.1` only:
```bash
docker run -d --name isolated-vpn \
  --restart unless-stopped \
  --device /dev/net/tun \
  --cap-add NET_ADMIN \
  -p 127.0.0.1:1080:1080 \
  -p 127.0.0.1:8888:8888 \
  -p 127.0.0.1:5901:5901 \
  -p 127.0.0.1:54631:54631 \
  -e PASSWORD=<choose_a_vnc_password> \
  -e URLWIN=1 \
  -e IPTABLES_LEGACY=1 \
  hagb/docker-atrust:latest
```

Verify both ports are listening:
```bash
nc -z -w 2 127.0.0.1 1080 && echo "SOCKS5 OK"
nc -z -w 2 127.0.0.1 5901 && echo "VNC OK"
```

---

## Step 3: Complete One-Time VPN Login via VNC

Ask the user to authenticate inside the container:
1. Open macOS Screen Sharing (`Cmd + K` in Finder, or `open vnc://127.0.0.1:5901`).
2. Enter the VNC password set in `PASSWORD`.
3. In the containerized VPN client UI, enter the target VPN portal URL (e.g. `https://vpn.example.edu`) and complete login/MFA.

---

## Step 4: Configure Scoped SSH Routing (`~/.ssh/config`)

Add dedicated host aliases and a wildcard prefix so **only** matching intranet hosts use the container's SOCKS5 proxy via macOS built-in `nc`:

```sshconfig
Host target-host
  HostName <target_intranet_ip>
  User <username>
  ProxyCommand nc -X 5 -x 127.0.0.1:1080 %h %p
  ServerAliveInterval 60

# Wildcard for additional hosts in the same intranet
Host intranet-*
  ProxyCommand nc -X 5 -x 127.0.0.1:1080 %h %p
  ServerAliveInterval 60
```

- **Ad-hoc connection to a new IP** without editing `~/.ssh/config`:
  ```bash
  ssh -o "ProxyCommand=nc -X 5 -x 127.0.0.1:1080 %h %p" <user>@<ip>
  ```
- **Single-command HTTP/HTTPS access** inside that intranet:
  ```bash
  curl --proxy socks5h://127.0.0.1:1080 http://<intranet_ip>:<port>/...
  ```

---

## Step 5: Verify Isolation & Connectivity

1. **Check host network is unaffected**:
   ```bash
   dscacheutil -q host -a name example.com
   ```
2. **Check container proxy & SSH handshake**:
   ```bash
   nc -z -w 2 127.0.0.1 1080
   ssh -v -o BatchMode=yes -o ConnectTimeout=8 -o StrictHostKeyChecking=accept-new target-host true
   ```
   Seeing `Remote protocol version 2.0` confirms end-to-end reachability through the isolated VPN container.
3. **Container recovery (for subsequent sessions)**:
   - If `127.0.0.1:1080` is not listening, run `~/.orbstack/bin/docker start isolated-vpn`.
   - If the VPN session inside the container expired, ask the user to reconnect via `vnc://127.0.0.1:5901`.

---

## Troubleshooting: Cleaning Up a Previously Installed Host aTrust on macOS

If the user previously installed native macOS aTrust and it broke host DNS, routes, or Chrome policies, have them run:
```bash
sudo /Library/sangfor/SDP/aTrust.app/Contents/Resources/shell/aTrustStop.sh
sudo plutil -remove LocalNetworkAccessAllowedForUrls "/Library/Managed Preferences/com.google.Chrome.plist"
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```
