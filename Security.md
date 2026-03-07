# Security

## Auth Model

| Layer | Method |
|-------|--------|
| Discord → Bot | Discord slash command (native Discord auth) |
| Bot → Orchestrator | `X-API-Key` header (master API key) |
| Orchestrator → Agent | `X-API-Key` + HMAC-SHA256 signed headers |
| Agent → Orchestrator (analytics) | `X-Host-Id` + `X-Agent-Key` headers |
| Community host install | Single-use invite code (expires in 1–168 hours) |

---

## HMAC Replay Protection

Every request from the orchestrator to an agent is signed:

- `X-Timestamp` — Unix timestamp (must be within 60s of agent clock)
- `X-Nonce` — random UUID (rejected if seen before within the window)
- `X-Signature` — HMAC-SHA256 over `METHOD\npath\ntimestamp\nnonce`

The agent validates all three on every request. Replayed or tampered requests are rejected with 401.

---

## Rate Limiting / Auth Abuse

Both the orchestrator and agent track failed authentication attempts per IP:

- **5 failed attempts** within 5 minutes → **429 lockout** for 5 minutes
- Uses `hmac.compare_digest` for timing-safe key comparison

---

## Mission File Security

All file operations (upload, download, delete) go through path sanitization:

- Rejects path traversal sequences (`../`, `..\\`)
- Rejects path separators in filenames
- Enforces `.miz` extension only
- Enforces max upload size (default 100 MB)

---

## Audit Logging

Every action command (start, stop, restart, mission load, etc.) is logged to the `audit_logs` table in the orchestrator database with:

- Actor (Discord user ID)
- Action and instance
- Timestamp
- Job outcome (queued → succeeded/failed)

---

## Installer Security

- Install script is downloaded over HTTPS — HTTP is rejected at runtime
- `agent.zip` SHA256 is verified before extraction
- The install one-liner uses a download-then-execute pattern (not `irm | iex`)
- Each invite code is single-use and expires

---

## Tunnel Security

- frp tunnel uses token authentication — only clients with the correct token can connect
- Tunnel ports are bound to `localhost` on the VPS — never exposed to the internet
- The tunnel only forwards the agent's REST API port — no shell, desktop, or file system access
