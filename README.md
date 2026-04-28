# Headroom Dashboard

A single-file static dashboard for the local [headroom](https://github.com/chopratejas/headroom) LLM proxy container.

Polls `http://localhost:8787/stats` and `http://localhost:8787/health` every 5 seconds to show:

- Lifetime tokens saved, $ saved, request count, average compression %
- Current session input/output tokens and savings
- Per-model breakdown (Opus, Haiku, Sonnet, etc.)
- Live tail of the last 25 requests with timestamps, token counts, and latency
- Proxy uptime, version, backend

## Usage

1. Make sure the headroom container is running on port 8787:
   ```powershell
   docker ps --filter name=headroom
   ```
   If it isn't:
   ```powershell
   docker run -d --name headroom --restart unless-stopped -p 8787:8787 ghcr.io/chopratejas/headroom:latest
   ```

2. Open `index.html` in any modern browser. Double-click works.

That's it. No build step, no install, no server.

## How it works

The dashboard is a single HTML file with vanilla JavaScript — no dependencies, no framework. It uses `fetch()` against the headroom proxy's REST endpoints. Headroom returns CORS headers (`access-control-allow-origin: null`) that permit `file://` origins, so opening the HTML directly works.

Toggle auto-refresh off if you want to inspect a snapshot. "Refresh now" forces an immediate poll.

## Endpoints used

| Endpoint | Purpose |
|---|---|
| `GET /health` | Liveness, version, backend, uptime |
| `GET /stats` | Lifetime savings, current-session totals, recent requests, per-model cost |

Direct links (rendered as raw JSON) are at the bottom of the dashboard.

## Customization

Edit constants at the top of the `<script>` block in `index.html`:

```js
const PROXY = "http://localhost:8787";
const REFRESH_MS = 5000;
```
