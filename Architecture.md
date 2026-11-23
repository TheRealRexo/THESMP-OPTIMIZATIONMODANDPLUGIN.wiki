# Architecture

This page explains the internal architecture of the BedWars Optimizer system — both the server plugin and the client mod — and how they interact.

---

## System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     BEDWARS SERVER                          │
│                                                             │
│  ┌──────────────┐  ┌──────────────────┐  ┌──────────────┐ │
│  │   Profiler   │  │  LoadReportMgr   │  │ HealthDispMgr│ │
│  │ (CPU profile)│──│ (hotspot agg.)   │──│ (send pkts)  │ │
│  └──────┬───────┘  └────────┬─────────┘  └──────┬───────┘ │
│         │                   │                    │         │
│  ┌──────▼───────┐  ┌────────▼─────────┐  ┌──────▼───────┐ │
│  │  ModEnforcer │  │   ClientComm     │  │  Profiler    │ │
│  │ (enforce/kick│  │ (task dispatch)  │  │ (tile/Tesla) │ │
│  └──────┬───────┘  └────────┬─────────┘  └──────────────┘ │
│         │                   │                              │
│         └────────┬──────────┘                              │
│                  ▼                                         │
│        ┌──────────────────┐                               │
│        │  Plugin Channels │                               │
│        │ bedwars:register │◄──────────────────────────────┼──► CLIENT MOD
│        │ bedwars:offload  │                                │
│        │ bedwars:health_  │                                │
│        │  display         │                                │
│        └──────────────────┘                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Server-Side Components

### 1. `Profiler` — CPU Hotspot Detection

Runs on a scheduled Bukkit task. Every N ticks it:

1. Iterates all worlds and collects candidate entities based on config flags
2. Samples up to `entity-sample-size` entities (shuffled to avoid bias)
3. For each sampled entity, measures simulated CPU cost using weight factors per type:
   - Villager: ×3.0, Wither/Dragon: ×5.0, Shulker/Ravager: ×4.0
   - Monsters: ×1.5, Items: ×2.0, Minecart: ×1.0
4. Also profiles tile entities (hoppers, spawners, redstone blocks, signs) if enabled
5. Merges results into running averages; marks entities/tiles as "hot" when avg > 100µs (entities) or 50µs (tiles) over ≥3 samples

Hot entities/tiles are reported to `LoadReportManager`.

**Profiling modes:**
- `OFF` — profiling disabled entirely
- `FIXED` — constant sample rate regardless of load
- `ADAPTIVE` — increases sampling frequency when TPS drops

---

### 2. `LoadReportManager` — Aggregation & Thresholds

Collects hotspot reports from the Profiler every `poll-interval-seconds` and computes:

- **Server load factor** = weighted blend of current TPS deficit, RAM %, and total entity count
- **Hot entity / hot tile lists** — sorted by average CPU time, limited to top 50

These values drive two decisions:
- Whether to trigger offload (load > threshold)
- How much work to assign per client (scaled by load factor)

---

### 3. `ClientComm` — Task Dispatch Orchestrator

Three scheduled tasks run in parallel:

| Task | Trigger | Action |
|------|---------|--------|
| `pollAndOffload` | Every `poll-interval-seconds` | Select capable clients, compute share, queue work |
| `pollAndSendHealth` | Every `health-display-interval-ticks` ticks | Send `HealthDisplayPacket` to each player whose client has the mod |
| `pollGeyserOffload` | Every 5 seconds | If under pressure AND bedrock players present → offload some Geyser work |

Work splitting formula:
```
sharePerClient = maxOffloadPerTick / capableClients.size()
boostedShare   = sharePerClient * (1.0 + serverLoadFactor)
per-client cap  = sharePerClient + boostedShare (capped by already-assigned counter)
```

---

### 4. `HealthDisplayManager` — Per-Player Health Packets

Polls online players every N ticks. For each Java client with the mod:

1. Reads `player.getHealth()`, `getMaxHealth()`, `getAbsorptionAmount()`
2. Sends a `HealthDisplayPacket` only if health changed (>0.01) OR interval elapsed
3. Rate-limits to avoid flooding the network

The packet tells each client to render health **over themselves**, not over other players. This eliminates server-side bossbar rendering per player.

---

### 5. `ModEnforcer` — Join Validation

On every connect event:

1. Detects if the player is Java or Bedrock (via Floodgate API if available)
2. Java players: checks registered mod version against plugin version — mismatch or missing → kick after grace period
3. Bedrock players: always allowed, no enforcement

Tracks connected clients in a `ConcurrentHashMap<UUID, ClientInfo>` with CPU capability estimates.

---

## Client-Side Components

### 1. Auto-Registration (`ClientOffloadManager.registerWithServer`)

On `join game`, immediately sends a registration packet over `bedwars:register`:
```
v=2&plugin=BedWarsOptimizer&type=client_register&cpu=<capability>&threads=<cores>
```

CPU capability is estimated as:
- 16+ cores → 1.0
- 8–15 cores → 0.9
- 6–7 cores → 0.7
- 4–5 cores → 0.5
- <4 cores → 0.3

Clients below `client-cpu-threshold` (default 0.6) are excluded from offload.

---

### 2. Background Thread Pool

A fixed thread pool of `max(2, cores/2)` threads processes offloaded tasks. Tasks arrive via the `bedwars:offload` channel and run independently of the render thread.

---

### 3. Local Health Rendering (`HealthDisplayManager`)

Receives `HealthDisplayPacket` messages and stores them in a `ConcurrentMap<UUID, PlayerHealth>`. During the render loop (every frame):

1. Looks up cached health for the target UUID
2. Formats: integer health number + heart string (♥ full, ♡ empty)
3. Draws the string via an overlay callback (`IHeartBarRenderer`) at Y ≈ player eye level

Rendering uses `GLStateManager` texture blending with color coding:
- Red for low health (< 10 HP)
- Green/yellow for normal
- White for absorption hearts

---

### 4. Chat Log Integration

Optionally scans chat for the server's built-in "hot entities" log format (`[HOT_ENTITY] #N: <type> @ <x>,<y>,<z> — <ms>ms/total:<ms>ms`) and extracts CPU data into `BWOptimizerData.HotEntity` objects for display in-game.

---

## Data Flow Summary

```
Profiler → LoadReportManager → ClientComm → Plugin Channel → Client Mod
                                                                              │
                                                                         Thread Pool
                                                                              │
                                                     HealthDisplayPacket ◄────┘
                                                              │
                                                      Render Loop
                                                              │
                                                      Chat Overlay / Heart Bar
```

---

## Version Compatibility Matrix

| Plugin Version | Mod Minimum | Mod Recommended | Notes |
|---------------|-------------|-----------------|-------|
| v1.1.0 | v1.1.0 | v1.1.0 | First stable release with health display + Geyser offload |
| v1.0.0 | v1.0.0 | v1.0.0 | Ping equalization (removed in v1.1.0) |

Mismatched versions will trigger the mod enforcement kick.
