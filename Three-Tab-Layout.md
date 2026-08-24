[中文](#中文) | [English](#english)

---

## 中文

## c-三-tab-布局

## 三 Tab 布局

TinkersSearch 的搜索面板顶部有 **冶炼炉 / 材料 / 合金** 三个 Tab，每个 Tab 是完全独立的工作区：拥有独立的数据源、独立的滚动状态、独立的搜索过滤结果。

#### Tab 切换交互

| 操作 | 行为 |
|------|------|
| 点击 Tab 名称 | 切换到该 Tab |
| 切换时离开合金 Tab | 自动调用 `alloyHandler.exitQueryMode()`，清空合金查询状态 |
| 切换时重置 | 所有 Tab 的滚动位置归零 |
| 切换时刷新 | 立即重新拉取该 Tab 对应的数据 |
| 搜索框关键词 | **不重置**——在所有 Tab 间共享（除非切换出合金 Tab 或调用 `startHideAnimation`） |

#### 三个 Tab 的对比

| 维度 | 冶炼炉 Tab | 材料 Tab | 合金 Tab |
|------|----------|---------|---------|
| 数据来源 | 冶炼炉方块实体 + 收藏列表 | `TinkersAlloyReader.getAllSmelteryFluids()` | `TinkersAlloyReader.getAlloyRecipes()` |
| 显示范围 | 当前冶炼炉中的流体 + 已收藏流体 | 所有合金相关流体（含不在冶炼炉的） | 当前选中材料的合金配方链 |
| 搜索过滤 | 显示名 / 注册名 / 拼音 | 同左 | 同左 |
| 卡片数量 | 受冶炼炉容量限制 | 全部合金流体（约 50+ 种） | 仅当前选中材料的配方 |
| 卡片状态 | 普通态 + 底部高亮 + 收藏星标 | 普通 + `locked`（不在冶炼炉） | 合金配方结果卡片 |
| 独立滚动条数量 | 2 个（收藏区 + 冶炼炉区） | 1 个 | 1 个（材料/结果共用） |
| 搜索框样式 | 默认（深灰） | 默认（深灰） | 暖金色（边框 #FFAA00） |
| Tab 文本颜色 | 当前 Tab：暖金色高亮 + 橙色下划线；其他：浅灰 | 同左 | 同左 |

#### 冶炼炉 Tab（SMELTERY）

默认 Tab，展示玩家当前正在使用的冶炼炉中的所有熔融流体。

**布局：**

```
┌─────────────────────────┐
│  [冶炼炉] [材料] [合金]  │  ← 当前选中：冶炼炉
├─────────────────────────┤
│  [搜索...]       10/25  │
├─────────────────────────┤
│  ★ 收藏 (3)             │  ← 收藏子区
│  [⭐铜] [⭐铁]            │
├─────────────────────────┤
│  🔥 冶炼炉 (5)           │  ← 冶炼炉子区
│  [铜] [铁] [金] [银] [锡]│
└─────────────────────────┘
```

- 收藏区高度上限为面板高度的 35%
- 收藏区无内容时自动折叠（不占空间）
- 冶炼炉区占据剩余空间
- 两个子区各自独立滚动

#### 材料 Tab（MATERIALS）

展示匠魂所有合金配方涉及的流体，独立于当前冶炼炉。详见 [All-Materials-Tab](All-Materials-Tab#c-全部材料-tab)。

**用途：**
- 浏览所有可能的合金原料
- 搜索不在当前冶炼炉中的流体（如：想查「钨」的合金配方但当前冶炼炉里没有）
- 为合金 Tab 提供材料浏览入口

#### 合金 Tab（ALLOY）

输入材料名 → 选中材料卡片 → 显示所有使用该材料的合金配方链。详见 [Alloy-Mode](Alloy-Mode#c-合金模式)。

**关键变化：** 1.6.0 之前合金模式通过 `/a/` 前缀触发，**现已废弃**，改为独立 Tab。

#### Tab 栏视觉规范

- 三个 Tab 等宽，宽度由 `TAB_ITEM_WIDTH = 48` 像素决定
- Tab 高度：`TAB_ITEM_HEIGHT = 14` 像素
- 选中 Tab：暖金色背景 + 橙色下划线
- 未选中 Tab：浅灰色文字
- Tab 栏位于 `y = 19`，紧贴标题栏下方
- 搜索框始终位于 Tab 栏下方 `y = 35`

#### Tab 切换的内部流程

1. 用户点击 Tab → `FloatingSearchPanel.getTabIndexAt()` 计算命中索引
2. 调用 `FloatingSearchPanel.switchTab(newTab)`
3. 若旧 Tab 为 ALLOY → `alloyHandler.exitQueryMode()`，清空选材与查询状态
4. `dataManager.setCurrentTab(newTab)`
5. `dataManager.resetScrollOffsets()`：5 个滚动偏移全部归零
6. `refreshMoltenFluids()`：触发数据重载，对新 Tab 自动适配
   - 若新 Tab 是 ALLOY，还会自动调用 `alloyHandler.performQuery(...)`
7. `interactionHandler.applyStyleForTab(...)`：搜索框样式更新

---

#

---

## English

## e-three-tab-layout

## Three-Tab Layout

The TinkersSearch panel top has three tabs — **Smeltery / Materials / Alloy** — each a fully independent workspace with its own data source, scroll state, and filtered result set.

#### Tab Switching Interaction

| Action | Behavior |
|--------|----------|
| Click a tab name | Switch to that tab |
| Leaving the Alloy tab | Calls `alloyHandler.exitQueryMode()` automatically, clearing alloy query state |
| Reset on switch | All scroll offsets are zeroed |
| Refresh on switch | The tab's data source is re-pulled immediately |
| Search keyword | **NOT reset** — shared across all tabs (unless you leave the Alloy tab or trigger `startHideAnimation`) |

#### Tab Comparison

| Dimension | Smeltery Tab | Materials Tab | Alloy Tab |
|----------|-------------|---------------|-----------|
| Data source | Smeltery BlockEntity + favorites list | `TinkersAlloyReader.getAllSmelteryFluids()` | `TinkersAlloyReader.getAlloyRecipes()` |
| Scope | Fluids in the current smeltery + favorited fluids | All alloy-relevant fluids (including absent ones) | Alloy recipes for the currently selected material |
| Search filter | Display name / registry / pinyin | Same | Same |
| Card count | Bounded by smeltery capacity | All alloy fluids (50+) | Only recipes for the selected material |
| Card states | Normal + bottom highlight + favorite star | Normal + `locked` (not in smeltery) | Alloy-recipe result cards |
| Independent scrollbars | 2 (favorites + smeltery) | 1 | 1 (shared by materials/results) |
| Search box style | Default (dark gray) | Default (dark gray) | Warm gold (border #FFAA00) |
| Active tab text | Active: warm gold + orange underline; others: light gray | Same | Same |

#### Smeltery Tab (SMELTERY)

The default tab. Shows every fluid in the player's currently open smeltery.

**Layout:**

```
┌──────────────────────────┐
│  [Smeltery] [Materials] [Alloy]  ← active: Smeltery
├──────────────────────────┤
│  [Search...]       10/25 │
├──────────────────────────┤
│  ★ Favorites (3)         │  ← Favorites subsection
│  [⭐Copper] [⭐Iron]       │
├──────────────────────────┤
│  🔥 Smeltery (5)          │  ← Smeltery subsection
│  [Copper] [Iron] [Gold] [Silver] [Tin] │
└──────────────────────────┘
```

- Favorites area height is capped at 35% of the panel height
- Favorites area auto-collapses when empty (no space consumed)
- Smeltery area fills the remaining vertical space
- Both subsections scroll independently

#### Materials Tab (MATERIALS)

Shows every fluid that participates in any Tinkers alloy recipe, regardless of whether it is in the current smeltery. See [All-Materials-Tab](All-Materials-Tab#e-all-materials-tab).

**Use cases:**
- Browse all possible alloy feedstock
- Search fluids not currently in your smeltery (e.g. you want tungsten's alloy recipes but don't have any melted yet)
- Entry point for browsing materials before drilling into the Alloy tab

#### Alloy Tab (ALLOY)

Type a material name → select a material card → see every alloy recipe chain that uses it. See [Alloy-Mode](Alloy-Mode#e-alloy-mode).

**Key change:** Prior to 1.6.0, alloy mode was triggered by a `/a/` prefix in the search box. **This is deprecated** — it is now a dedicated tab.

#### Tab Strip Visual Specification

- All three tabs are equal-width, controlled by `TAB_ITEM_WIDTH = 48` pixels
- Tab height: `TAB_ITEM_HEIGHT = 14` pixels
- Active tab: warm-gold background + orange underline
- Inactive tabs: light gray text
- Tab strip is positioned at `y = 19`, immediately below the title bar
- The search box is always at `y = 35`, below the tab strip

#### Internal Tab-Switch Flow

1. User clicks a tab → `FloatingSearchPanel.getTabIndexAt()` computes the hit index
2. `FloatingSearchPanel.switchTab(newTab)` is called
3. If the old tab was ALLOY → `alloyHandler.exitQueryMode()` clears selected material and query state
4. `dataManager.setCurrentTab(newTab)`
5. `dataManager.resetScrollOffsets()` zeroes all five scroll offsets
6. `refreshMoltenFluids()` triggers a data reload adapted to the new tab
   - If the new tab is ALLOY, `alloyHandler.performQuery(...)` is also called automatically
7. `interactionHandler.applyStyleForTab(...)` updates the search-box visual style

---
