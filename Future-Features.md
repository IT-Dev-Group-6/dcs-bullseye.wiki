# Future Features

## Completed

| Feature | Notes |
|---------|-------|
| ✅ Player join/leave event tracking | Analytics pipeline — agent pushes events to orchestrator every 60s |
| ✅ Crash loop detection | 3 crashes within 10 minutes triggers a Discord alert |
| ✅ Player count history / analytics | `/dcs stats` — sessions, players, missions, maps, peak hours |
| ✅ Player self-service stats | `/dcs register` + `/dcs mystats` — personal stats per pilot |
| ✅ Per-player session duration tracking | Session pairing (join→leave) — avg and total time in `/dcs mystats`, avg in `/dcs stats` |

---

## Planned

| # | Feature | Difficulty | Notes |
|---|---------|------------|-------|
| 1 | Community host status in embed | Medium | Show external servers with richer info beyond TCP ping |
| 2 | Auto-update schedule | Medium | Run DCS update automatically at a configured time |
| 3 | Scheduled mission rotation | Medium | Auto-cycle through a mission playlist on a timer |
| 4 | Mission vote command | Hard | Let players vote to change the active mission via Discord |
| 5 | Player join/leave Discord notifications | Medium | Post when a pilot joins or leaves (with spam threshold) |
| 6 | Analytics data retention / pruning | Easy | Auto-delete events older than N days to keep DB small |
| 7 | `/dcs stats` trend comparison | Medium | Compare this week vs last week |
