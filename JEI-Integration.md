[中文](#中文) | [English](#english)

---

## 中文

## c-jei-集成

## JEI 集成

TinkersSearch 与 JEI（Just Enough Items）深度集成，让您直接从搜索面板查询配方信息。JEI 是**可选前置**——不安装也能正常使用核心功能。

#### 功能矩阵

| 交互方式 | 动作 | 需求 |
|----------|------|------|
| 左键点击流体图标 | 显示该流体的 JEI 配方 | 需要 JEI |
| 右键点击流体图标 | 显示该流体的 JEI 用途 | 需要 JEI |
| 鼠标悬停图标时按 `A` 键 | 添加到 JEI 书签 | **仅 1.18.2**；1.19.2 / 1.20.1 暂不支持 |
| 鼠标悬停图标时按 `R` 键 | JEI 默认配方快捷键（原版行为） | 需要 JEI |
| 鼠标悬停图标时按 `U` 键 | JEI 默认用途快捷键（原版行为） | 需要 JEI |

> ⚠️ **版本限制**：`A` 键书签功能仅 1.18.2 可用。1.19.2 和 1.20.1 由于 JEI API 变更暂未支持。该限制是技术性的，正在调研解决方案。

#### 工作原理

TinkersSearch 通过 JEI 的 `@JeiPlugin` 注册了一个 `IGuiContainerHandler`：

1. **排除区域（Exclusion Areas）**：当面板可见时，告知 JEI 面板所在的矩形区域，让 JEI 的物品栏覆盖层**避开**该区域，不互相遮挡。

2. **鼠标下的成分（Ingredient Under Mouse）**：当鼠标在面板内悬停于某个流体图标时，告知 JEI「当前鼠标下是这个流体」。这样 JEI 默认的 `R` / `U` 快捷键就能直接作用于面板内的流体，如同它是 JEI 物品栏中的一个物品。

#### 反射缓存机制

由于 JEI 在 1.18.2 / 1.19.2 / 1.20.1 三个版本间 API 略有差异，TinkersSearch 通过反射缓存兼容：

| JEI API | 缓存时机 | 用途 |
|---------|---------|------|
| `IJeiRuntime.getJeiHelpers()` | 首次调用时 | 获取 FocusFactory |
| `IJeiRuntime.getFocusFactory()` | 同上 | 创建 IFocus |
| `IJeiRuntime.getRecipesGui()` | 同上 | 显示配方窗口 |
| `IJeiRuntime.getRecipeManager()` | 同上 | 备选显示路径 |
| `IFocus.Mode` 枚举 | 同上 | 区分 OUTPUT / INPUT |
| `recipesGui.show(focus)` | 每次点击 | 直接调用 |
| `recipeManager.showFocus(focus)` | 回退路径 | 备选显示 |
| `bookmarkOverlay.addIngredient(...)` | A 键时 | 添加书签（1.18.2） |

#### 三级回退策略

如果 JEI API 反射调用失败，TinkersSearch 按以下顺序回退：

1. **首选**：`recipesGui.show(focus)` — 标准 JEI 路径
2. **回退 1**：`recipeManager.showFocus(focus)` — 旧版 JEI 兼容路径
3. **回退 2**：模拟 `R` 或 `U` 按键事件 — 通过 `mc.keyboardHandler.keyPress(...)` 直接触发，让 JEI 用其原生快捷键处理

这种三级回退保证了即使在某些非标准环境下（如 JEI 子模组冲突、运行时反射受限），点击图标仍能弹出配方。

#### 降级支持

如果未安装 JEI，所有图标点击行为如下：

| 行为 | 不安装 JEI 时 |
|------|--------------|
| 左键点击图标 | 无反应 |
| 右键点击图标 | 无反应 |
| `A` 键 | 无反应 |
| `R` / `U` 键 | 由 Minecraft 原版处理（默认无效） |
| 流体搜索 | ✅ 正常工作 |
| 流体移动 | ✅ 正常工作 |
| 收藏系统 | ✅ 正常工作 |
| 流体详情页 | ✅ 正常工作 |
| 合金查询 | ✅ 正常工作 |
| 拼音搜索 | ✅ 正常工作 |

#### JEI 排除区域

JEI 的物品栏覆盖层默认会占据屏幕右侧区域。当 TinkersSearch 面板展开时：

1. `Jei.refreshExclusionAreas()` 被调用
2. 通过 `IGuiContainerHandler.getGuiExtraAreas()` 返回面板的 `Rect2i`
3. JEI 收到该区域，将其物品栏向左移动，避开面板
4. 面板收起时，再次刷新排除区域，JEI 物品栏回到原位

调用 `refreshExclusionAreas` 的时机：
- 面板展开时
- 面板收起时
- 冶炼炉 GUI 关闭时
- 鼠标进入/离开面板时（部分场景）

---

#

---

## English

## e-jei-integration

## JEI Integration

TinkersSearch integrates deeply with JEI (Just Enough Items), letting you query recipe information directly from the search panel. JEI is an **optional dependency** — without it, core features still work.

#### Feature Matrix

| Interaction | Action | Requirement |
|-------------|--------|-------------|
| Left-click fluid icon | Show JEI recipes for that fluid | Requires JEI |
| Right-click fluid icon | Show JEI usages for that fluid | Requires JEI |
| Press `A` while hovering icon | Add to JEI bookmarks | **1.18.2 only**; 1.19.2 / 1.20.1 not yet supported |
| Press `R` while hovering icon | JEI's default recipe keybind (vanilla behavior) | Requires JEI |
| Press `U` while hovering icon | JEI's default usage keybind (vanilla behavior) | Requires JEI |

> ⚠️ **Version restriction**: The `A`-key bookmark feature is only available on 1.18.2. 1.19.2 and 1.20.1 are not yet supported due to JEI API changes. This is a technical limitation under investigation.

#### How It Works

TinkersSearch registers an `IGuiContainerHandler` via JEI's `@JeiPlugin`:

1. **Exclusion Areas**: when the panel is visible, JEI is informed of the panel's bounding rectangle, so JEI's item-list overlay **avoids** that region — no overlap.

2. **Ingredient Under Mouse**: when the cursor is over a fluid icon inside the panel, JEI is told "the current mouse-hovered ingredient is this fluid". This lets JEI's default `R` / `U` keybinds work on panel fluids as if they were items in JEI's item list.

#### Reflection Cache

Because JEI's API differs slightly across 1.18.2 / 1.19.2 / 1.20.1, TinkersSearch uses a reflection cache:

| JEI API | Cache Time | Purpose |
|---------|-----------|---------|
| `IJeiRuntime.getJeiHelpers()` | First call | Get FocusFactory |
| `IJeiRuntime.getFocusFactory()` | Same | Create IFocus |
| `IJeiRuntime.getRecipesGui()` | Same | Show recipe window |
| `IJeiRuntime.getRecipeManager()` | Same | Fallback display path |
| `IFocus.Mode` enum | Same | Distinguish OUTPUT / INPUT |
| `recipesGui.show(focus)` | Each click | Direct invocation |
| `recipeManager.showFocus(focus)` | Fallback path | Alternative display |
| `bookmarkOverlay.addIngredient(...)` | On A key | Add bookmark (1.18.2) |

#### Three-Tier Fallback

If the JEI API reflection call fails, TinkersSearch falls back in this order:

1. **Primary**: `recipesGui.show(focus)` — standard JEI path
2. **Fallback 1**: `recipeManager.showFocus(focus)` — legacy JEI compat path
3. **Fallback 2**: synthetic `R` or `U` keypress — via `mc.keyboardHandler.keyPress(...)`, triggering JEI's native keybind handling

This three-tier fallback ensures that even in non-standard environments (JEI sub-mod conflicts, restricted runtime reflection), clicking an icon still opens recipes.

#### Graceful Degradation

Without JEI, all icon-click behavior is:

| Behavior | Without JEI |
|----------|-------------|
| Left-click icon | No response |
| Right-click icon | No response |
| `A` key | No response |
| `R` / `U` keys | Handled by vanilla Minecraft (no effect by default) |
| Fluid search | ✅ Works normally |
| Fluid movement | ✅ Works normally |
| Favorites | ✅ Works normally |
| Fluid Detail Screen | ✅ Works normally |
| Alloy query | ✅ Works normally |
| Pinyin search | ✅ Works normally |

#### JEI Exclusion Areas

JEI's item-list overlay by default occupies the right side of the screen. When the TinkersSearch panel is expanded:

1. `Jei.refreshExclusionAreas()` is called
2. `IGuiContainerHandler.getGuiExtraAreas()` returns the panel's `Rect2i`
3. JEI receives this region and shifts its item list leftward to avoid the panel
4. When the panel collapses, the exclusion area is refreshed again, and JEI's item list returns to its original position

`refreshExclusionAreas` is called:
- On panel show
- On panel hide
- On Smeltery GUI close
- (In some scenarios) on mouse enter/leave of the panel

---
