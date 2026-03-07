# Deployment

Reference for the production deployment. For community host setup, see [[Community Host Setup]].

---

## VPS (Linode)

**Services:**

| Service | Description |
|---------|-------------|
| `dcs-orchestrator` | systemd — FastAPI orchestrator on port 8888 |
| `dcs-discord-bot` | systemd — Discord bot |
| `frps` | frp server — accepts tunnel connections on port 7000, allocates ports 8800–8899 |

**Paths:**

| Path | Contents |
|------|----------|
| `/opt/dcs-platform/orchestrator/` | Orchestrator package + SQLite DB |
| `/opt/dcs-platform/discord-bot/` | Discord bot package |
| `/opt/dcs-platform/install/` | Static files served at `/install/` (agent.zip, install.ps1) |
| `/etc/dcs-discord-bot.env` | Bot environment variables |

**Deploying updates:**
```bash
scp discord-bot/cogs/dcs.py root@<VPS>:/opt/dcs-platform/discord-bot/cogs/dcs.py
ssh root@<VPS> "systemctl restart dcs-discord-bot"
```

---

## Windows Node

**Services (NSSM):**

| Service | Description |
|---------|-------------|
| `DCSAgent` | FastAPI agent on port 8787 |
| `DCSAgentTunnel` | frp client — maintains tunnel to VPS |
| `DCS-SouthernBBQ` etc. | One NSSM service per DCS instance |

**Paths:**

| Path | Contents |
|------|----------|
| `C:\dcs-platform\agent\` | Agent package + venv |
| `C:\ProgramData\DCSAgent\config.json` | Agent config (instances, API key, orchestrator URL) |

**Config fields:**

| Field | Description |
|-------|-------------|
| `api_key` | Agent API key (set at registration) |
| `orchestrator_url` | Orchestrator public URL (set at registration) |
| `host_id` | Host ID assigned by orchestrator (set at registration) |
| `instances` | List of DCS instances with paths and service names |

---

## Agent Config Notes

- Config is JSON at `C:\ProgramData\DCSAgent\config.json`
- Must be **UTF-8 without BOM** — PowerShell 5's `Set-Content -Encoding UTF8` adds a BOM; use `[System.IO.File]::WriteAllText` with `UTF8Encoding($false)` instead
- The agent reads encoding as `utf-8-sig` to tolerate BOM if present

---

## Bot Environment Variables

| Variable | Description |
|----------|-------------|
| `DISCORD_TOKEN` | Bot token |
| `GUILD_ID` | Discord server ID |
| `ORCHESTRATOR_URL` | Internal orchestrator URL (e.g. `http://127.0.0.1:8888`) |
| `ORCHESTRATOR_API_KEY` | Master API key |
| `BOT_CHANNEL_ID` | Channel where commands are accepted |
| `EVENTS_CHANNEL_ID` | Channel for status change and crash loop alerts |
| `STATUS_CHANNEL_ID` | Channel for the live status embed |
| `OPERATOR_ROLE` | Role name for operator access |
| `ADMIN_ROLE` | Role name for admin access |
| `DCS_REGISTRATIONS_FILE` | Path to `registrations.json` for player registration |
| `AGENT_ZIP_SHA256` | SHA256 of agent.zip — verified during community host install |
| `INSTALLER_BASE_URL` | Public base URL for install file delivery |
| `EXTERNAL_SERVERS` | JSON array of external servers shown in status embed |
| `AUTO_RESTART_EXCLUDE` | Comma-separated instance names excluded from daily auto-restart |

---

## systemd Notes

The discord-bot service uses `ProtectSystem=strict` — the filesystem is read-only for the process except for paths explicitly listed in `ReadWritePaths`. Current writable path:

```
ReadWritePaths=/opt/dcs-platform/orchestrator
```

This allows writing `registrations.json` there. If you need to write elsewhere, add it to the service unit and reload:

```bash
systemctl daemon-reload
systemctl restart dcs-discord-bot
```
