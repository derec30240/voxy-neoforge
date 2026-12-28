# Voxy NeoForge 1.21.1

> **Unofficial NeoForge port** of the Voxy mod

**English** | [简体中文](README.zh-CN.md)

## Special Thanks

**All credit for Voxy goes to [MCRcortex](https://github.com/MCRcortex)**, the original author and creator of this incredible LOD rendering mod.

- **Original Repository:** [MCRcortex/voxy](https://github.com/MCRcortex/voxy)
- **Original Author:** [MCRcortex](https://github.com/MCRcortex)
- **Upstream NeoForge port:** [j-shelfwood/voxy-neoforge](https://github.com/j-shelfwood/voxy-neoforge)

This repository is a community port to NeoForge 1.21.1, created because the original author has indicated they will not be backporting to this version. This fork builds on the upstream NeoForge port and is maintained by [derec30240](https://github.com/derec30240). We are deeply grateful for MCRcortex's work on Voxy.

## License Notice

The original Voxy mod is licensed under **All Rights Reserved** by MCRcortex. This port is provided for personal use. Please respect the original author's licensing terms.

---

## About

**Voxy** is a Level-of-Detail (LOD) rendering mod for Minecraft that extends your view distance far beyond vanilla limits by rendering distant terrain at lower detail levels.

## Changes in This Fork

This fork adds Sodium 0.8.15 compatibility and Simplified Chinese localization to the NeoForge 1.21.1 port.

### Sodium 0.8.15 compatibility

- Updated the compile dependency to `maven.modrinth:sodium:mc1.21.1-0.8.15-neoforge` and raised the required Sodium version in `META-INF/neoforge.mods.toml` to `0.8.15`.
- Added the `extractSodiumCore` Gradle task. Sodium 0.8.15 is published as a JarJar wrapper; the task extracts the nested core jar before compilation so `javac` can see Sodium's classes.
- Adapted `ShaderLoader` to the new `ShaderParser.parseShader(...)` return type by reading `.src()` from the returned `ParsedShader`.
- Updated the `MixinDefaultChunkRenderer` injectors for the new `DefaultChunkRenderer.render(...)` signature, which takes an additional trailing `boolean indexedRenderingEnabled` parameter.
- Updated the `MixinRenderSectionManager` constructor injector for the `RenderSectionManager(ClientLevel, int, SortBehavior, CommandList)` signature.
- Removed the obsolete `MixinRenderRegionManager` mixin. The legacy chunk fade logic whose `Math.toIntExact` call it redirected no longer exists.
- Excluded the optional `VoxySodiumOptions` settings page from the build and removed its old `compileOnly` SodiumOptionsAPI and Reese's Sodium Options dependencies. Sodium 0.8.15 removed the legacy GUI options API that page used. Voxy's own NeoForge configuration screen remains available from the Mods menu, and no other installed mods need to be changed.

### Simplified Chinese localization

- Added `assets/voxy/lang/zh_cn.json` with Chinese labels and tooltips for the NeoForge client config screen: all 11 configuration entries plus the screen title (23 translation keys in total).
- Added matching keys to `assets/voxy/lang/en_us.json` so the English config screen shows readable labels as well.

### Verified environment

- Minecraft 1.21.1
- NeoForge 21.1.268
- Sodium `0.8.15+mc1.21.1` (`mc1.21.1-0.8.15-neoforge`)
- Forgified Fabric API `0.116.15+2.3.6+1.21.1`

Voxy was confirmed to launch and run normally in a modpack using this environment.

## Why This Port?

You might wonder: "Why not just use the Fabric version with [Sinytra Connector](https://github.com/Sinytra/Connector)?"

| Aspect | Native NeoForge Port | Sinytra Connector |
|--------|----------------------------------|-------------------|
| **Performance** | No translation overhead | Runtime translation layer |
| **Mod Integration** | Native NeoForge API calls | Fabric API emulation via FFAPI |
| **Maintenance** | Must track upstream Voxy changes | Just drop in Fabric jar |
| **Stability** | Tested against NeoForge directly | May have edge cases from translation |
| **Dependencies** | Forgified Fabric API | Connector + Forgified Fabric API |

**Bottom line:** For a performance-critical LOD mod like Voxy, eliminating the translation layer overhead is worthwhile. If you prioritize simplicity and don't mind potential overhead, Sinytra Connector is a valid alternative.

## Status

**Alpha** - Functional with known limitations.

### Working Features
- LOD terrain rendering beyond vanilla render distance
- Smooth transitions between LOD and vanilla chunks
- Fog integration (disabled at LOD boundaries)
- Block model baking for all render types (solid, cutout, cutout_mipped, translucent)
- Delayed chunk unloading to prevent pop-out effects
- Simplified Chinese labels and tooltips in the NeoForge config screen

### Current Limitations
- Requires Sodium 0.8.15+ for Minecraft 1.21.1 (NeoForge)
- The legacy SodiumOptionsAPI / Reese's Sodium Options GUI page is not included in this build; use Voxy's NeoForge configuration screen instead
- Some optional integrations not yet ported (Iris, Nvidium, Vivecraft)
- Debug screen integration disabled (MC 1.21.1 API changes)

## Requirements

### Required Dependencies

| Dependency | Tested Version | Link |
|------------|----------------|------|
| Minecraft | 1.21.1 | - |
| NeoForge | 21.1.x (tested with 21.1.268) | [NeoForge](https://neoforged.net/) |
| Sodium | `0.8.15+mc1.21.1` (`mc1.21.1-0.8.15-neoforge`) | [Modrinth](https://modrinth.com/mod/sodium/version/mc1.21.1-0.8.15-neoforge) |
| Forgified Fabric API | `0.116.15+2.3.6+1.21.1` | [Modrinth](https://modrinth.com/mod/forgified-fabric-api) |

### Recommended Dependencies

| Dependency | Purpose | Link |
|------------|---------|------|
| Lithium | General performance improvements | [Modrinth](https://modrinth.com/mod/lithium) |

## Installation

> **Note:** Due to Voxy's ARR (All Rights Reserved) license, compiled JARs are not distributed. You must build from source.

1. Install NeoForge for Minecraft 1.21.1
2. Install required dependencies (see above)
3. Build Voxy from source (see below)
4. Place the built JAR in your `mods` folder
5. Open Voxy's settings from the Mods menu; the NeoForge configuration screen is available in English and Simplified Chinese

## Building from Source

Requires JDK 21.

```bash
git clone https://github.com/derec30240/voxy-neoforge.git
cd voxy-neoforge
git switch neoforge-1.21.1
./gradlew build
```

On Windows:

```powershell
.\gradlew.bat build
```

The built JAR will be in `build/libs/`.

> **Windows note:** The post-build `validateMixins` task runs a legacy shell script that can fail on Windows checkouts because of CRLF line endings and line-ending handling in `jq`. If you hit that false failure, run `.\gradlew.bat build -x validateMixins` (or `./gradlew build -x validateMixins` in Git Bash). Compilation, JAR packaging and the mixin configuration validation still run.

## Contributing

For development guidelines, see [CLAUDE.md](CLAUDE.md).

### Validation Scripts

The `scripts/` directory contains build validation tools used in CI.

## Links

- **Original Voxy:** [github.com/MCRcortex/voxy](https://github.com/MCRcortex/voxy)
- **Upstream NeoForge port:** [github.com/j-shelfwood/voxy-neoforge](https://github.com/j-shelfwood/voxy-neoforge)
- **This Fork:** [github.com/derec30240/voxy-neoforge](https://github.com/derec30240/voxy-neoforge)
- **Sinytra Connector (alternative):** [github.com/Sinytra/Connector](https://github.com/Sinytra/Connector)
