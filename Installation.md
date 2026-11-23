# Installation

This guide walks through installing both the client mod and the server plugin.

---

## Prerequisites

| Item | Required Version |
|------|-----------------|
| Minecraft | 1.20.4+ |
| Java (server) | 21+ |
| Java (client) | 21+ (for running the mod) |
| Server | Paper 1.20.4+ (or compatible fork) |
| Geyser + Floodgate | Optional — for Bedrock support |

---

## Part 1 — Server Plugin (Admin)

### Step 1: Download

Download the latest release JAR from the [GitHub Releases page](https://github.com/TheRealRexo/THESMP-OPTIMIZATIONMODANDPLUGIN/releases) or compile from source (see [Development Guide](Development-Guide)).

### Step 2: Install

Place the JAR in your server's `plugins/` directory:

```bash
cp BedWarsOptimizer.jar path/to/server/plugins/
```

### Step 3: Start the Server

On first launch, the plugin generates its configuration:

```
plugins/
└── BedWarsOptimizer/
    ├── config.yml       ← edit this
    └── plugin.yml
```

### Step 4: Configure

Open `plugins/BedWarsOptimizer/config.yml` and adjust settings as needed. See [Configuration Reference](Configuration) for every option explained in detail.

Key options most admins will want to change:

```yaml
profile-mode: "ADAPTIVE"        # Try ADAPTIVE for best results
kick-no-mod: true               # Set false to allow mod-less Java players
floodgate-offload-enabled: true # Enable if you run Geyser
```

### Step 5: Restart & Verify

```bash
./restart-server.sh
```

Check the console output for:
```
[BedWarsOptimizer] BedWarsOptimizer v1.1.0 enabled — profiling: ADAPTIVE | offload: true | health-display: true | kick-no-mod: true
```

If you see errors, check that:
- Your Minecraft server version is 1.20.4+
- You're running Paper or a compatible fork
- The `bedwars:` plugin channels are registered (the plugin handles this automatically)

---

## Part 2 — Client Mod (Players)

### Step 1: Get the Correct Build

Go to the [GitHub Releases page](https://github.com/TheRealRexo/THESMP-OPTIMIZATIONMODANDPLUGIN/releases) or the [Modrinth project page](https://modrinth.com/project/THESMPBedwarsOptimizationMod).

Download the **Fabric** JAR matching your Minecraft version.

### Step 2: Install Fabric (if not already installed)

1. Download Fabric Installer from [fabricmc.net/use/installer](https://fabricmc.net/use/installer/)
2. Run the installer, select your Minecraft version
3. Launch the game once through the Fabric launcher to verify installation

### Step 3: Place the Mod

Put the downloaded JAR into your Fabric `mods` folder:

```
~/.minecraft/mods/
└── bedwars-optimizer-fabric-1.x.x.jar
```

### Step 4: Join the Server

Launch Minecraft → Multiplayer → add/connect to **THE SMP BedWars**.

You should see a console message:
```
[BWOpt] Registering with server — cpu: 1.0, threads: 16
```

That means the mod successfully registered. You're done!

---

## Verification Checklist

After setup, verify everything works:

| Check | Expected Result |
|-------|-----------------|
| Server console on startup | `[BWOpt] BedWarsOptimizer vX.X.X enabled` |
| Join with mod installed | No kick message; console shows registration |
| Join WITHOUT mod (Java) | Kicked after grace period (default 30s) if `kick-no-mod: true` |
| Bedrock player joins | Joins normally, no mod needed |
| Health numbers visible | See floating numbers/hearts over your character in-game |
| `/bwopt status` command | Shows profiler stats, registered clients, offload info |

---

## Troubleshooting

### "Plugin failed to enable" on server start
- Ensure server is Paper/spigot-compatible (not Vanilla)
- Check that `server.jar` name in `plugin.yml` matches your jar filename
- Verify Java 21+ is being used (`java -version`)

### Clients keep getting kicked even though they have the mod
- Make sure the mod version exactly matches the plugin version
- Check that both are rebuilt from the same commit/tag
- Review server console for registration errors

### Health display not showing
- Confirm `health-display-enabled: true` in config
- Ensure you're running the mod version that supports health display (v1.1.0+)
- Check client console for `[BWOpt] Health display manager initialized`

### Offload not happening
- Check `offload-enabled: true` in config
- Ensure client CPU capability meets threshold (default 0.6 → needs ≥6 cores)
- Look for `[BWOpt] Offloading ~N items to client ...` lines in server console

---

## Updating

When a new version is released:

1. Stop the server
2. Replace the old plugin JAR with the new one in `plugins/`
3. Restart the server (a fresh `config.yml` is generated only on first launch — existing configs are preserved)
4. Players should replace the mod JAR in their `mods/` folder and relaunch Minecraft

> **Warning:** Never mix a new plugin with an old mod (or vice versa). Always update both simultaneously.
