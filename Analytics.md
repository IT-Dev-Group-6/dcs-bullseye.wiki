# Analytics

The analytics system automatically tracks player activity across all managed DCS servers.

## How It Works

The agent on each Windows host polls DCS every 60 seconds and compares the current state to the previous poll. When it detects a change, it pushes events to the orchestrator:

| Event | Trigger |
|-------|---------|
| `player_join` | A pilot name appears that wasn't there last poll |
| `player_leave` | A pilot name is gone that was there last poll |
| `mission_start` | The active mission name changed |

Events are stored in the orchestrator's SQLite database and available immediately via the bot commands.

---

## Commands

### `/dcs stats [instance] [period]`

Server-wide analytics. Filters:
- **instance** — leave blank for all servers combined, or pick one
- **period** — `7d` (default), `30d`, or `all`

**Shows:**
- **Sessions** — total player join events in the period
- **Unique Players** — distinct pilot names seen
- **Missions Played** — distinct missions people actually played on
- **Top Players** — top 5 pilots by session count
- **Top Missions** — top 5 missions by sessions
- **Top Maps** — top 5 maps by sessions
- **Peak Hours** — top 8 most active hours as a bar chart (EST and PST)

### `/dcs register <dcs_name>`

Links your Discord account to your DCS pilot name. Only needs to be done once.

> Your DCS name is **case-sensitive** — use it exactly as it appears in-game on the player list.

### `/dcs mystats [period]`

Your personal stats based on your registered pilot name. Response is **ephemeral** (only you see it).

**Shows:**
- Sessions, Missions Played, Maps Played
- Favourite Mission and Favourite Map
- Your personal peak hours (EST and PST)

---

## Storage

Analytics events are stored in the `analytics_events` table in the orchestrator's SQLite database. Each event records:

- `timestamp` — UTC ISO8601
- `host_id` — which host it came from
- `instance_id` — which DCS instance (service name)
- `event_type` — `player_join`, `player_leave`, or `mission_start`
- `player_name` — pilot name (join/leave events)
- `mission_name` — active mission at the time
- `map` — theater name

---

## Notes

- Data starts accumulating immediately once the agent is running — no backfill of historical sessions
- The agent silently skips analytics if `orchestrator_url` or `host_id` are not set in its config (backwards compatible with manually-configured installs)
- Peak hours use fixed UTC-5 (EST) and UTC-8 (PST) offsets — no daylight saving adjustment
