[中文](#中文) | [English](#english)

---

## 中文

## c-全部材料-tab

## 全部材料 Tab

「全部材料」是一个独立 Tab，列出所有参与匠魂合金配方的流体，**不限于当前冶炼炉中的流体**。这让您能预先查看合金配方的所有可能原料，而不必先把它们熔化。

#### 数据来源

通过 `TinkersAlloyReader.getAllSmelteryFluids()` 读取，使用五种策略（按优先级）：

1. **Forge API** — `RecipeManager.getRecipes()` 过滤 `instanceof AlloyRecipe`
2. **RecipeType 过滤** — 通过 `getRecipesFor(type, level)` 或 `byType(type)`，并扫描所有 `Registry.RECIPE_TYPE` 找到 `*alloy*`
3. **反射** — 反射 `RecipeManager` 私有字段 `recipes / recipesMap / byName / recipeMap`
4. **KubeJS** — `RecipeManagerJS.getInstance().getRecipes()`
5. **CraftTweaker** — `CraftTweakerAPI.getRecipeManager().getAllRecipes()`

策略采用顺序回退：若前一个返回空，则尝试下一个。结果通过 `LinkedHashMap` 按 recipe ID 去重。

> 💡 该缓存有效期为 **5 秒**（`CACHE_DURATION = 5000`）。手动刷新可用面板右上角的 `↻刷新` 按钮。

#### 收录标准

一个流体被「全部材料」Tab 收录，必须满足以下任一条件：

- 该流体出现在某个合金配方的输入或输出中
- 该流体出现在某个配方的输入流体列表中（`RecipeReflection.extractFluids`）
- 流体注册名属于 `tconstruct` 命名空间
- 流体路径包含 `molten`、`liquid` 或 `metal`
- 排除 `flowing`、`flow` 后缀的「流动中」变体

显示时，名称前缀 `Molten ` 或 `熔融` 会被剥离（例如「熔融铁」显示为「铁」，「Molten Iron」显示为「Iron」），并按字母序排序。

#### Locked 状态

不在当前冶炼炉中的流体显示 `不在冶炼炉中` / `N/A` 状态，视觉表现为：

```
┌──────────────┐
│ [图标]  银   │  ← 名称（灰色）
│  N/A      ☆  │  ← 数量显示 N/A；星标仍可用
└──────────────┘
```

**Locked 状态下的行为：**

| 操作 | 行为 |
|------|------|
| 左键点击卡片主体 | **被拦截**，无反应（防止向冶炼炉发送无效包） |
| 右键点击卡片主体 | 正常打开 [流体详情页](Fluid-Detail-Screen#c-流体详情页) |
| 左键 / 右键点击图标 | 正常调用 JEI（需 JEI） |
| 点击星标 | 正常添加/移除收藏 |
| 鼠标悬停 + A 键 | 正常添加到 JEI 书签（仅 1.18.2） |

#### 为什么需要「全部材料」Tab

| 场景 | 仅有「冶炼炉 Tab」时的问题 | 「全部材料」Tab 的解决方式 |
|------|---------------------------|---------------------------|
| 想查「钨」的合金配方但冶炼炉里没有钨 | 无法找到钨 | 直接显示钨，点击进入合金查询 |
| 想了解「铜」相关所有合金 | 冶炼炉内只有铜 90 mB，无法看到完整配方 | 浏览所有合金原料 |
| 收藏了「钨」但冶炼炉里没有 | 看不到收藏项 | 仍可看到，并标记 locked |

#### 与收藏系统联动

收藏的流体如果在冶炼炉中，会显示其实时数量；如果不在冶炼炉中，则同样显示 `N/A`。这避免了「我之前收藏了，现在为什么看不到」的困惑。

#### 与合金 Tab 联动

切换到「合金」Tab 时，初始视图也是「全部材料列表」，但目的不同：
- **材料 Tab**：纯浏览，输入搜索词过滤
- **合金 Tab**：浏览后点击某材料卡片进入合金查询详情

两者使用相同的数据源（`TinkersAlloyReader.getAllSmelteryFluids()`），但状态独立。

---

#

---

## English

## e-all-materials-tab

## All Materials Tab

The "All Materials" tab lists every fluid that participates in any Tinkers alloy recipe — **regardless of whether it is currently in your smeltery**. This lets you preview all possible alloy feedstock without having to melt them first.

#### Data Source

Loaded via `TinkersAlloyReader.getAllSmelteryFluids()`, which uses five strategies (in priority order):

1. **Forge API** — `RecipeManager.getRecipes()` filtered by `instanceof AlloyRecipe`
2. **RecipeType filter** — `getRecipesFor(type, level)`, fallback to `byType(type)`, then scan every `Registry.RECIPE_TYPE` for one named `*alloy*`
3. **Reflection** — reflect on `RecipeManager` private fields `recipes / recipesMap / byName / recipeMap`
4. **KubeJS** — `RecipeManagerJS.getInstance().getRecipes()`
5. **CraftTweaker** — `CraftTweakerAPI.getRecipeManager().getAllRecipes()`

Strategies fall through sequentially: if the previous one returns empty, the next is tried. Results are deduplicated by recipe ID via `LinkedHashMap`.

> 💡 This cache is valid for **5 seconds** (`CACHE_DURATION = 5000`). To force a refresh, use the `↻Refresh` button at the top-right of the panel.

#### Admission Criteria

A fluid is admitted to the "All Materials" tab if any of:

- It appears as an input or output of any alloy recipe
- It appears in any recipe's input-fluid list (`RecipeReflection.extractFluids`)
- Its registry namespace is `tconstruct`
- Its path contains `molten`, `liquid`, or `metal`
- `flowing` and `flow` variants are excluded

For display, the prefix `Molten ` is stripped (so "Molten Iron" shows as "Iron", "熔融铁" shows as "铁"), and the list is sorted alphabetically.

#### Locked State

Fluids not currently in the smeltery show `N/A`, rendered as:

```
┌──────────────┐
│ [icon]  Silver│  ← name (dimmed)
│  N/A      ☆  │  ← amount shows N/A; star still works
└──────────────┘
```

**Locked-state behavior:**

| Action | Behavior |
|--------|----------|
| Left-click card body | **Blocked** — no response (prevents sending invalid packets to the smeltery) |
| Right-click card body | Normal — opens [Fluid Detail Screen](Fluid-Detail-Screen#e-fluid-detail-screen) |
| Left / Right click icon | Normal — JEI recipes / usages (requires JEI) |
| Click star | Normal — toggles favorite |
| Hover icon + press A | Normal — adds to JEI bookmarks (1.18.2 only) |

#### Why an "All Materials" Tab Is Needed

| Scenario | Problem with Smeltery Tab only | All Materials Tab solution |
|----------|--------------------------------|----------------------------|
| Want tungsten's alloy recipes but the smeltery has no tungsten | Tungsten invisible | Tungsten always shown; click to query alloys |
| Want to see all copper-related alloys | Only 90 mB of copper in the smeltery, can't see the full picture | Browse all alloy feedstock |
| Favorited "tungsten" but smeltery has none | Favorite invisible | Still visible, marked locked |

#### Integration with Favorites

Favorited fluids that are in the smeltery show their live amount; favorited fluids that are not in the smeltery also show `N/A`. This eliminates the "I favorited this — why can't I see it?" confusion.

#### Integration with the Alloy Tab

When you switch to the Alloy tab, its initial view is also the "All Materials" list, but the intent differs:

- **Materials Tab**: pure browsing, search filters by keyword
- **Alloy Tab**: browse, then click a material card to drill into the alloy-query detail view

Both tabs share the same data source (`TinkersAlloyReader.getAllSmelteryFluids()`), but their state is independent.

---
