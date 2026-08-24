[中文](#中文) | [English](#english)

---

## 中文

## c-安装

## 安装

#### 前置要求

| 模组 | 必需 | 版本范围 | 说明 |
|------|------|----------|------|
| **Minecraft** | ✅ | 1.18.2 / 1.19.2 / 1.20.1 | 三个版本独立分支 |
| **Forge** | ✅ | 40+ | 1.18.2 对应 40.2.10+ |
| **Tinkers' Construct** | ✅ | 3.6+ | 核心依赖 |
| **Mantle** | ✅ | 1.9.45+ | Tinkers' Construct 前置 |
| **JEI (Just Enough Items)** | ❌ | 9+ | 可选，提供配方查询与书签 |
| **Java** | ✅ | 17 | Forge 1.18.2 运行时 |

> 💡 没有 JEI 也能正常使用搜索、拼音、详情页和流体移动功能，仅 JEI 相关交互不可用。

#### 版本选择（完整版 / 精简版）

下载时提供两个版本，功能完全相同，唯一区别是**是否内置拼音搜索支持**：

| 版本 | 文件后缀 | 拼音搜索 | 文件体积 | 推荐场景 |
|------|---------|---------|---------|---------|
| **完整版（Full）** | 无后缀 | ✅ | 约 520 KB | 默认选择，开箱即用 |
| **精简版（Lite）** | `-lite` | ❌ | 约 215 KB | 不需要拼音功能，希望体积更小 |

> 💡 完整版通过 Jar-in-Jar 内置 `pinyin4j 2.5.1`，无需单独下载；精简版不含 `pinyin4j`，所有其他功能完全一致。

#### 下载渠道

- **Modrinth**：[https://modrinth.com/mod/tinkers-search](https://modrinth.com/mod/tinkers-search)（审核中）
- **CurseForge**：[https://www.curseforge.com/minecraft/mc-mods/tinkers-search](https://www.curseforge.com/minecraft/mc-mods/tinkers-search)
- **GitHub Releases**：[https://github.com/leipishu/TinkersSearch/releases](https://github.com/leipishu/TinkersSearch/releases)

#### 安装步骤

1. 安装对应 Minecraft 版本的 **Forge**
2. 安装 **Mantle** 与 **Tinkers' Construct** 到 `.minecraft/mods/`
3. （可选）安装 **JEI** 到 `.minecraft/mods/`
4. 从上述任一渠道下载 `TinkersSearch-{版本}.jar` 或 `TinkersSearch-{版本}-lite.jar`
5. 将 JAR 文件放入 `.minecraft/mods/` 文件夹
6. 启动 Minecraft，进入任意包含冶炼炉的世界
7. 右键打开冶炼炉 GUI，按 **F** 键或点击屏幕左侧的 Tab 按钮即可呼出搜索面板

#### 验证安装

启动游戏后查看日志 `.minecraft/logs/latest.log`，搜索以下字符串确认加载成功：

```
Tinker's Search mod initialized!
Tinker's Search: JEI available: true/false
```

如果第二行显示 `false`，意味着未检测到 JEI（不影响主要功能）。

---

#

---

## English

## e-installation

## Installation

#### Requirements

| Mod | Required | Version Range | Note |
|-----|----------|---------------|------|
| **Minecraft** | ✅ | 1.18.2 / 1.19.2 / 1.20.1 | Separate branches per version |
| **Forge** | ✅ | 40+ | 1.18.2 uses 40.2.10+ |
| **Tinkers' Construct** | ✅ | 3.6+ | Core dependency |
| **Mantle** | ✅ | 1.9.45+ | Tinkers' Construct dependency |
| **JEI (Just Enough Items)** | ❌ | 9+ | Optional — recipe lookup & bookmarks |
| **Java** | ✅ | 17 | Forge 1.18.2 runtime |

> 💡 Without JEI, search, pinyin, detail screen, and fluid movement still work — only JEI-related interactions are disabled.

#### Build Selection (Full / Lite)

Two builds are published. They are functionally identical except for **whether pinyin search is bundled**:

| Build | File Suffix | Pinyin Search | File Size | Recommended For |
|-------|-------------|---------------|-----------|-----------------|
| **Full** | (none) | ✅ | ~520 KB | Default choice, works out of the box |
| **Lite** | `-lite` | ❌ | ~215 KB | Skip pinyin, smaller download |

> 💡 The Full build bundles `pinyin4j 2.5.1` via Jar-in-Jar — no separate download needed. The Lite build omits pinyin4j; every other feature is fully included.

#### Download Sources

- **Modrinth**: [https://modrinth.com/mod/tinkers-search](https://modrinth.com/mod/tinkers-search) (under review)
- **CurseForge**: [https://www.curseforge.com/minecraft/mc-mods/tinkers-search](https://www.curseforge.com/minecraft/mc-mods/tinkers-search)
- **GitHub Releases**: [https://github.com/leipishu/TinkersSearch/releases](https://github.com/leipishu/TinkersSearch/releases)

#### Steps

1. Install **Forge** matching your Minecraft version
2. Install **Mantle** and **Tinkers' Construct** into `.minecraft/mods/`
3. (Optional) Install **JEI** into `.minecraft/mods/`
4. Download `TinkersSearch-{version}.jar` (Full) or `TinkersSearch-{version}-lite.jar` (Lite) from any source above
5. Place the JAR file in `.minecraft/mods/`
6. Launch Minecraft and enter a world with a Smeltery
7. Right-click the Smeltery Controller, then press **F** or click the left Tab button to summon the search panel

#### Verifying Installation

After launching, check `.minecraft/logs/latest.log` for these strings:

```
Tinker's Search mod initialized!
Tinker's Search: JEI available: true/false
```

If the second line reads `false`, JEI was not detected (core features still work).

---
