# isolated-vpn-ssh

[English](./README.md) | 简体中文

一个面向 macOS 的 Agent Skill（同时支持 **Antigravity**、**OpenAI Codex** 及其他支持 `SKILL.md` 规范的 AI 编程助手）：当你的本机已经处在某一个公司内网 / 企业 VPN / 托管 DNS 环境中，同时又需要通过 SSH 访问**另一个内网**中的主机（依赖深信服 **aTrust / EasyConnect** 等客户端）时，用容器隔离该 VPN，实现**仅指定 SSH 主机走代理，宿主机零干扰**。

## 为什么需要这个方案？

直接在 macOS 宿主机安装 aTrust / EasyConnect 等零信任 VPN 客户端，常常会导致：
- 强行注入覆盖整个 `10.0.0.0/8`、`198.18.0.0/16` 的系统路由，与原有公司 VPN 冲突；
- 与企业级 DNS 代理冲突，导致 macOS 系统 DNS（`mDNSResponder`）解析失效、浏览器断网；
- 篡改浏览器系统级策略文件（如 `/Library/Managed Preferences/com.google.Chrome.plist`）。

本 Skill 将第二套 VPN 隔离在 **OrbStack / Docker** 容器内，仅向宿主机本地暴露一个 SOCKS5 代理端口（`127.0.0.1:1080`），并通过 `~/.ssh/config` 的 `ProxyCommand` 将流量精确限定在目标 SSH 主机上。

## 架构示意

```text
macOS 宿主机（原有 VPN / 浏览器 / DNS 完全不受影响）
  │
  ├── 其他所有常规流量 ──▶ 宿主机原有网络 / 主 VPN
  │
  └── ssh target-host（ProxyCommand nc -X 5 -x 127.0.0.1:1080 %h %p）
        │
        ▼
  Docker / OrbStack 容器（hagb/docker-atrust）
        │  [容器内部独立虚拟网卡、路由与 DNS]
        ▼
  目标内网服务器（SSH）
```

## 让 AI 自动下载并安装本 Skill 的提示词

你不需要手动复制文件，直接把下面对应的提示词发给 **Antigravity** 或 **Codex** 即可：

- **发给 Antigravity：**
  > 请从 `https://github.com/Klein1349/isolated-vpn-ssh` 下载 `SKILL.md`（直链：`https://raw.githubusercontent.com/Klein1349/isolated-vpn-ssh/main/SKILL.md`），保存到我的 Antigravity 全局 Skill 目录 `~/.gemini/config/skills/isolated-vpn-ssh/SKILL.md`。安装完成后，按照里面的步骤帮我部署容器隔离的 VPN 并配置目标内网主机的 SSH。

- **发给 OpenAI Codex：**
  > 请从 `https://github.com/Klein1349/isolated-vpn-ssh` 下载 `SKILL.md`（直链：`https://raw.githubusercontent.com/Klein1349/isolated-vpn-ssh/main/SKILL.md`），安装到我的 Codex 全局 Skill 目录 `~/.agents/skills/isolated-vpn-ssh/SKILL.md`（如旧版 Codex 需要则同步一份到 `~/.codex/skills/isolated-vpn-ssh/SKILL.md`）。装好后请启用 `$isolated-vpn-ssh`，帮我完成隔离 VPN 容器和 SSH 代理配置。

---

## 手动安装 Skill

### 方式一：为 Antigravity 配置（全局生效）

```bash
mkdir -p ~/.gemini/config/skills/isolated-vpn-ssh
curl -fsSL https://raw.githubusercontent.com/Klein1349/isolated-vpn-ssh/main/SKILL.md \
  -o ~/.gemini/config/skills/isolated-vpn-ssh/SKILL.md
```

### 方式二：为 OpenAI Codex 配置（全局或项目级）

Codex 默认自动扫描 `~/.agents/skills/<skill-name>/SKILL.md`（同时也向后兼容旧版的 `~/.codex/skills/` 路径）：

```bash
# 全局安装（推荐，对本机所有仓库生效）
mkdir -p ~/.agents/skills/isolated-vpn-ssh
curl -fsSL https://raw.githubusercontent.com/Klein1349/isolated-vpn-ssh/main/SKILL.md \
  -o ~/.agents/skills/isolated-vpn-ssh/SKILL.md

# 可选：如果你使用的是仅识别旧路径的 Codex 版本，可同步一份到 ~/.codex/skills
mkdir -p ~/.codex/skills/isolated-vpn-ssh
cp ~/.agents/skills/isolated-vpn-ssh/SKILL.md ~/.codex/skills/isolated-vpn-ssh/SKILL.md
```

- **项目级配置（可选）**：也可以将文件放到任意代码仓库的 `.agents/skills/isolated-vpn-ssh/SKILL.md`，仅对该仓库生效。
- **在 Codex 中验证与触发**：新开一个 Codex 会话（或输入 `/skills` 查看是否已加载），之后既可以直接用自然语言描述需求自动触发，也可以显式输入 `$isolated-vpn-ssh` 调用。

---

## 使用 Docker Compose 快速启动

1. 修改 `docker-compose.yml` 中的 `PASSWORD` 为自定义的 VNC 密码。
2. 启动容器：
   ```bash
   docker compose up -d
   ```
3. 使用 macOS 自带的“屏幕共享”打开 `vnc://127.0.0.1:5901`，在容器内完成一次 VPN 登录。
4. 在 `~/.ssh/config` 中为目标主机添加配置：
   ```sshconfig
   Host target-host
     HostName <目标内网IP>
     User <用户名>
     ProxyCommand nc -X 5 -x 127.0.0.1:1080 %h %p
     ServerAliveInterval 60
   ```
5. 直接执行 `ssh target-host` 连接；如后续有同内网其他主机，按 `Host intranet-*` 规则扩展或临时加 `-o "ProxyCommand=nc -X 5 -x 127.0.0.1:1080 %h %p"` 即可。
