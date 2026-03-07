# Bot Commands

All commands are under `/dcs` and must be used in the designated bot channel.

## Permissions

| Role | Access |
|------|--------|
| Everyone | `status`, `hosts`, `jobs`, `stats`, `mystats`, `register` |
| **DCS Operator** | All commands except `reboot` and `update` |
| **DCS Admin** | All commands including `reboot` and `update` |

Role names are configured by the admin via `OPERATOR_ROLE` and `ADMIN_ROLE` env vars.

---

## Server Control

### `/dcs status [instance]`
Shows the current status of one or all DCS instances — running/stopped, current mission, map, player count, and uptime. Leave the instance blank to see all at once.

### `/dcs start <instance>`
Starts a DCS server instance. Runs as a background job and reports when complete.

### `/dcs stop <instance>`
Stops a DCS server instance.

### `/dcs restart <instance>`
Restarts a DCS server instance.

### `/dcs restartall`
Restarts every instance that is currently running. Useful after uploading a new mission or pushing a config change across all servers.

---

## Missions

### `/dcs mission <instance> <filename>`
Loads a mission file and restarts the server. The filename autocompletes from the Active Missions folder.

### `/dcs upload <file>`
Uploads a `.miz` file from your computer directly to the Active Missions folder on the host. Drag and drop the file into Discord when prompted.

### `/dcs download <filename>`
Downloads a `.miz` file from the Active Missions folder. Sent as an ephemeral attachment (only you see it). 25 MB Discord limit applies.

### `/dcs delete <filename>`
Removes a mission from the Active Missions folder. The file is backed up to a `Backup_Missions` subfolder before deletion. Requires confirmation.

---

## Server Management

### `/dcs logs <instance>`
Fetches a log bundle from the DCS server and uploads it as a file. Useful for diagnosing crashes or mission errors.

### `/dcs password <instance> <password>`
Changes the multiplayer password for a DCS instance and restarts it. Response is ephemeral so the password is never shown in the channel.

### `/dcs resetpersist <instance>`
Backs up and clears persistence save files for an instance (carrier positions, warehouse states, etc.). Use to reset a campaign to its initial state. Requires confirmation.

### `/dcs minimize`
Minimizes DCS server windows on the host machine. Useful if someone needs to interact with the Windows desktop.

### `/dcs reboot <host>`
Reboots a specific Windows host machine. **DCS Admin only.** Requires confirmation. The machine comes back automatically — DCSAgent and tunnel services start on boot.

### `/dcs update <host>`
Stops all DCS servers on a host, runs the DCS World updater, then restarts them automatically. **DCS Admin only.** Requires confirmation. Takes 10–60 minutes depending on patch size.

---

## Analytics

### `/dcs stats [instance] [period]`
Server-wide analytics for the selected period (`7d`, `30d`, or all time — default 7 days).

Shows:
- Sessions, Unique Players, Missions Played
- Top Players (by session count)
- Top Missions (by sessions)
- Top Maps (by sessions)
- Peak Hours bar chart (EST and PST)

### `/dcs register <dcs_name>`
Links your Discord account to your DCS pilot name. Only needs to be done once. Name is case-sensitive — use it exactly as it appears in-game.

### `/dcs mystats [period]`
Your personal stats based on your registered DCS pilot name. Ephemeral (only you see it). Shows sessions, missions and maps played, favourite mission and map, and personal peak hours.

---

## Administration

### `/dcs hosts`
Lists all registered host machines, their agent connection status, and last seen time.

### `/dcs jobs [status]`
Lists the last 10 background jobs. Filter by `queued`, `running`, `succeeded`, or `failed`.

### `/dcs invite [host_name] [expires_in_hours]`
Generates a one-time invite code for a new community host. Response is ephemeral and includes the full PowerShell install command. Codes expire in 24 hours by default (max 7 days).

### `/dcs clear`
Deletes recent bot messages from the channel.

---

## Automatic Features

### Live Status Embed
A status embed is pinned in the status channel and refreshes automatically every 5 minutes. Shows all managed instances plus any external servers configured by the admin.

### Daily Restart
If a mission has been running for more than 48 hours, the server automatically restarts at **5:00 AM Eastern** to clear memory. Only triggers if the time threshold is met.

### Crash Loop Detection
If an instance crashes and restarts **3 or more times within 10 minutes**, the bot posts a **Crash loop detected** alert in the notification channel. Resets automatically when the instance recovers.

---

## Notes

- All server control commands run as **background jobs** — the bot reports when they complete or fail.
- `/dcs reboot`, `/dcs delete`, and `/dcs resetpersist` require a confirmation button before executing.
- The bot only responds in the configured bot channel. Commands elsewhere are silently ignored.
- Analytics data populates automatically once the agent has been running for at least one poll cycle (60 seconds).
