[中文](#中文) | [English](#english)

---

## 中文

## c-搜索面板

## 搜索面板

搜索面板是 TinkersSearch 的核心组件，作为悬浮层叠加在冶炼炉 GUI 之上，由 `FloatingSearchPanel` 类承载，并通过 `PanelDataManager`、`PanelAnimationManager`、`PanelLayoutCalculator`、`PanelRenderer`、`PanelInteractionHandler` 五个协作类分工实现。

#### 整体布局

```
┌─────────────────────────────────────┐
│  Tinker's Search         [↻刷新]    │  ← 标题栏（标题 + 刷新按钮）
├─────────────────────────────────────┤
│  [冶炼炉] [材料] [合金]              │  ← Tab 切换栏（3 个独立 Tab）
├─────────────────────────────────────┤
│  [搜索...]                10/25     │  ← 搜索框（实时过滤 + 匹配数）
├─────────────────────────────────────┤
│  ★ 收藏 (3)                         │  ← 收藏区（仅冶炼炉 Tab）
│  ┌──────┐ ┌──────┐                  │
│  │⭐铜  │ │⭐铁  │                  │  ← 收藏卡片
│  │ 90mB │ │ 144mB│                  │
│  └──────┘ └──────┘                  │
├─────────────────────────────────────┤
│  🔥 冶炼炉 (5)                      │  ← 冶炼炉区（仅冶炼炉 Tab）
│  ┌──────┐ ┌──────┐                  │
│  │🟢铜  │ │  金  │                  │  ← 流体卡片
│  │ 90mB │ │ 288mB│                  │  （绿色边框 = 在底部）
│  └──────┘ └──────┘                  │
│  ┌──────┐ ┌──────┐                  │
│  │  锡  │ │ 🔒银  │                │  （🔒 = 不在冶炼炉，locked）
│  │ 72mB │ │ N/A  │                  │
│  └──────┘ └──────┘                  │
│                            [滚动条]  │
└─────────────────────────────────────┘
```

#### 各 Tab 内容

| Tab | 内容 | 滚动条 | 说明 |
|-----|------|--------|------|
| **冶炼炉** (Smeltery) | 收藏区 + 冶炼炉区 | 收藏区 + 冶炼炉区两个独立滚动 | 显示当前冶炼炉中所有流体，顶部为收藏子区 |
| **材料** (Materials) | 所有合金相关流体 | 单一滚动 | 包含所有匠魂合金配方涉及的流体；不在冶炼炉的显示 `locked` |
| **合金** (Alloy) | 材料列表 / 合金结果 | 单一滚动（材料/结果共用） | 输入材料名查询；点击卡片进入结果详情 |

> 详见 [Three-Tab-Layout](Three-Tab-Layout#c-三-tab-布局)。

#### 搜索框功能

| 功能 | 说明 |
|------|------|
| 实时过滤 | 输入时列表同步过滤 |
| 数量显示 | 右上角显示 `匹配数/总数` |
| 焦点指示 | 聚焦时显示蓝色边框；合金 Tab 时为暖金色边框 |
| 快捷键拦截 | 聚焦时拦截所有游戏快捷键，防止误触 |
| ✕ 清空按钮 | 输入非空时右侧出现 ✕，点击一键清空 |
| 光标定位 | 点击文字可精确定位光标位置 |
| ESC 取消焦点 | ESC 让搜索框失焦，恢复游戏快捷键 |

#### 流体卡片

```
┌────────────────────────────┐
│ 🟢 [图标]  铜名称            │  ← 图标 + 名称（绿色边框=底部）
│           90 mB          ⭐ │  ← 数量 + 星标（右上角）
└────────────────────────────┘
```

| 元素 | 交互方式 | 行为 |
|------|---------|------|
| **流体图标** | 左键 / 右键 | 调用 JEI 查看配方 / 用途（需 JEI） |
| **流体名称** | — | 显示流体名称，过长自动截断加 `…` |
| **数量** | — | 以 mB 或 B 显示流体数量 |
| **星标按钮** | 点击 | 收藏/取消收藏；同步到 `tinkerssearch_favorites.json` |
| **卡片主体** | 左键 | 将流体移至冶炼炉底部 |
| **卡片主体** | 右键 | 打开 [流体详情页](Fluid-Detail-Screen#c-流体详情页) |
| **图标悬停 + A 键** | 按键 | 添加到 JEI 书签（仅 1.18.2） |

#### 卡片颜色与状态

| 状态 | 视觉表现 | 含义 |
|------|---------|------|
| 🔵 蓝色边框 | 悬停时显示 | 鼠标悬停 |
| 🟢 绿色边框 + 绿色名称 | 始终显示 | 该流体在冶炼炉底部（slot 0） |
| 🔒 `不在冶炼炉中` / `N/A` | 卡片灰色，名称下方标注 | 该流体在材料列表中但未在冶炼炉中（仅材料 Tab） |
| ⚪ 无边框 | 默认状态 | 普通流体 |

#### 刷新按钮

标题栏右侧的 `↻刷新` 按钮会：
1. 清除温度读取缓存（强制重新读取冶炼炉温度）
2. 清除 BlockEntity 反射缓存
3. 强制重新读取冶炼炉方块实体
4. 重新拉取冶炼炉流体列表

适用场景：流体不更新、温度显示异常、刚通过其他模组修改了冶炼炉内容等。

#### 动画行为

- **滑入**：从屏幕左侧滑入，350ms 立方缓出（快开慢收）
- **滑出**：向屏幕左侧滑出，350ms 立方缓出
- **动画期间**：禁止所有点击交互（防止状态错乱）
- **Tab 按钮位置**：展开时位于面板右边缘；收起时位于屏幕左侧 x=0

---

#

---

## English

## e-search-panel

## Search Panel

The Search Panel is the core TinkersSearch component — a floating overlay attached to the Smeltery GUI. It is implemented by `FloatingSearchPanel` (a façade widget) delegating to five collaborators: `PanelDataManager`, `PanelAnimationManager`, `PanelLayoutCalculator`, `PanelRenderer`, and `PanelInteractionHandler`.

#### Overall Layout

```
┌─────────────────────────────────────┐
│  Tinker's Search         [↻Refresh] │  ← Title bar (title + refresh button)
├─────────────────────────────────────┤
│  [Smeltery] [Materials] [Alloy]     │  ← Tab strip (3 independent tabs)
├─────────────────────────────────────┤
│  [Search...]              10/25     │  ← Search box (real-time filter + count)
├─────────────────────────────────────┤
│  ★ Favorites (3)                    │  ← Favorites section (Smeltery tab only)
│  ┌──────┐ ┌──────┐                 │
│  │⭐Copper│ │⭐Iron │                 │  ← Favorite cards
│  │ 90mB │ │ 144mB│                 │
│  └──────┘ └──────┘                 │
├─────────────────────────────────────┤
│  🔥 Smeltery (5)                    │  ← Smeltery section (Smeltery tab only)
│  ┌──────┐ ┌──────┐                 │
│  │🟢Copper│ │ Gold │                 │  ← Fluid cards
│  │ 90mB │ │ 288mB│                 │  (green border = at bottom)
│  └──────┘ └──────┘                 │
│  ┌──────┐ ┌──────┐                 │
│  │  Tin │ │ 🔒Silver│              │  (🔒 = not in smeltery, locked)
│  │ 72mB │ │ N/A  │                 │
│  └──────┘ └──────┘                 │
│                           [Scroll]  │
└─────────────────────────────────────┘
```

#### Tab Contents

| Tab | Content | Scrollbars | Note |
|-----|---------|-----------|------|
| **Smeltery** | Favorites + Smeltery sections | Two independent: favorites + smeltery | All fluids currently in the smeltery |
| **Materials** | All alloy-relevant fluids | Single scroll | Includes every fluid participating in Tinkers alloy recipes; absent fluids show `locked` |
| **Alloy** | Materials list / Alloy results | Single scroll (shared by materials/results) | Type a name, click a card to drill into results |

> See [Three-Tab-Layout](Three-Tab-Layout#e-three-tab-layout) for the full tab architecture.

#### Search Box Features

| Feature | Description |
|---------|-------------|
| Real-time filter | Filters as you type |
| Count display | Top-right shows `matched/total` |
| Focus indicator | Blue border when focused; warm-gold border on Alloy tab |
| Shortcut blocking | Blocks all in-game shortcuts when focused |
| ✕ Clear button | Appears when text is non-empty; click to clear |
| Click-to-position cursor | Clicking inside the text positions the cursor precisely |
| ESC unfocus | Press ESC to release focus and restore game shortcuts |

#### Fluid Cards

```
┌────────────────────────────┐
│ 🟢 [icon]  Copper           │  ← Icon + name (green border = at bottom)
│           90 mB          ⭐ │  ← Amount + star (top-right)
└────────────────────────────┘
```

| Element | Interaction | Behavior |
|---------|-------------|----------|
| **Fluid icon** | Left / Right click | JEI recipes / usages (requires JEI) |
| **Fluid name** | — | Truncated with `…` if too long |
| **Amount** | — | Shown in mB or B |
| **Star button** | Click | Toggle favorite; persisted to `tinkerssearch_favorites.json` |
| **Card body** | Left click | Move fluid to the bottom of the smeltery |
| **Card body** | Right click | Open [Fluid Detail Screen](Fluid-Detail-Screen#e-fluid-detail-screen) |
| **Hover icon + A** | Key press | Add to JEI bookmarks (1.18.2 only) |

#### Card Colors & States

| State | Visual | Meaning |
|-------|--------|---------|
| 🔵 Blue border | On hover | Mouse is over the card |
| 🟢 Green border + green name | Always visible | Fluid is at the bottom of the smeltery (slot 0) |
| 🔒 `N/A` (locked) | Card dimmed, label under name | Fluid is in the materials list but not currently in the smeltery (Materials tab only) |
| ⚪ No border | Default | Normal fluid |

#### Refresh Button

The `↻Refresh` button at the top-right of the title bar will:
1. Invalidate the temperature-read cache (force a fresh smeltery-temperature read)
2. Invalidate the BlockEntity reflection cache
3. Force a re-lookup of the Smeltery BlockEntity
4. Re-pull the smeltery fluid list

Use cases: fluid list not updating, temperature misbehaving, smeltery contents changed by another mod.

#### Animation Behavior

- **Slide-in**: from the left edge, 350ms cubic ease-out (fast start, slow finish)
- **Slide-out**: to the left edge, 350ms cubic ease-out
- **During animation**: all click interactions are blocked (prevents state corruption)
- **Tab button position**: at the right edge of the panel when expanded; at x=0 of the screen when collapsed

---
