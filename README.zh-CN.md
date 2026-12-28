# Voxy NeoForge 1.21.1

> **Voxy 模组的非官方 NeoForge 移植版**

[English](README.md) | **简体中文**

## 特别感谢

**Voxy 的功劳全部属于原作者 [MCRcortex](https://github.com/MCRcortex)**，他创作了这款出色的 LOD 渲染模组。

- **原版仓库：** [MCRcortex/voxy](https://github.com/MCRcortex/voxy)
- **原作者：** [MCRcortex](https://github.com/MCRcortex)
- **上游 NeoForge 移植：** [j-shelfwood/voxy-neoforge](https://github.com/j-shelfwood/voxy-neoforge)

本仓库是面向 NeoForge 1.21.1 的社区移植，起因是原作者表示不会向后移植到这个版本。本分支基于上游 NeoForge 移植版，由 [derec30240](https://github.com/derec30240) 维护。非常感谢 MCRcortex 带来 Voxy 这款模组。

## 许可说明

原版 Voxy 模组由 MCRcortex 以 **保留所有权利（All Rights Reserved）** 授权。本移植版仅供个人使用，请遵守原作者的许可条款。

---

## 简介

**Voxy** 是 Minecraft 的细节层次（Level-of-Detail，LOD）渲染模组。它把远处地形用更低的细节渲染，让可视距离远远超出原版限制。

## 本分支改动

本分支为 NeoForge 1.21.1 移植版增加了 **Sodium 0.8.15 兼容性** 和 **简体中文本地化**。

### Sodium 0.8.15 兼容

- 编译依赖改为 `maven.modrinth:sodium:mc1.21.1-0.8.15-neoforge`，并把 `META-INF/neoforge.mods.toml` 中要求的 Sodium 最低版本提高到 `0.8.15`。
- 新增 Gradle 任务 `extractSodiumCore`。Sodium 0.8.15 是以 JarJar 外壳包的形式发布的，该任务会在编译前把其中内嵌的核心 jar 解出来，供 `javac` 读取 Sodium 的类。
- 适配 `ShaderLoader`：`ShaderParser.parseShader(...)` 现在返回 `ParsedShader`，改为调用 `.src()` 取着色器源码。
- 适配 `MixinDefaultChunkRenderer` 的两处注入处理器：新的 `DefaultChunkRenderer.render(...)` 签名为末尾增加了 `boolean indexedRenderingEnabled` 参数。
- 适配 `MixinRenderSectionManager` 的构造器注入处理器：`RenderSectionManager(ClientLevel, int, SortBehavior, CommandList)` 重新包含了 `SortBehavior` 参数。
- 移除了已失效的 `MixinRenderRegionManager` 混入。它原本重定向的旧版区块淡入淡出逻辑（`Math.toIntExact` 调用）已经不存在。
- 不再编译可选的 `VoxySodiumOptions` 配置页，并移除了它所需的旧版 `compileOnly` 依赖 SodiumOptionsAPI 和 Reese's Sodium Options。Sodium 0.8.15 删除了这个配置页使用的旧 GUI 选项 API。Voxy 自带的 NeoForge 配置界面仍可从模组菜单打开，不需要改动其他已安装模组。

### 简体中文本地化

- 新增 `assets/voxy/lang/zh_cn.json`，为 NeoForge 客户端配置界面提供中文标签和悬停说明：包括界面标题、全部 11 个配置项的名称和说明，共 23 个翻译键。
- 同步补充 `assets/voxy/lang/en_us.json` 中对应的键，英文配置界面也能正常显示名称和说明，而不是原始键名。

### 已验证环境

- Minecraft 1.21.1
- NeoForge 21.1.268
- Sodium `0.8.15+mc1.21.1`（`mc1.21.1-0.8.15-neoforge`）
- Forgified Fabric API `0.116.15+2.3.6+1.21.1`

已在此环境的整合包中确认 Voxy 可以正常启动和运行。

## 为什么做 NeoForge 原生移植？

你可能会问：“为什么不直接用 [Sinytra Connector](https://github.com/Sinytra/Connector) 运行 Fabric 版？”

| 对比项 | NeoForge 原生移植 | Sinytra Connector |
|--------|-------------------|-------------------|
| **性能** | 没有转换层的额外开销 | 运行时存在转换层 |
| **模组集成** | 直接调用 NeoForge API | 通过 Forgified Fabric API 模拟 Fabric API |
| **维护** | 需要跟进上游 Voxy 的改动 | 直接放入 Fabric 版 jar 即可 |
| **稳定性** | 直接针对 NeoForge 测试 | 转换过程可能存在边缘情况 |
| **依赖** | Forgified Fabric API | Connector + Forgified Fabric API |

**结论：** 对 Voxy 这种对性能敏感的 LOD 模组来说，去掉转换层开销是值得的。如果你更看重省事、不介意可能的额外开销，Sinytra Connector 也完全可行。

## 当前状态

**Alpha** —— 可以正常使用，但仍有已知限制。

### 可用功能

- 超出原版渲染距离的 LOD 远景地形渲染
- LOD 与原生区块之间的平滑过渡
- 雾效集成（在 LOD 边界处关闭）
- 支持所有渲染类型（solid、cutout、cutout_mipped、translucent）的方块模型烘焙
- 延迟卸载区块，避免远景突然消失
- NeoForge 配置界面的简体中文标签和悬停说明

### 当前限制

- Minecraft 1.21.1 的 NeoForge 版需要 Sodium 0.8.15 或更高版本
- 本构建不包含旧版 SodiumOptionsAPI / Reese's Sodium Options 配置页，请改用 Voxy 的 NeoForge 配置界面
- 部分可选集成尚未移植（Iris、Nvidium、Vivecraft）
- 调试界面集成已禁用（Minecraft 1.21.1 API 变动）

## 环境要求

### 必需依赖

| 依赖 | 测试版本 | 链接 |
|------|----------|------|
| Minecraft | 1.21.1 | - |
| NeoForge | 21.1.x（使用 21.1.268 测试） | [NeoForge](https://neoforged.net/) |
| Sodium | `0.8.15+mc1.21.1`（`mc1.21.1-0.8.15-neoforge`） | [Modrinth](https://modrinth.com/mod/sodium/version/mc1.21.1-0.8.15-neoforge) |
| Forgified Fabric API | `0.116.15+2.3.6+1.21.1` | [Modrinth](https://modrinth.com/mod/forgified-fabric-api) |

### 推荐依赖

| 依赖 | 作用 | 链接 |
|------|------|------|
| Lithium | 通用性能优化 | [Modrinth](https://modrinth.com/mod/lithium) |

## 安装

> **注意：** 由于 Voxy 采用保留所有权利（ARR）许可，这里不提供编译好的 JAR，需要自行从源码构建。

1. 安装 Minecraft 1.21.1 对应的 NeoForge
2. 安装上述必需依赖
3. 从源码构建 Voxy（见下文）
4. 把构建出的 JAR 放进 `mods` 文件夹
5. 在模组菜单中打开 Voxy 设置；NeoForge 配置界面支持英文和简体中文

## 从源码构建

需要 JDK 21。

```bash
git clone https://github.com/derec30240/voxy-neoforge.git
cd voxy-neoforge
git switch neoforge-1.21.1
./gradlew build
```

Windows 下使用：

```powershell
.\gradlew.bat build
```

构建产物位于 `build/libs/`。

> **Windows 提示：** 打包后的 `validateMixins` 任务会运行一个旧的 shell 校验脚本。在 Windows 检出目录中，它可能因为脚本的 CRLF 换行以及 `jq` 的换行符处理而假报错。如果遇到这种情况，可以改用 `.\gradlew.bat build -x validateMixins`（Git Bash 中为 `./gradlew build -x validateMixins`）。编译、JAR 打包和混入配置校验仍会正常执行。

## 贡献

开发规范请查看 [CLAUDE.md](CLAUDE.md)。

### 校验脚本

`scripts/` 目录包含 CI 使用的构建校验工具。

## 相关链接

- **原版 Voxy：** [github.com/MCRcortex/voxy](https://github.com/MCRcortex/voxy)
- **上游 NeoForge 移植：** [github.com/j-shelfwood/voxy-neoforge](https://github.com/j-shelfwood/voxy-neoforge)
- **本分支（Fork）：** [github.com/derec30240/voxy-neoforge](https://github.com/derec30240/voxy-neoforge)
- **替代方案 Sinytra Connector：** [github.com/Sinytra/Connector](https://github.com/Sinytra/Connector)
