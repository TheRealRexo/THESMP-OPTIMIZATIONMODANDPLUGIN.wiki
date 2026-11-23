# Packet Reference

This document describes the custom Minecraft plugin channel protocol used between the server plugin and the client mod. Understanding these packets is essential for debugging, custom integrations, and development.

---

## Channel Names

| Channel | Direction | Purpose |
|---------|-----------|---------|
| `bedwars:register` | Client → Server | Player registration handshake |
| `bedwars:health_display` | Server → Client | Per-player health data packet |
| `bedwars:offload` | Server → Client | CPU work assignment packet |

All channels use **UTF-8 encoded key=value strings** as payload. No binary serialization is used — everything is human-readable in Wireshark/tcpdump.

---

## 1. `bedwars:register` (Client → Server)

Sent once per login. Payload format:

```
v=<version>&plugin=<plugin_name>&type=<packet_type>[&key=value ...]
```

### Packet Types

#### `client_register` — Initial Registration

```
v=2&plugin=BedWarsOptimizer&type=client_register&cpu=1.0&threads=16&mc_version=1.21.1
```

| Field | Type | Description |
|-------|------|-------------|
| `v` | int | Protocol version (currently `2`) |
| `plugin` | string | Must be `BedWarsOptimizer` |
| `type` | string | `client_register` |
| `cpu` | double | Estimated CPU capability (0.0–1.0) |
| `threads` | int | Physical/thread count of client CPU |
| `mc_version` | string | Reported Minecraft version (e.g. `1.21.1`) |

**Server response:** None. The server silently records the client info. If the version doesn't match, the enforcer handles kicking separately.

---

## 2. `bedwars:health_display` (Server → Client)

Sent periodically to each registered Java client. Payload format:

```
v=2&plugin=BedWarsOptimizer&type=health_display&uuid=<uuid>&health=<val>&max=<val>&absorption=<n>&hearts=<0\|1>&number=<0\|1>&format=<fmt>&heart_count=<n>
```

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `v` | Yes | Protocol version (`2`) |
| `plugin` | Yes | Must be `BedWarsOptimizer` |
| `type` | Yes | `health_display` |
| `uuid` | Yes | UUID of the player whose health is being displayed (the receiving client's own player) |
| `health` | Yes | Current health in half-hearts (0.0–20.0) |
| `max` | Yes | Maximum health in half-hearts (normally 20.0) |
| `absorption` | Yes | Absorption heart points (golden hearts × 2) |
| `hearts` | Yes | `1` = show heart icons, `0` = number only |
| `number` | Yes | `1` = show numeric value, `0` = hearts only |
| `format` | Yes | `XX` for whole numbers, `XX.X` for one decimal |
| `heart_count` | Yes | Number of full hearts (ceiling of health/2), used for rendering loop |

### Example

A player with 10.5 HP, max 20.0, no absorption, showing both number and hearts:

```
v=2&plugin=BedWarsOptimizer&type=health_display&uuid=550e8400-e29b-41d4-a716-446655440000&health=10.5&max=20.0&absorption=0&hearts=1&number=1&format=XX.X&heart_count=6
```

A player with low health (8 HP) using compact format:

```
v=2&plugin=BedWarsOptimizer&type=health_display&uuid=550e8400-e29b-41d4-a716-446655440000&health=8.0&max=20.0&absorption=0&hearts=1&number=1&format=XX&heart_count=4
```

### Rate Limiting

The server sends one packet per player per interval. Default interval is 2 ticks (100ms at 20 TPS). Packets are only sent when health has changed by > 0.01 or the interval has elapsed since the last send.

---

## 3. `bedwars:offload` (Server → Client)

Sent when the server has profiling data and/or computational work to distribute. Payload format:

```
v=2&plugin=BedWarsOptimizer&type=offload&task_id=<id>&timestamp=<ms>&count_entities=<n>&count_tiles=<n>&entities=<csv>&tiles=<csv>
```

### Fields

| Field | Required | Description |
|-------|----------|-------------|
| `v` | Yes | Protocol version (`2`) |
| `plugin` | Yes | Must be `BedWarsOptimizer` |
| `type` | Yes | `offload` |
| `task_id` | Yes | Unique integer ID for this offload batch (monotonically increasing) |
| `timestamp` | Yes | Server wall-clock timestamp in milliseconds since epoch |
| `count_entities` | Yes | Number of hot entities in the `entities` field |
| `count_tiles` | Yes | Number of hot tiles in the `tiles` field |
| `entities` | Yes | Comma-separated hot entity definitions (see format below) |
| `tiles` | Optional | Comma-separated hot tile definitions (see format below) |

### Entity Definition Format

Each entity in the CSV is pipe-delimited:

```
entity_id|type|x,y,z|cpu_time_ms|task
```

Example:
```
1001|VILLAGER|-100,64,200|2.3|ai_pathfind
1002|ZOMBIE|-50,64,150|1.8|target_selector
1003|ITEM|0,32,-80|0.5|tick_update
```

| Segment | Description |
|---------|-------------|
| `entity_id` | Numeric entity unique ID from the server |
| `type` | Bukkit entity type name (e.g. `VILLAGER`, `ZOMBIE`, `ITEM`) |
| `x,y,z` | Coordinates as integers |
| `cpu_time_ms` | Average CPU time measured by profiler (milliseconds) |
| `task` | Suggested processing task: `ai_pathfind`, `target_selector`, `tick_update`, `collision_check`, `render_cull` |

### Tile Definition Format

Each tile in the CSV is pipe-delimited:

```
world|x,y,z|type|cpu_time_ms
```

Example:
```
world|-100,42,200|HOPPER|1.2
world|-100,42,201|REDSTONE_COMPARATOR|0.8
```

### Task Processing on the Client

On receipt, the mod's `ClientOffloadManager`:

1. Validates `task_id` is within expected range
2. Parses each entity/tile entry
3. Submits processing tasks to the background thread pool
4. For each entity: simulates a lightweight computation proportional to `cpu_time_ms`
5. Logs completion with timing:
   ```
   [BWOpt] Task 42 completed in 8ms by client Steve_123
   ```

**Note:** The actual "work" performed is synthetic (lightweight math proportional to the reported CPU time). In future versions, this may evolve into real computation sharing (e.g., client-side pathfinding precomputation).

---

## Protocol Version History

| Version | Changes |
|---------|---------|
| `1` | Original ping-equalization protocol (deprecated in v1.1.0) |
| `2` | Current protocol — health display + dynamic offload + Geyser support |

Clients and servers must agree on protocol version `2`. Mismatches are handled gracefully (clients auto-negotiate down or log warnings).

---

## Debugging Tips

### Inspect packets in-game

Enable debug logging on the server:

```yaml
# In config.yml
debug: true
```

Or run:
```
/bwopt status
```

### Capture raw packets (server-side)

```bash
# On Linux/Mac, watch the plugin channel traffic
ncat -lvp 25565 | strings | grep -i "bedwars"
```

### Verify protocol compliance

Every valid packet MUST start with `v=2&plugin=BedWarsOptimizer&type=`. Malformed packets are silently ignored by both sides.
