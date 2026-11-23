# Development Guide

Guidelines for contributing to the BedWars Optimizer project — building, testing, and submitting changes.

---

## Project Structure

```
THESMP-OPTIMIZATIONMODANDPLUGIN/
├── .github/
│   └── workflows/          # CI pipelines
├── .gitignore
├── Mod/                    # Client mod source code
│   ├── Loaders/            # Loader-specific wrappers
│   │   ├── Fabric/
│   │   ├── Forge/
│   │   ├── NeoForge/
│   │   └── Quilt/
│   ├── common/             # Shared client-side code
│   │   └── src/main/java/com/rexo/bedwars/clienthelper/
│   │       ├── BWOptimizerData.java      # Packet data classes
│   │       ├── ClientOffloadManager.java # Offload orchestration
│   │       ├── HealthDisplayManager.java # Health rendering
│   │       └── PingEqualizerManager.java # Deprecated stub (v1.1.0+)
│   ├── universal/          # Multi-loader asset files
│   └── build.gradle
├── Plugin/                 # Server plugin source code
│   └── src/main/java/com/rexo/bedwars/optimizer/
│       ├── BedWarsOptimizer.java       # Main plugin class
│       ├── Profiler.java               # CPU hotspot detection
│       ├── ProfilerConfig.java         # Config wrapper
│       ├── LoadReportManager.java      # Aggregation & thresholds
│       ├── ClientComm.java             # Task dispatch orchestrator
│       ├── HealthDisplayManager.java   # Per-player health packets
│       ├── ModEnforcer.java            # Join validation & kick logic
│       ├── OptimizerCommand.java       # /bwopt command handler
│       ├── ClientOffloadServer.java    # (internal utility)
│       └── BWOptimizerData.java        # Shared data structures
├── README.md
├── icon.png
└── LICENSE
```

---

## Prerequisites

| Tool | Minimum Version | Notes |
|------|----------------|-------|
| Java JDK | 21 | Required for compilation |
| Gradle | 8.x | Bundled via Gradle Wrapper |
| Git | 2.40+ | For cloning and PR workflow |
| IntelliJ IDEA / VS Code | — | Recommended IDEs |

---

## Building

### Clone the Repository

```bash
gh repo clone TheRealRexo/THESMP-OPTIMIZATIONMODANDPLUGIN
cd THESMP-OPTIMIZATIONMODANDPLUGIN
```

### Build the Server Plugin

```bash
cd Plugin
./gradlew build
```

Output: `Plugin/build/libs/BedWarsOptimizer-<version>.jar`

Copy to your test server:
```bash
cp build/libs/BedWarsOptimizer-*.jar /path/to/server/plugins/
```

### Build the Client Mod (Fabric)

```bash
cd ../Mod
./gradlew :fabric:build
```

Output: `Mod/Loaders/Fabric/build/libs/bedwars-optimizer-fabric-<version>.jar`

Install to your Minecraft `mods/` folder:
```bash
cp Loaders/Fabric/build/libs/bedwars-optimizer-fabric-*.jar ~/.minecraft/mods/
```

### Build All Loaders at Once

```bash
cd Mod
./gradlew build
```

This builds Fabric, Forge, NeoForge, and Quilt variants into their respective `Loaders/*/build/libs/` directories.

---

## Testing

### Quick Smoke Test (Plugin)

1. Start a Paper 1.20.4+ server
2. Drop the JAR into `plugins/`
3. Start the server — verify console output:
   ```
   [BedWarsOptimizer] BedWarsOptimizer v1.1.0 enabled
   ```
4. Join as a player and run:
   ```
   /bwopt status
   /bwopt version
   ```

### Quick Smoke Test (Mod)

1. Launch Minecraft 1.20.4+ with Fabric
2. Place the JAR in `mods/`
3. Connect to a server running the plugin
4. Check client console for:
   ```
   [BWOpt] Registering with server — cpu: 1.0, threads: 16
   [BWOpt] Health display manager initialized
   ```

### Stress Test (Optional)

To simulate high-load conditions for testing:

```yaml
# Temporarily set in config.yml
profiler:
  mode: "FIXED"
  fixed-interval-ticks: 1        # Every tick — maximum profiling
  entity-sample-size: 500
offload:
  max-offload-per-tick: 200
  poll-interval-seconds: 1
```

Spawn many entities (villagers, items, hoppers) and observe TPS stability.

---

## Code Conventions

### Java Style

- **4-space indentation** (no tabs)
- **Line length:** max 120 characters
- **Naming:**
  - Classes: `PascalCase` (`ClientOffloadManager`)
  - Methods/fields: `camelCase` (`handleHealthDisplay`)
  - Constants: `UPPER_SNAKE_CASE` (`REGISTRATION_CHANNEL`)
