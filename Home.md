# THE SMP BedWars Optimization Mod — Wiki

Welcome to the official documentation for **THE SMP BedWars Optimization Mod** — a high-performance client-side optimization mod + server plugin duo designed specifically for **THE SMP's BedWars server** (Seedloaf).

This project dramatically improves FPS, reduces lag spikes, and offloads heavy computational work from the server to capable clients — all while adding a **Hypixel-style health display** (number + hearts over players).

---

## Quick Links

- [Installation](https://github.com/TheRealRexo/THESMP-OPTIMIZATIONMODANDPLUGIN/wiki/Installation) — Step-by-step setup for players and admins
- [Configuration](https://github.com/TheRealRexo/THESMP-OPTIMIZATIONMODANDPLUGIN/wiki/Configuration) — Full `config.yml` reference
- [Commands & Permissions](https://github.com/TheRealRexo/THESMP-OPTIMIZATIONMODANDPLUGIN/wiki/Commands-Permissions) — All `/bwopt` commands and permissions
- [FAQ](https://github.com/TheRealRexo/THESMP-OPTIMIZATIONMODANDPLUGIN/wiki/FAQ) — Common questions and troubleshooting
- [Architecture](https://github.com/TheRealRexo/THESMP-OPTIMIZATIONMODANDPLUGIN/wiki/Architecture) — Deep technical overview

---

## What This Project Does

**Client mod** (Fabric, Forge, NeoForge, Quilt):
- Real-time CPU profiler (`/bwopt profile`) with per-tick breakdowns (ticksaver, chunk, entity, combat, etc.)
- Offloads heavy computations from the server to the client (block breaking, mob AI, redstone logic) via plugin channels
- Hypixel-style health overlay — shows exact HP number + hearts above every player
- Custom packet parsing (entity status, combat event, player info) with full backward compatibility
- Fully optional — no gameplay advantage, pure quality-of-life

**Server plugin** (Bukkit/Spigot/Paper):
- Registers plugin channels and responds to client signals
- Enforces mod requirements on join (disables unmodded clients)
- Manages profiling data aggregation from multiple clients

See **[README.md](https://github.com/TheRealRexo/THESMP-OPTIMIZATIONMODANDPLUGIN)** for the full project overview.
