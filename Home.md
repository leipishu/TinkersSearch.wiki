# TinkersSearch Wiki / 文档

[中文](#中文) | [English](#english)

---

## 中文

## 📖 TinkersSearch Wiki

欢迎来到 TinkersSearch Wiki！本指南将帮助您全面了解并充分利用 TinkersSearch 模组的功能。

TinkersSearch 是匠魂（Tinkers' Construct）的客户端辅助模组，为冶炼炉 GUI 添加了强大的流体搜索、合金查询、材料浏览与流体详情面板，并支持拼音搜索、JEI 集成与收藏管理。

## 目录

### 用户指南
1. [概述](#c-概述)
2. [安装](Installation#c-安装)
3. [快速开始](Quick-Start#c-快速开始)
4. [三 Tab 布局](Three-Tab-Layout#c-三-tab-布局)
5. [搜索面板](Search-Panel#c-搜索面板)
6. [全部材料 Tab](All-Materials-Tab#c-全部材料-tab)
7. [拼音搜索](Pinyin-Search#c-拼音搜索)
8. [合金模式](Alloy-Mode#c-合金模式)
9. [流体详情页](Fluid-Detail-Screen#c-流体详情页)
10. [收藏功能](Favorites#c-收藏功能)
11. [JEI 集成](JEI-Integration#c-jei-集成)
12. [滚动条交互](Scrollbar-Interaction#c-滚动条交互)

### 参考
13. [按键绑定](Keybindings#c-按键绑定)
14. [配置](Configuration#c-配置)
15. [常见问题](FAQ#c-常见问题)
16. [故障排除](Troubleshooting#c-故障排除)
17. [版本历史](Changelog#c-版本历史)

### 其他
18. [开发指南](Development-Guide#c-开发指南)
19. [贡献指南](Contributing#c-贡献)
20. [支持](Support#c-支持)
21. [许可证](License#c-许可证)

---

## c-概述

## 概述

TinkersSearch 是一个纯客户端模组，为匠魂冶炼炉 GUI 添加了悬浮搜索面板。您可以快速搜索、过滤、查询并与冶炼炉中的流体进行交互。模组通过反射读取冶炼炉方块实体，无需修改匠魂原始代码，因此对游戏版本更新具有较好兼容性。

#### 主要功能

| 功能 | 说明 |
|------|------|
| 🔎 **实时搜索** | 输入即过滤，支持显示名、注册名匹配 |
| 🈶 **拼音搜索** | 支持全拼和首字母搜索（如 `tong`、`t` 匹配「铜」），仅完整版可用 |
| 📑 **三 Tab 布局** | 冶炼炉 / 材料 / 合金 三个独立 Tab，互不干扰 |
| 📚 **全部材料** | 独立材料 Tab，列出所有合金相关流体；未在冶炼炉中的流体显示 `locked` 状态 |
| 🧪 **合金查询** | 独立合金 Tab，输入材料名即可查询合金配方、执行次数与后续可延伸合金链，并实时判断可行性 |
| 📋 **卡片式展示** | 清晰展示每种流体的图标、名称和数量 |
| 🔍 **流体详情页** | 右键流体卡片打开悬浮详情窗口，展示浇筑配方、可制作部件、属性与词条，不关闭冶炼炉界面 |
| ⭐ **收藏系统** | 卡片右上角星标一键收藏，收藏区独立展示与滚动 |
| 🖱️ **JEI 集成** | 左键/右键点击流体图标可快速查询 JEI 配方/用途（JEI 可选） |
| 🔖 **书签支持** | 按 `A` 键将流体添加到 JEI 书签（仅 1.18.2 支持） |
| 📜 **滚动查看** | 支持滚轮滚动与滚动条拖拽，每个区域独立滚动 |
| 🔄 **一键刷新** | 手动刷新流体列表与温度缓存 |
| 📦 **轻量级** | 纯客户端，无需服务器安装；完整版约 520 KB，精简版约 215 KB |

#### 支持版本

| 项目 | 说明 |
|------|------|
| Minecraft | 1.18.2 / 1.19.2 / 1.20.1 |
| 模组加载器 | Forge（40+） |
| 匠魂 | 3.6+ |
| Mantle | 1.9.45+ |
| JEI | 9+（可选） |
| Java | 17 |

---

#

---

## English

## 📖 TinkersSearch Wiki

Welcome to the TinkersSearch Wiki! This guide helps you fully understand and make the most of TinkersSearch.

TinkersSearch is a client-side addon for Tinkers' Construct that adds a powerful floating search panel to the Smeltery GUI — fluid search, alloy queries, material browsing, fluid detail screens, pinyin search, JEI integration, and favorites management.

## Table of Contents

### User Guide
1. [Overview](#e-overview)
2. [Installation](Installation#e-installation)
3. [Quick Start](Quick-Start#e-quick-start)
4. [Three-Tab Layout](Three-Tab-Layout#e-three-tab-layout)
5. [Search Panel](Search-Panel#e-search-panel)
6. [All Materials Tab](All-Materials-Tab#e-all-materials-tab)
7. [Pinyin Search](Pinyin-Search#e-pinyin-search)
8. [Alloy Mode](Alloy-Mode#e-alloy-mode)
9. [Fluid Detail Screen](Fluid-Detail-Screen#e-fluid-detail-screen)
10. [Favorites](Favorites#e-favorites)
11. [JEI Integration](JEI-Integration#e-jei-integration)
12. [Scrollbar Interaction](Scrollbar-Interaction#e-scrollbar-interaction)

### Reference
13. [Keybindings](Keybindings#e-keybindings)
14. [Configuration](Configuration#e-configuration)
15. [FAQ](FAQ#e-faq)
16. [Troubleshooting](Troubleshooting#e-troubleshooting)
17. [Version History](Changelog#e-version-history)

### Other
18. [Development Guide](Development-Guide#e-development-guide)
19. [Contributing](Contributing#e-contributing)
20. [Support](Support#e-support)
21. [License](License#e-license)

---

## e-overview

## Overview

TinkersSearch is a client-side-only mod that attaches a floating search panel to the Tinkers' Construct Smeltery GUI. It allows you to search, filter, query, and interact with smeltery fluids quickly. The mod reads the Smeltery BlockEntity via reflection — it does not modify Tinkers' Construct source code — so it remains compatible across Tinkers' minor versions.

#### Key Features

| Feature | Description |
|---------|-------------|
| 🔎 **Real-time Search** | Filters as you type, matches display name & registry name |
| 🈶 **Pinyin Search** | Full pinyin and initials matching (`tong` or `t` matches "Copper / 铜"); Full build only |
| 📑 **Three-Tab Layout** | Smeltery / Materials / Alloy tabs, fully independent |
| 📚 **All Materials** | Dedicated Materials tab listing all alloy-relevant fluids; fluids not in the smeltery show `locked` state |
| 🧪 **Alloy Query** | Dedicated Alloy tab: type a material name to query alloy recipes, execution count, and chain results with real-time feasibility |
| 📋 **Card Display** | Clear icon + name + amount for every fluid |
| 🔍 **Fluid Detail Screen** | Right-click a fluid card to open a floating detail window showing casting recipes, craftable parts, stats, and traits — without closing the Smeltery GUI |
| ⭐ **Favorites** | Star icon on each card; dedicated favorites section with independent scroll |
| 🖱️ **JEI Integration** | Left/right click fluid icon to view JEI recipes/usages (JEI optional) |
| 🔖 **Bookmark Support** | Press `A` to add to JEI bookmarks (1.18.2 only) |
| 📜 **Scroll Support** | Mouse wheel + draggable scrollbar; each section scrolls independently |
| 🔄 **One-Click Refresh** | Manually refresh the fluid list and temperature cache |
| 📦 **Lightweight** | Client-side only, no server install needed; Full ~520 KB, Lite ~215 KB |

#### Supported Versions

| Item | Detail |
|------|--------|
| Minecraft | 1.18.2 / 1.19.2 / 1.20.1 |
| Loader | Forge (40+) |
| Tinkers' Construct | 3.6+ |
| Mantle | 1.9.45+ |
| JEI | 9+ (optional) |
| Java | 17 |

---
