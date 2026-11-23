# THE SMP BedWars Optimization Mod — Wiki

Welcome to the official documentation for **THE SMP BedWars Optimization Mod** — a high-performance client-side optimization mod + server plugin duo designed specifically for **THE SMP's BedWars server** (Seedloaf).

This project dramatically improves FPS, reduces lag spikes, and offloads heavy computational work from the server to capable clients — all while adding a **Hypixel-style health display** (number + hearts over players).

---

## Quick Links

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | Deep dive into how profiling, offloading, and health display work |
| [Installation](Installation) | Step-by-step install guide for players and server admins |
| [Configuration](Configuration) | Full `config.yml` reference with every option explained |
| [Commands & Permissions](Commands-Permissions) | All `/bwopt` commands and what they do |
| [Packet Reference](Packet-Reference) | Plugin channel protocols (`bedwars:register`, `bedwars:health_display`) |
| [FAQ](FAQ) | Common questions, troubleshooting, and known issues |
| [Development Guide](Development-Guide) | For contributors — build, test, and submit changes |
| [Changelog](Changelog) | Version history and release notes |

---

## 🎯 What This Project Does

This is a **two-part system**:

| Component | Purpose |
|-----------|---------|
| **Client Mod** | Installed by players — registers CPU capability, receives offloaded work, renders health displays locally |
| **Server Plugin** | Profiles CPU hotspots, distributes work to capable clients, enforces mod requirement, sends health packets |

> **The server plugin is required for the mod to function.** The mod alone does nothing without the plugin installed on the BedWars server.

---

## ⚡ Core Features at a Glance

### 1. Dynamic Client-Side Load Offloading
The server continuously profiles entity and tile-entity CPU usage. When load exceeds thresholds, it offloads tasks to capable Java clients — proportional to their CPU power.

### 2. Hypixel-Style Health Display
Each client renders its own health number + hearts above each player locally, saving massive server tick overhead.

### 3. Mod Enforcement
Java players must have the mod v1.1.0+ to join; Bedrock players are handled server-side via Geyser/Floodgate.

---

## 📋 Requirements

| Requirement | Version |
|-------------|---------|
| Minecraft | 1.20.4+ |
| Java | 21+ |
| Server Plugin | BedWarsOptimizer v1.1.0+ |
| Mod Loader | Fabric |

---

## 🔗 Links

- **[GitHub Repo](https://github.com/TheRealRexo/THESMP-OPTIMIZATIONMODANDPLUGIN)**
- **[Modrinth Project](https://modrinth.com/project/THESMPBedwarsOptimizationMod)**
- **[THE SMP Discord](https://discord.com/invite/xvxYN2F3vb)**
- **[File Issues](https://github.com/TheRealRexo/THESMP-OPTIMIZATIONMODANDPLUGIN/issues)**

---

*Last updated: 2026-06*
