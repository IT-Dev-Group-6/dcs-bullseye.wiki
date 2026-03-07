# Network Overview

## Architecture

```
  Your Discord Server
         │
         │  slash commands
         ▼
  ┌─────────────────┐
  │   Discord Bot   │         ← runs on the VPS
  └────────┬────────┘
           │  REST API (internal, localhost)
           ▼
  ┌─────────────────┐
  │  Orchestrator   │         ← runs on the VPS
  └────────┬────────┘
           │  frp tunnel (outbound from Windows, localhost only on VPS)
           ▼
  ┌─────────────────┐
  │   DCS Agent     │         ← runs on each Windows DCS machine
  └────────┬────────┘
           │  Windows service control (NSSM)
           ▼
  ┌─────────────────┐
  │   DCS Server    │         ← the actual game server process
  └─────────────────┘
```

---

## The VPS (Central Hub)

The VPS is the only machine that needs to be publicly reachable. It runs:

- **Orchestrator** — REST API that stores host/instance records, relays commands to agents, ingests analytics
- **Discord Bot** — receives slash commands and talks to the orchestrator
- **frp server** — accepts tunnel connections from Windows machines

The VPS does not run DCS. It only routes commands and stores configuration.

---

## The Windows DCS Machine

Each Windows machine runs:

- **DCS World** — the game server
- **DCS Agent** — lightweight REST API that controls DCS (start/stop/mission load/etc.) and pushes analytics
- **frp client** — maintains a persistent outbound tunnel to the VPS

The Windows machine does **not** need a public IP or open inbound firewall ports for management. It reaches out to the VPS, not the other way around.

---

## The frp Tunnel

The frp tunnel is how the orchestrator on the VPS reaches the agent on the Windows machine.

**How it works:**
1. When the Windows machine boots, the frp client connects outbound to the VPS on port `7000`
2. This creates a persistent reverse tunnel — the VPS gets a local port (e.g. `localhost:8800`) that forwards to the agent's REST API
3. The orchestrator calls `localhost:8800` to send commands — traffic never leaves the VPS

**What the tunnel carries:**
- Control commands — start, stop, restart, mission load, log fetch, etc.
- Mission files (upload/download) and log bundles

**What the tunnel does NOT do:**
- DCS game traffic does not go through the tunnel — players connect directly to the Windows machine
- The tunnel cannot be used to access the Windows desktop or file system — it only exposes the agent's REST API
- The tunnel is not a VPN — only the agent port is forwarded, bound to `localhost` on the VPS

**If the tunnel drops:**
The agent keeps DCS running normally. Players already in-server are unaffected. The bot shows the host as offline and commands fail until the tunnel reconnects automatically.

---

## Player Connectivity

Players connect **directly** to the Windows machine — the VPS and tunnel are not involved in game traffic.

```
  Player ──────────────────────────────► Windows DCS Machine
                 (direct connection)       port 10308 (game)
```

The Windows machine needs its DCS game ports open in the firewall/router as normal.

---

## Security

- The tunnel uses token authentication — only frp clients with the correct token can connect
- The agent REST API requires an API key on every request — generated uniquely per host at registration
- Tunnel ports are bound to `localhost` on the VPS — not reachable from the internet
- The install one-liner requires a single-use invite code — each code registers one host only

---

## Capacity

Supports up to **100 community hosts** (frp ports `8800–8899`). Expandable by adjusting the port range in the frp server config.
