# VPS Setup

How to install DCS Bullseye on a fresh Linux VPS. This is the first step — once the VPS is running, use [[Community Host Setup]] to connect Windows DCS machines to it.

---

## Requirements

- Debian or Ubuntu VPS (Ubuntu 22.04+ recommended)
- Root access
- Python 3.11+
- Ports **8888** (orchestrator) and **7000** (frp) open in your firewall
- A Discord bot token and server ID (from the [Discord Developer Portal](https://discord.com/developers/applications))
- A domain with HTTPS configured if you want community host support (see note below)

---

## Install

```bash
curl -sSL https://raw.githubusercontent.com/TylerDOC1776/dcs-bullseye/main/scripts/install-vps.sh -o install-vps.sh
bash install-vps.sh
```

The script will prompt you for:

| Prompt | Description |
|--------|-------------|
| VPS public IP or domain | Used in invite links sent to community hosts |
| Orchestrator public URL | Full URL agents will reach (e.g. `https://yourdomain.com`) |
| Discord bot token | From the Discord Developer Portal |
| Discord guild ID | Right-click your server → Copy Server ID |
| Bot channel ID | Channel where `/dcs` commands are accepted |
| Status channel ID | Channel for the live status embed |
| Events channel ID | Channel for alerts (status changes, crash loops) |
| Operator role name | Role that can run server control commands (default: `DCS Operator`) |
| Admin role name | Role that can reboot/update hosts (default: `DCS Admin`) |

Secrets (API key, frp token) are generated automatically.

---

## What Gets Installed

| Component | Location |
|-----------|----------|
| Orchestrator | `/opt/dcs-platform/orchestrator/` |
| Discord bot | `/opt/dcs-platform/discord-bot/` |
| Install static files | `/opt/dcs-platform/install/` (agent.zip, install.ps1) |
| Orchestrator config | `/etc/dcs-orchestrator.json` |
| Bot env | `/etc/dcs-discord-bot.env` |
| frp server config | `/etc/frp/frps.toml` |
| Data (SQLite DB) | `/var/lib/dcs-platform/orchestrator.db` |

Three systemd services are created and enabled:
- `frps` — frp reverse proxy server
- `dcs-orchestrator` — FastAPI orchestrator
- `dcs-discord-bot` — Discord bot

---

## After Install

1. Verify the bot is online in Discord
2. Use `/dcs invite` in Discord to generate an invite code for your Windows DCS host
3. Send the invite command to your Windows machine and follow [[Community Host Setup]]

---

## Updating

To pull the latest code and restart all services:

```bash
bash install-vps.sh --update
```

This re-syncs the orchestrator and bot code, rebuilds `agent.zip`, updates the SHA256 hash in the bot config, and restarts all three services. No reconfiguration needed.

---

## HTTPS Note

Community host installs require the orchestrator URL to use HTTPS (the Windows installer enforces this). If you're using a plain IP on HTTP, the platform works internally but community hosts won't be able to register.

To add HTTPS:
1. Point a domain at your VPS
2. Install nginx and certbot: `apt install nginx certbot python3-certbot-nginx`
3. Obtain a certificate: `certbot --nginx -d yourdomain.com`
4. Proxy port 443 → 8888 in nginx
5. Update the `public_url` field in `/etc/dcs-orchestrator.json` and `INSTALLER_BASE_URL` in `/etc/dcs-discord-bot.env`
6. Restart: `systemctl restart dcs-orchestrator dcs-discord-bot`

---

## Firewall

```bash
# UFW example
ufw allow 8888/tcp   # orchestrator (external access)
ufw allow 7000/tcp   # frp server (Windows agents connect here)
```

The orchestrator's agent tunnel ports (8800–8899) are bound to `localhost` only — they don't need to be open in the firewall.
