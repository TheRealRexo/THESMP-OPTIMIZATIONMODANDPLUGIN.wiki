# FAQ

Frequently asked questions, troubleshooting tips, and known issues.

---

## General

### Q: What exactly does this mod do?
**A:** It reduces server CPU load by having capable client machines process some of the work that would normally happen on the server's main thread. It also adds a Hypixel-style floating health display so the server doesn't have to render bossbars for every player.

### Q: Does this give me an unfair advantage?
**A:** No. The mod offloads *server* work to *your* machine. You're helping the server, not gaining combat advantages. Health numbers are visible to everyone equally. There is no speed boost, ESP, or damage modification.

### Q: Will this work on servers other than THE SMP?
**A:** Only if the other server runs the companion `BedWarsOptimizer` plugin. The mod is entirely dependent on the plugin for functionality. Server admins interested in adapting this for their own BedWars servers should review the [Development Guide](Development-Guide).

### Q: Is this approved by Mojang?
**A:** No. This is a community project, not affiliated with Mojang or Microsoft. It operates within standard Minecraft multiplayer conventions (plugin channels, client-side rendering).

---

## Installation

### Q: I installed the mod but nothing happens — why?
**A:** The most common reasons:
1. The server doesn't have the companion plugin installed
2. The mod version doesn't match the plugin version
3. You're on Fabric but downloaded the Forge JAR (or vice versa)

Check the server console for `[BWOpt] Registering with server — cpu: X, threads: Y`. If you don't see it, the mod isn't connecting.

### Q: I keep getting kicked when I join. What do I do?
**A:** You're likely running the wrong version. Ensure:
- Your mod JAR version matches the plugin version exactly (both `v1.1.0`)
- You downloaded the **Fabric** build (not Forge/NeoForge/Quilt)
- The file is actually in your `.minecraft/mods/` folder

Run `/bwopt version` in-game to check.

### Q: Can Bedrock (Windows 10/Console/Mobile) players use this?
**A:** Bedrock players do **not** need the mod. They connect through Geyser/Floodgate and are handled entirely server-side. They will see the server's normal health bars.

### Q: Does this require any client resource packs?
**A:** No. Everything is rendered programmatically via Minecraft's font/renderer APIs. Zero external assets required.

---

## Performance

### Q: Will this reduce my FPS?
**A:** Generally no. The mod's overhead is minimal — it processes offloaded tasks on a separate thread pool and renders text overlays occasionally. Most users report **net positive FPS** because the server runs smoother and sends fewer updates.

### Q: My internet lag gets worse when I enable this. Why?
**A:** Offload packets are small (< 4KB typically), but during very high-load scenarios they're sent more frequently. If you're on a slow connection, consider setting `max-offload-per-tick: 20` or disabling offload entirely.

### Q: How much RAM does the mod use?
**A:** Approximately 50–150 MB additional, depending on the number of offloaded tasks. The health display uses negligible memory (a few KB for cached packets).

### Q: Does this conflict with Sodium, Phosphor, or other optimization mods?
**A:** No. The mod works alongside all major optimization mods. It complements them rather than replacing any functionality. In fact, the combination often yields better results because the server-side pressure is also reduced.

---

## Configuration

### Q: How do I change the CPU threshold?
**A:** Edit `plugins/BedWarsOptimizer/config.yml` and change:
```yaml
offload:
  client-cpu-threshold: 0.4   # Lower to allow weaker clients
```
Then run `/bwopt reload`. Note: lowering the threshold means less capable clients will receive work, which could cause their FPS to drop.

### Q: Can I disable the health display completely?
**A:** Yes:
```yaml
health-display:
  enabled: false
```
Run `/bwopt reload`. Players will fall back to the default server bossbars.

### Q: Can I make the server NOT kick people without the mod?
**A:** Yes, for testing purposes:
```yaml
enforcement:
  kick-no-mod: false
```
This allows mod-less Java players to join, but they won't benefit from offloading or the health display.

### Q: Where do I find the config file?
**A:** After starting the server with the plugin installed, it's at:
```
<path-to-server>/plugins/BedWarsOptimizer/config.yml
```

---

## Troubleshooting

### Problem: Server console shows "Plugin failed to enable"

**Possible causes:**
1. Running on Vanilla Minecraft (needs Paper/Spigot)
2. Java version too old (need Java 21+)
3. Another plugin conflicts with the `bedwars:` channel prefix

**Fixes:**
```bash
java -version   # Should say 21.x.x or higher
# Switch to Paper if on Vanilla
./paperclip.jar # Download from papermc.io
```

---

### Problem: Mod registers but no health display appears

**Checklist:**
- [ ] Plugin version is ≥ 1.1.0
- [ ] `health-display.enabled` is `true` in config.yml
- [ ] You're looking at yourself (the mod only renders YOUR health, not others')
- [ ] Run `/bwopt status` and confirm health display shows as ENABLED

---

### Problem: Clients get "registration failed" errors

**Cause:** The mod and plugin versions don't match, or protocol negotiation fails.

**Fix:**
1. Ensure both are built from the same commit/tag
2. Check server console for `Unsupported protocol version: X`
3. Rebuild both from source if binaries were mixed

---

### Problem: Offload doesn't seem to help — server still lags

**Diagnose with:**
```
/bwopt status
/bwopt stats
```

Look for:
- **"Capable clients: 0"** → No modded clients connected, or all have CPU < threshold
- **"Hot entities: 0"** → Profiler hasn't identified anything yet (wait 30+ seconds)
- **"Load factor: 0.1"** → Server isn't actually under pressure; offload won't trigger until load > 0.5

**Solutions:**
- Lower `client-cpu-threshold` to include more clients
- Increase `entity-sample-size` to find more hotspots
- Set `profile-mode: FIXED` with a shorter interval if ADAPTIVE isn't triggering fast enough

---

### Problem: Bedrock players can't connect after enabling the plugin

**Cause:** Geyser may conflict if its own channel registrations overlap.

**Fix:**
1. Ensure Geyser is installed AND configured before the optimizer plugin
2. Check that Floodgate is also installed if you want Bedrock player detection
3. Verify `floodgate-offload-enabled: true` is set appropriately

---

### Problem: Health numbers appear in wrong positions

**Adjust the offset:**
```yaml
health-display:
  render-offset-y: 0.7   # Higher = further above head
  render-scale: 0.8      # Smaller text
```

Values outside `0.0–2.0` for scale or `-1.0–2.0` for offset may look strange. Test iteratively.

---

## Known Issues

| Issue | Severity | Status | Workaround |
|-------|----------|--------|------------|
| Health display flickers on first join | Low | Accepted | Wait 1–2 seconds after joining; cache warms up |
| Very old CPUs (< 4 cores) crash on registration | Medium | Fixed in v1.1.1 | Update mod; or raise `client-cpu-threshold` to 0.8 |
| Fabric 1.21.x + OptiFine clash | High | Investigated | Use Fabric + sodium/fabric-api instead of OptiFine |
| Multiple BedWars worlds cause duplicate profiling | Low | Won't fix | Each world has its own profiler instance intentionally |
| Chat scan misses entities logged after whitespace | Low | Accepted | Server will improve log format in future release |

---

## Still Need Help?

- **Discord:** Join [THE SMP Discord](https://discord.com/invite/xvxYN2F3vb) and post in the support channel
- **GitHub Issues:** [Report bugs](https://github.com/TheRealRexo/THESMP-OPTIMIZATIONMODANDPLUGIN/issues)
- **Wiki:** Browse [Architecture](Architecture) and [Packet Reference](Packet-Reference) for deep dives
