# Clock Synchronization World

Explore how network delay affects shared video playback. The Next.js app uses Socket.IO to estimate clock offsets and coordinate playback, cursors and reactions across clients.

## Run locally

```sh
git clone https://github.com/pumarogie/clock-synchronization-world.git
cd clock-synchronization-world
pnpm install --frozen-lockfile
pnpm dev
```

Use Node.js 22 or newer. Open [localhost:3000](http://localhost:3000) in two tabs, start playback in one and observe the other. Pause, seek and compare the clocks. Use the custom server started by `pnpm dev` for Socket.IO.

A single process runs without Redis. Set `REDIS_URL` to share events across instances. Capacity and synchronization accuracy depend on network conditions, room sizes and event frequency.

## Running multiple instances

See the [Compose services](docker-compose.yml), [Nginx routing](nginx-docker.conf) and [PM2 configuration](ecosystem.config.js). Use `docker compose up --build` for the local stack and `docker compose down` when finished.

## Configuration

### Environment Variables

| Variable      | Default                  | Description                |
| ------------- | ------------------------ | -------------------------- |
| `NODE_ENV`    | `development`            | Environment mode           |
| `PORT`        | `3000`                   | Server port                |
| `REDIS_URL`   | `redis://localhost:6379` | Redis connection URL       |
| `INSTANCE_ID` | Auto-generated           | Unique instance identifier |
| `HOSTNAME`    | `localhost`              | Server hostname            |

### Sync Configuration

Edit `app/hooks/useVideoSync.ts`:

```typescript
const SYNC_CONFIG = {
  SYNC_INTERVAL: 100, // Check sync every 100ms
  DRIFT_THRESHOLD_SEEK: 1.5, // Hard seek if >1.5s drift
  DRIFT_THRESHOLD_ADJUST: 0.05, // Rubber-band at 50ms drift
  MAX_SPEEDUP: 1.08, // Max 8% speedup
  MAX_SLOWDOWN: 0.92, // Max 8% slowdown
  USER_ACTION_COOLDOWN: 500, // Ignore sync 500ms after user action
};
```

### Rate Limits

Edit `lib/rateLimiter.ts`:

```javascript
const LIMITS = {
  cursor: { max: 20, windowMs: 1000 }, // 20/second
  reaction: { max: 5, windowMs: 1000 }, // 5/second
  sync: { max: 10, windowMs: 1000 }, // 10/second
  videoControl: { max: 10, windowMs: 1000 }, // 10/second
};
```

---

## WebSocket Events

### Client → Server

| Event           | Payload                      | Description             |
| --------------- | ---------------------------- | ----------------------- |
| `room:join`     | `roomId: string`             | Join a watch party room |
| `room:leave`    | —                            | Leave current room      |
| `video:play`    | —                            | Start video playback    |
| `video:pause`   | —                            | Pause video playback    |
| `video:seek`    | `time: number`               | Seek to position        |
| `cursor:move`   | `{ x, y }`                   | Update cursor position  |
| `reaction:send` | `{ emoji, x, y, videoTime }` | Send reaction           |
| `time:sync`     | `clientTimestamp`            | Request time sync       |
| `heartbeat`     | —                            | Keep connection alive   |

### Server → Client

| Event             | Payload                               | Description            |
| ----------------- | ------------------------------------- | ---------------------- |
| `user:self`       | `User`                                | Your user data         |
| `users:list`      | `User[]`                              | All users in room      |
| `room:joined`     | `{ roomId, room, videoState, users }` | Room join confirmation |
| `video:state`     | `VideoState`                          | Current video state    |
| `cursors:batch`   | `Cursor[]`                            | Batched cursor updates |
| `reactions:batch` | `Reaction[]`                          | Batched reactions      |
| `server:time`     | `timestamp`                           | Server time broadcast  |
| `error:ratelimit` | `{ action, retryIn }`                 | Rate limit error       |

---

## Time Sync Algorithm

This project implements an **NTP-style synchronization algorithm**:

```
Client                          Server
  │                               │
  │─────── T1 (send) ───────────►│
  │                               │ T2 (receive)
  │                               │ T3 (respond)
  │◄────── T4 (receive) ─────────│
  │                               │

Offset = ((T2 - T1) + (T3 - T4)) / 2
RTT = (T4 - T1) - (T3 - T2)
```

**Why it works:**

- Assumes symmetric network delays
- Averages forward and return delays
- Excludes server processing time from RTT
- Multiple samples are averaged for stability

---

## Video Sync Algorithm

Based on techniques used by **Teleparty** and **Discord**:

1. **Server is authoritative** — single source of truth for playback state
2. **Clients calculate expected position** using server time + elapsed time
3. **Drift detection** — compare expected vs actual position
4. **Correction strategy:**
   - `|drift| > 1.5s` → Hard seek to expected position
   - `|drift| > 50ms` → Rubber-band (speed up/slow down 5-8%)
   - `|drift| < 20ms` → Synced, normal playback

```typescript
// Simplified sync loop
const expectedPosition = serverTime + timeSinceUpdate + latencyCompensation;
const drift = expectedPosition - actualPosition;

if (Math.abs(drift) > 1.5) {
  video.currentTime = expectedPosition; // Hard seek
} else if (drift > 0.05) {
  video.playbackRate = 1.05; // Speed up to catch up
} else if (drift < -0.05) {
  video.playbackRate = 0.95; // Slow down
} else {
  video.playbackRate = 1.0; // Synced
}
```

---

## Manual checks

1. Open multiple browser tabs/windows
2. Each should show as a separate user
3. Play/pause video — all tabs should sync
4. Move cursor — should appear on other tabs
5. Send reactions — should appear everywhere
