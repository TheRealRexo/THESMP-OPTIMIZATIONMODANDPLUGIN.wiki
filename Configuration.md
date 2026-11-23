# Configuration Reference

All configuration lives in `plugins/BedWarsOptimizer/config.yml`. This page documents every option with defaults and recommendations.

---

## Table of Contents

- [Profiling Settings](#profiling-settings)
- [Offload Settings](#offload-settings)
- [Health Display Settings](#health-display-settings)
- [Geyser / Floodgate Settings](#geyser--floodgate-settings)
- [Mod Enforcement Settings](#mod-enforcement-settings)
- [Command Settings](#command-settings)
- [Full Default Config](#full-default-config)

---

## Profiling Settings

Controls how the server identifies CPU-hot entities and tile entities.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `profile-mode` | String | `"ADAPTIVE"` | `OFF` disables profiling. `FIXED` uses a constant interval. `ADAPTIVE` increases frequency when TPS drops. |
| `fixed-profile-interval-ticks` | Int | `20` | Tick interval when in `FIXED` mode. |
| `adaptive-min-interval-ticks` | Int | `10` | Fastest interval when TPS is critical (in `ADAPTIVE` mode). |
| `adaptive-max-interval-ticks` | Int | `60` | Slowest interval when server is healthy (in `ADAPTIVE` mode). |
| `entity-sample-size` | Int | `200` | Maximum entities sampled per profiling cycle. |
| `tile-sample-size` | Int | `100` | Maximum chunks whose tile entities are inspected. |
| `profile-villagers` | Boolean | `true` | Profile villager AI paths and workstations. |
| `profile-monsters` | Boolean | `true` | Profile hostile mobs (zombies, skeletons, creepers, spiders, wither, ender dragon). |
| `profile-animals` | Boolean | `false` | Profile passive animals (pigs, cows, chickens, sheep). Rarely worth profiling. |
| `profile-items` | Boolean | `true` | Profile dropped items (tick updates, collision checks). |
| `profile-redstone` | Boolean | `true` | Profile redstone components (repeaters, comparators, dust, observers). |
| `profile-hoppers` | Boolean | `true` | Profile hoppers (item transfer logic is expensive). |
| `profile-mob-spawners` | Boolean | `true` | Profile mob spawners (spawn calculations every tick). |
| `profile-signs` | Boolean | `false` | Profile signs (rarely hot, but can be in heavy-chat areas). |
| `hot-entity-threshold-ms` | Double | `0.1` | Average CPU time (ms) above which an entity is considered "hot". |
| `hot-tile-threshold-ms` | Double | `0.05` | Average CPU time (ms) above which a tile entity is considered "hot". |

### Recommendations

- **Small server (< 20 players):** Keep defaults. `entity-sample-size: 100` may be sufficient.
- **Large server (> 50 players):** Increase `entity-sample-size` to `300–500`. Consider enabling `profile-animals`.
- **Redstone-heavy maps:** Enable `profile-redstone` and raise `tile-sample-size` to `200`.
- **Resource-conscious setup:** Disable `profile-items` and `profile-signs` if not needed.

---

## Offload Settings

Controls dynamic work distribution to client machines.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `offload-enabled` | Boolean | `true` | Master switch for dynamic load offloading. |
| `poll-interval-seconds` | Int | `5` | How often (seconds) to recalculate the offload schedule. |
| `client-cpu-threshold` | Double | `0.6` | Minimum CPU capability (0.0–1.0) for a client to receive work. 0.6 ≈ 6+ cores. |
| `max-offload-per-tick` | Int | `50` | Base number of items/entities offloaded per capable client per tick. Scaled up by load factor. |
| `enable-packet-compression` | Boolean | `true` | Compress offload packets with GZIP before sending (reduces bandwidth). |
| `max-packet-size-bytes` | Int | `65536` | Hard limit on serialized packet size. Larger payloads are split. |

### CPU Capability Estimation

The mod estimates capability based on physical CPU cores:

| Cores | Capability | Meets Threshold (0.6)? |
|-------|-----------|----------------------|
| ≥ 16 | 1.0 | ✅ |
| 8–15 | 0.9 | ✅ |
| 6–7  | 0.7 | ✅ |
| 4–5  | 0.5 | ❌ |
| < 4  | 0.3 | ❌ |

To lower the bar for weaker machines, set `client-cpu-threshold: 0.4`. To ensure only powerful clients get work, set it to `0.8`.

---

## Health Display Settings

Controls the Hypixel-style health number + hearts overlay.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `health-display-enabled` | Boolean | `true` | Master switch. |
| `health-display-interval-ticks` | Int | `2` | Send a health packet every N ticks (2 = 100ms at 20 TPS). |
| `show-hearts` | Boolean | `true` | Render ♥ / ♡ icons alongside the number. |
| `show-number` | Boolean | `true` | Render the numeric health value. |
| `compact-low-health` | Boolean | `true` | Show whole numbers (e.g. `8`) when health ≤ 10, decimals otherwise (e.g. `10.5`). |
| `render-offset-y` | Double | `0.5` | Vertical offset of the display above the player's head (in blocks). |
| `render-scale` | Double | `1.0` | Font scale multiplier (`0.5` = half size, `2.0` = double). |

> **Note:** The client mod has no configuration file. All health display behavior is controlled server-side via these settings. The mod simply receives and renders whatever the server sends.

---

## Geyser / Floodgate Settings

Settings for handling Bedrock Edition players and offloading Geyser work.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `floodgate-offload-enabled` | Boolean | `true` | Allow offloading Geyser-processing work to capable Java clients under pressure. |
| `floodgate-offload-threshold` | Double | `0.8` | Server load factor at which Geyser offload begins (0.0–1.0). |
| `floodgate-offload-interval-ticks` | Int | `100` | How often (ticks) to check whether Geyser offload is needed. |

### How It Works

When `floodgate-offload-enabled: true`:
1. The server monitors overall load factor
2. If load exceeds `floodgate-offload-threshold` AND there are active Bedrock players:
   - One capable Java client per tick receives a `GeyserOffloadPacket`
   - That client performs synthetic processing to simulate what Geyser would do
   - Results are sent back to the server
3. If no capable Java clients are available, Bedrock processing remains entirely server-side

This is a **best-effort** feature — it helps under moderate load but won't solve severe bottlenecks alone.

---

## Mod Enforcement Settings

Controls which players are allowed to join and what happens when they don't have the mod.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `kick-no-mod` | Boolean | `true` | Kick Java players who don't have the mod after the grace period. |
| `grace-period-seconds` | Int | `30` | Time (seconds) before kicking mod-less Java players. Gives them time to install. |
| `require-exact-version` | Boolean | `true` | If true, require exact version match between mod and plugin. |
| `allow-dev-builds` | Boolean | `false` | If true, allow joining with any mod version ≥ required. |
| `display-kick-message` | Boolean | `true` | Show a custom kick reason explaining why the player was disconnected. |

### Kick Message Format

When `display-kick-message: true`, kicked players see:
```
[BedWarsOptimizer] You need the BedWars Optimizer mod (v1.1.0) installed to join this server.
Install it from: <download-link>
Grace period ended.
```

---

## Command Settings

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `command-prefix` | String | `"bwopt"` | The command alias. Use `/bwopt status` etc. |
| `command-self-stats` | Boolean | `true` | Allow players to run `/bwopt stats` to see their own contribution. |

---

## Full Default Config

Copy this block into `plugins/BedWarsOptimizer/config.yml`:

```yaml
# ============================================================
# BedWarsOptimizer v1.1.0 — Configuration
# ============================================================

# ----- PROFILING -----
profiler:
  mode: "ADAPTIVE"                           # OFF | FIXED | ADAPTIVE
  fixed-interval-ticks: 20
  adaptive-min-ticks: 10
  adaptive-max-ticks: 60
  entity-sample-size: 200
  tile-sample-size: 100
  profile-villagers: true
  profile-monsters: true
  profile-animals: false
  profile-items: true
  profile-redstone: true
  profile-hoppers: true
  profile-mob-spawners: true
  profile-signs: false
  hot-entity-threshold-ms: 0.1
  hot-tile-threshold-ms: 0.05

# ----- DYNAMIC OFFLOAD -----
offload:
  enabled: true
  poll-interval-seconds: 5
  client-cpu-threshold: 0.6
  max-offload-per-tick: 50
  enable-packet-compression: true
  max-packet-size-bytes: 65536

# ----- HEALTH DISPLAY -----
health-display:
  enabled: true
  send-interval-ticks: 2
  show-hearts: true
  show-number: true
  compact-low-health: true
  render-offset-y: 0.5
  render-scale: 1.0

# ----- GEYSER / FLOODGATE -----
floodgate:
  offload-enabled: true
  offload-threshold: 0.8
  offload-interval-ticks: 100

# ----- MOD ENFORCEMENT -----
enforcement:
  kick-no-mod: true
  grace-period-seconds: 30
  require-exact-version: true
  allow-dev-builds: false
  display-kick-message: true

# ----- COMMANDS -----
commands:
  prefix: "bwopt"
  self-stats: true
```

---

## Applying Changes Without Restart

After editing `config.yml`, reload without restarting the server:

```
/bwopt reload
```

The server will log:
```
[BedWarsOptimizer] Configuration reloaded.
[BedWarsOptimizer] New profile mode: ADAPTIVE
[BedWarsOptimizer] New health display interval: 2 ticks
```

> **Warning:** Some settings (like `profile-mode` and `entity-sample-size`) take effect on the next profiling cycle. Others (like `kick-no-mod`) apply immediately.
