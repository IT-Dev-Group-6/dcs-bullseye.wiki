# Community Host Setup

How to join the platform as a community host and let your DCS server be managed via Discord.

---

## Before You Start

1. **Install DCS World Dedicated Server**
   Download from the Eagle Dynamics website.

2. **Run DCS server at least once**
   Launch it, let it reach the main menu or start a mission, then close it.
   This creates the Saved Games profile the installer needs.

---

## Install the Agent

Get your invite code from the server admin via Discord — they will send you the complete install command via `/dcs invite`. It looks like this:

```powershell
$f="$env:TEMP\install-agent.ps1"; iwr -UseBasicParsing https://your-orchestrator-url/install/install.ps1 -OutFile $f; powershell -ExecutionPolicy Bypass -File $f -InviteCode XXXX-XXXX-XXXX-XXXX -OrchestratorUrl https://your-orchestrator-url
```

Run the exact command the admin sends you — don't modify the URL or invite code.

The installer handles everything automatically:
- Downloads and installs the DCS Agent
- Creates your Active Missions folder
- Sets up the frp tunnel back to the central server
- Registers your host so it appears in Discord
- Installs the DCS Lua status hook (enables live player/mission info)

---

## Mission Files

Your Active Missions folder is created automatically at:
```
C:\Users\[you]\Saved Games\[DCS profile]\Active Missions\
```

Drop `.miz` files here and they will show up in `/dcs mission`. If the folder already exists, the installer leaves it and its contents untouched. You can also upload missions directly from Discord via `/dcs upload`.

---

## After Install

- Your server appears in Discord and can be controlled via `/dcs start`, `/dcs stop`, etc.
- The DCSAgent and tunnel services start automatically on Windows boot.
- **Restart DCS after install** so the Lua status hook activates (enables live player/mission info in the status embed).

---

## Updating the Agent

If the server admin pushes an update, run this in **PowerShell as Administrator**:

```powershell
$f="$env:TEMP\install-agent.ps1"; iwr -UseBasicParsing https://your-orchestrator-url/install/install.ps1 -OutFile $f; powershell -ExecutionPolicy Bypass -File $f -Update
```

This pulls the latest agent code and restarts the service. No re-registration needed.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Host shows offline in Discord | Check that `DCSAgentTunnel` service is running in `services.msc` |
| Commands fail with "host not found" | The frp tunnel may have dropped — restart the `DCSAgentTunnel` service |
| Player count not showing | Restart DCS so the Lua status hook activates |
| Agent won't start after update | Check `C:\ProgramData\DCSAgent\config.json` for valid JSON |
