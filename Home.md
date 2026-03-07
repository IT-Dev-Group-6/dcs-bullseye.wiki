<img src="https://raw.githubusercontent.com/wiki/TylerDOC1776/dcs-bullseye/dcs-bullseyelogo.png" alt="DCS Bullseye" width="150">

# DCS Bullseye

DCS World server management platform — Discord bot + orchestrator + Windows agent.

Manage multiple DCS World dedicated servers from Discord with slash commands, automated restarts, mission management, analytics, and community host support.

---

## Pages

### Setup & Operations
- [[VPS Setup]] — Install the orchestrator and bot on a fresh Linux VPS
- [[Community Host Setup]] — Connect a Windows DCS machine to an existing platform
- [[Network Overview]] — Architecture, frp tunnel, player connectivity
- [[Deployment]] — Production deployment reference

### Using the Bot
- [[Bot Commands]] — All 17 `/dcs` commands with descriptions
- [[Analytics]] — Player stats, `/dcs stats`, `/dcs mystats`

### Reference
- [[Security]] — Auth model, replay protection, rate limiting
- [[Future Features]] — Planned and in-progress features

---

## Quick Architecture

```
Discord → Bot (VPS) → Orchestrator (VPS) → frp tunnel → Agent (Windows) → DCS
```

- **Orchestrator** — FastAPI hub on the VPS. Stores host/instance records, relays commands to agents, ingests analytics, serves SSE events.
- **Agent** — FastAPI service on each Windows DCS machine. Controls DCS via NSSM, pushes analytics, exposes REST API over the frp tunnel.
- **Discord Bot** — Slash command interface. Talks to the orchestrator. Posts status embeds, alerts, and notifications.
- **frp** — Reverse tunnel. Windows machines connect outbound to the VPS — no public IP or open ports needed on the Windows side.