- **Logging:** Use SLF4J via Bukkit's logger where available, `System.out.println` sparingly for development-only traces
- **Thread safety:** All shared state must use `ConcurrentHashMap`, `AtomicInteger`, or be accessed exclusively from the main server thread

### Package Structure

- Client mod: `com.rexo.bedwars.clienthelper`
- Server plugin: `com.rexo.bedwars.optimizer`
- Shared data: duplicated in both packages (no shared jar dependency — keeps builds independent)

### Git Workflow

```bash
# Create a feature branch
git checkout -b feature/health-display-v2

# Make changes, commit with conventional messages
git add .
git commit -m "feat: add absorption heart support to health display"

# Push and open PR
git push origin feature/health-display-v2
gh pr create --title "feat: add absorption heart support" --body "..."
```

Commit types:
- `feat:` — new feature
- `fix:` — bug fix
- `docs:` — documentation only
- `refactor:` — code reorganization without behavior change
- `test:` — test updates
- `chore:` — build/tooling changes

---

## Adding a New Feature

1. **Decide scope:** Is this client-side, server-side, or both?
2. **Update the data model:** Add new fields to `BWOptimizerData.java` in **both** `Mod/common/src` and `Plugin/src`
3. **Implement server side:** Modify plugin classes in `Plugin/src/main/java/com/rexo/bedwars/optimizer/`
4. **Implement client side:** Modify mod classes in `Mod/common/src/main/java/com/rexo/bedwars/clienthelper/`
5. **Add configuration:** If the feature needs config options, update `ProfilerConfig.java`
6. **Add tests/smoke test instructions** in this doc
7. **Update the Wiki** — add pages or modify existing ones
8. **Bump version** in `build.gradle` files and changelog
9. **Open a PR** following the git workflow above

---

## Releasing a New Version

### Version Bumping

Edit these files to bump the version:

| File | Field to Change |
|------|----------------|
| `Plugin/build.gradle` | `version = '1.2.0'` |
| `Mod/build.gradle` | `version = '1.2.0'` |
| `Mod/Loaders/Fabric/fabric.mod.json` | `"version": "1.2.0"` |
| `Mod/Loaders/Forge/forge.mod.toml` | `version = "1.2.0"` |
| `README.md` | All reference to `v1.1.0` → `v1.2.0` |
| `wiki/Changelog.md` | Add new release section |

### Changelog Entry Format

Add to `wiki/Changelog.md` (and consider a GitHub release notes section):

```markdown
## [v1.2.0] — 2026-06-15

### Added
- Absorption heart rendering in health display
- Config option `compact-low-health` for number formatting

### Changed
- Reduced default entity sample size from 500 to 200
- Improved thread pool sizing heuristic

### Fixed
- Race condition in health display cache invalidation
- Kick message not showing when grace period expires
```

### Publishing

1. Run all builds:
   ```bash
   cd Plugin && ./gradlew build
   cd ../Mod && ./gradlew build
   ```
2. Tag the commit:
   ```bash
   git tag v1.2.0
   git push origin v1.2.0
   ```
3. Create GitHub Release with all JAR artifacts attached
4. Upload Fabric JAR to [Modrinth](https://modrinth.com/)
5. Update the [README](../README.md) if features or requirements changed

---

## Debugging Tips

### Enable Verbose Logging (Plugin)

Add to `config.yml`:
```yaml
debug: true
```

Or run in-game:
```
/bwopt status
```
The status output includes timing information for profiling cycles.

### Enable Verbose Logging (Mod)

Set the JVM argument when launching Minecraft:
```
-Dlog4j.configurationFile=log4j2.xml
```

Or check the Minecraft debug screen (F3) for any mod-related warnings.

### Inspect Network Traffic

Use [`Wireshark`](https://www.wireshark.org/) or [`tcpdump`](https://www.tcpdump.org/) to capture plugin channel data:

```bash
# Linux/Mac — capture BedWars plugin channel traffic
sudo tcpdump -i lo port 25565 -A | grep -i "bedwars"
```

All packets are human-readable key=value strings (see [Packet Reference](Packet-Reference)).

---

## Common Pitfalls

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Forgetting to sync `BWOptimizerData` between mod and plugin | ClassCastExceptions on packet parse | Always update both copies simultaneously |
| Accessing Bukkit API from offload thread | `Main thread must not sleep` error | Wrap all Bukkit calls in `Bukkit.getScheduler().runTask()` |
| Sending unbounded packets | Memory leak on large servers | Implement `max-packet-size-bytes` splitting |
| Not handling disconnects | Stale entries in client maps | Unregister client in `onPlayerQuit` event |
| Hardcoding the server IP | Mods break on different servers | Never hardcode — always use plugin channels |
