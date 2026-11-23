# Commands & Permissions

All commands are prefixed with `/bwopt` (configurable via `commands.prefix`). This page covers every command and its required permission nodes.

---

## Command Reference

### `/bwopt status`

Shows a summary of current server state, profiling stats, and connected clients.

```
[BedWarsOptimizer] === Status Report ===
Profile mode:     ADAPTIVE
TPS:              19.8 / 20.0
Load factor:      0.34
Registered clients: 12 / 45 players
Capable clients:     8 (CPU ≥ 0.6)
Offloaded items/tick: ~200
Hot entities:        23
Hot tile entities:   7
Health display:      ENABLED (interval: 2 ticks)
```

**Permission:** `bwopt.command.status` (granted to all by default)

---

### `/bwopt reload`

Reloads `config.yml` without restarting the server. Existing profiler data is preserved.

```
[BedWarsOptimizer] Reloading configuration...
[BedWarsOptimizer] New profile mode: FIXED → ADAPTIVE
[BedWarsOptimizer] Configuration reloaded successfully.
```

**Permission:** `bwopt.command.reload` (operators only)

---

### `/bwopt reset`

Clears all accumulated profiling data. Hot entity/tile lists are reset. Useful after map changes or config tuning.

```
[BedWarsOptimizer] Profiling data cleared.
[BedWarsOptimizer] Restarting profiler cycle...
```

**Permission:** `bwopt.command.reset` (operators only)

---

### `/bwopt stats`

Shows per-client offload statistics — how many tasks each client has processed and their average response time.

```
[BedWarsOptimizer] === Client Offload Stats ===
Player           | CPU Cap | Tasks | Avg(ms) | Total(ms)
-----------------+---------+-------+---------+----------
Steve_123        |    1.00 |   847 |    12.3 |   10418
Alex_Builder     |    0.90 |   623 |    15.1 |    9407
Notch_Fan        |    0.70 |   412 |    18.9 |    7786
```

**Permission:** `bwopt.command.stats` (operators + players with `bwopt.self-stats`)

Players can run this without arguments to see **their own** contribution:
```
[BWOpt] Your contribution: 847 tasks completed, avg 12.3ms per task
```

---

### `/bwopt hotentities`

Prints the current list of detected hot entities to chat or console.

```
[BWOpt] Hot Entities (top 10):
  #1: Villager @ world:-100,64,200 — avg 2.3ms (profiled 47 times)
  #2: Zombie @ world:-50,64,150 — avg 1.8ms (profiled 38 times)
  #3: Hopper @ world:0,32,-80 — avg 1.2ms (profiled 29 times)
  ...
```

**Permission:** `bwopt.command.hotentities` (operators only)

---

### `/bwopt version`

Prints the plugin version and compares it against the mod version registered for the caller.

```
[BedWarsOptimizer] Plugin version: v1.1.0
[BedWarsOptimizer] Your mod version: v1.1.0 ✓ Match
```

If mismatched:
```
[BedWarsOptimizer] Plugin version: v1.1.0
[BedWarsOptimizer] Your mod version: v1.0.0 ✗ Mismatch — please update!
```

**Permission:** `bwopt.command.version` (all players)

---

### `/bwopt kick <player>`

Forcefully kicks a specific player. Useful for emergency situations.

```
/bwopt kick Steve_123
```

Logs the action to console and shows the kicked player a reason message.

**Permission:** `bwopt.command.kick` (operators only)

---

### `/bwopt whitelist <add|remove|list>`

Manage a temporary whitelist of players who are exempt from mod enforcement (e.g., admins testing).

```
/bwopt whitelist add AdminUser
/bwopt whitelist remove AdminUser
/bwopt whitelist list
```

Whitelisted players bypass the grace period but are still subject to other plugin features.

**Permission:** `bwopt.command.whitelist` (operators only)

---

## Permission Nodes Summary

| Permission | Default | Description |
|------------|---------|-------------|
| `bwopt.*` | — | Grants all BedWarsOptimizer permissions |
| `bwopt.command.status` | ✅ All players | View server status report |
| `bwopt.command.reload` | ❌ Operators | Reload configuration |
| `bwopt.command.reset` | ❌ Operators | Clear profiling data |
| `bwopt.command.stats` | ✅ Operators | View per-client offload stats |
| `bwopt.self-stats` | ✅ All players | See your own contribution stats |
| `bwopt.command.hotentities` | ❌ Operators | Print hot entity list |
| `bwopt.command.version` | ✅ All players | Check version compatibility |
| `bwopt.command.kick` | ❌ Operators | Force-kick a player |
| `bwopt.command.whitelist` | ❌ Operators | Manage mod-enforcement whitelist |

### PEX / LuckPerms Example

To grant all non-operator players status access but keep admin commands restricted:

```yaml
# LuckPerms
lp user default permission set bwopt.command.status true
lp user default permission set bwopt.self-stats true
lp user default permission set bwopt.command.version true
lp group operator permission set bwopt.* true
```

---

## Chat Events

The plugin also broadcasts informational messages to chat when relevant events occur:

| Event | Message |
|-------|---------|
| Server starts profiling | `[BWOpt] Profiler started in ADAPTIVE mode` |
| Mod-less player joins (with grace period) | `[BWOpt] <name> joined (no mod) — grace period: 30s` |
| Grace period expires, player kicked | `[BWOpt] <name> kicked — BedWarsOptimizer mod required (v1.1.0)` |
| Client registers | `[BWOpt] <name> registered — cpu: 1.0, threads: 16` |
| Geyser offload triggered | `[BWOpt] Geyser offload activated — load: 0.92, bedrock: 5` |

All chat messages respect the server's tab-complete and filtering settings.
