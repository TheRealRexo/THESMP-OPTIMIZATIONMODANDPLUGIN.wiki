# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [v1.1.0] — 2026-06 (Current)

### Added
- **Health display system** — Server sends per-player `HealthDisplayPacket` containing health, max health, absorption, and formatting; client renders number + hearts above each player's head
- **Geyser/Floodgate offload support** — When server is under heavy load and Bedrock players are present, Geyser processing work can be offloaded to capable Java clients
- **Config option** `health-display-interval-ticks` — Controls how frequently health packets are sent (default: 2 ticks / 100ms)
- **Config option** `compact-low-health` — Shows whole numbers (`8`) when HP ≤ 10, decimals (`10.5`) otherwise
- **Client-side thread pool** — Background executor service (`cores/2` threads) for processing offloaded tasks without blocking the render thread
- **Plugin channel `bedwars:health_display`** — New protocol channel for health data transmission
- **Plugin channel `bedwars:register`** extended with CPU capability handshake
- **`/bwopt stats` command** — Per-client offload statistics (tasks completed, avg response time)
- **`/bwopt hotentities` command** — Prints current detected hotspot entities to chat/console
- **`/bwopt whitelist` command** — Manage temporary mod-enforcement exemptions

### Changed
- **Protocol version bumped to 2** — Full rewrite of packet formats for health display and dynamic offload
- **Ping equalization removed** — The old latency compensation feature was unreliable and has been replaced by the new health display system
- **Offload strategy improved** — Tasks are now distributed proportionally to each client's CPU capability rather than evenly
- **Profiling threshold lowered** — Hot entity detection sensitivity increased from 200µs to 100µs average
- **Mod enforcement grace period configurable** — Now controlled by `enforcement.grace-period-seconds` (default 30s)

### Fixed
- Race condition in concurrent client map updates during simultaneous disconnects
- Health display rendering at wrong Y offset when player is swimming or falling
- Missed registration when joining mid-game (now registers on every join event)
- Tile entity profiling crashing on worlds without chunk generators

### Deprecated
- `PingEqualizerManager` class — kept as stub for backward compatibility; no longer functional
- Protocol version `1` — fully deprecated; clients must use v2

---

## [v1.0.0] — 2026-05

### Added
- Initial release of THE SMP BedWars Optimization Mod
- **Dynamic client-side load offloading** — Server profiles entity/tile CPU usage and distributes work to capable clients
- **CPU capability estimation** — Mod reports its estimated CPU power (based on core count) on join
- **Adaptive profiling mode** — Increases sampling frequency when TPS drops below threshold
- **Fixed profiling mode** — Constant-rate sampling regardless of server state
- **Hot entity logging** — Chat/console output listing the top CPU-consuming entities
- **Mod enforcement** — Kicks Java players without the mod after a grace period
- **Cross-loader builds** — Fabric, Forge, NeoForge, and Quilt variants
- **Compression support** — GZIP compression for offload packets via config option

### Changed
- None (initial release)

### Fixed
- None (initial release)

---

## [Unreleased]

### Planned (next release)
- Client-side pathfinding precomputation as an offloadable task type
- Visual indicator in HUD showing "offload contribution %" 
- Configurable health display colors (e.g., red at low HP, green at full)
- Separate JAR for plugin (already exists) — unify build pipeline
- Web dashboard for real-time server health monitoring
- Unit tests for `Profiler`, `LoadReportManager`, and `ClientComm`
