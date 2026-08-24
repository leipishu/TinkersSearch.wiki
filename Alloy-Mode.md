[中文](#中文) | [English](#english)

---

## 中文

## c-合金模式

## 合金模式

合金模式帮助您找到可以用选定材料制作哪些合金。它会分析所有可用的合金配方，并根据冶炼炉当前温度和可用流体显示结果，同时支持链式合成（最多 3 层）。

> 💡 **重要变化**：1.6.0 之前合金模式通过 `/a/` 前缀触发，**该方式已废弃**。请使用顶部 Tab 切换到「合金」Tab。

#### 使用方法

**1. 进入合金 Tab**
- 点击面板顶部的 **[合金]** Tab 按钮
- 搜索框样式变为暖金色，标题区显示「合金查询」

**2. 搜索材料**
- 在搜索框输入材料名（显示名 / 注册名 / 拼音均可）
- 例如输入 `tong` 或 `铜` 或 `copper`，列表过滤出「铜」

**3. 选择材料**
- 点击材料列表中任意流体卡片
- 该材料被视作**足量**（10000 mB）参与可行性计算
- 视图切换到结果详情，顶部出现 `← 返回材料列表` 链接

**4. 查看结果**
- 显示所有使用该材料的配方链
- 每个配方卡片显示（详见下方「合金配方卡片」）
- 结果自动排序：完全可行 → 仅温度满足 → 其他

**5. 切换到其他材料**
- 点击其他结果卡片中的**材料名称链接**（蓝色高亮）
- 视图直接跳转到该材料的合金查询，无需返回

**6. 返回材料列表**
- 点击顶部的 `← 返回材料列表` 链接

**7. 退出合金模式**
- 点击其他 Tab（冶炼炉 / 材料）即可
- 系统会自动调用 `exitQueryMode()`，清空选材与查询状态

#### 合金配方卡片

```
┌──────────────────────────────────────────────────────┐
│  ✅ 可合成                       200°C / 500°C       │  ← 状态 & 当前/所需温度
│  ───────────────────────────────────────────────     │  ← 分隔线
│  铜 + 锡 = 青铜                                       │  ← 配方链（结果名为链接）
│  缺少: 金 (0/144 mB)                                 │  ← 缺失流体（如有）
│  可执行 3 次                                          │  ← 可执行次数
│  原料: 铜(90mB), 锡(50mB)                            │  ← 原料明细（自动换行）
│  ↳ 可继续合金: 铜 + 金 = 玫瑰金                       │  ← 后续可延伸配方（如有）
│  后续缺少: 银 (0/72 mB)                              │  ← 后续配方缺失（如有）
└──────────────────────────────────────────────────────┘
```

#### 配方可行性判定

`AlloyRecipeData.checkFeasibility()` 算法：

1. **温度判定**：当前冶炼炉温度 ≥ 配方所需温度？否 → `temperatureOk = false`
2. **原料判定**：遍历每个输入流体：
   - 在 `availableFluids` 中按 registry name 找匹配
   - 若该输入是 **选中的材料**：将其 available 设为 `max(available, 10000)`，标记 `isSelected = true`（不参与次数限制）
   - 否则：`times = available / needed`，取所有非选中材料的 `times` 最小值作为 `maxTimes`
   - 若 `available < needed` → 加入缺失列表，`maxTimes = 0`
3. **可行性结果**：`feasible = missing.isEmpty() && temperatureOk`
4. **maxTimes 兜底**：若 `maxTimes == Integer.MAX_VALUE`（即只有选中材料被需要）→ 显示 `9999`

#### 可执行次数示例

```
配方: 铜 (90 mB) + 锡 (144 mB) = 青铜
选中: 铜
当前: 铜 270 mB，锡 288 mB

铜被视作足量 (10000 mB)，不参与限制
锡限制: 288 / 144 = 2 次
最终: 可执行 2 次
```

#### 链式合成

`AlloyResultCalculator.calculateAlloyChain()` 通过递归构建合金链：

- **最大深度**：3 层（`MAX_CHAIN_DEPTH = 3`）
- **递归逻辑**：找到一个配方的输出后，查找以该输出为输入的其他配方
- **示例链**：`铁 + 铜 = 生铁 → 生铁 + 钴 = 许多dalyn → 许多dalyn + ... = ?`

每个链节点是 `AlloyChainResult` 的不可变链表节点 `(recipe, feasibility, next)`：
- `isFullyFeasible()`：递归 AND 整条链是否可行
- `formatChain()`：拼接为人类可读字符串

#### 搜索功能

| 功能 | 说明 |
|------|------|
| 显示名称搜索 | 按流体显示名（如「铜」、「Copper」） |
| 注册名搜索 | 按注册路径（如 `copper`、`gold`） |
| 拼音搜索 | 全拼（`tong`）或首字母（`t`），需完整版 |
| 实时过滤 | 输入即过滤 |
| 选中后搜索 | 选中材料后，搜索框聚焦仍可输入新材料名重新查询 |

#### 结果排序

结果列表按以下优先级排序：

1. **完全可行**：`isFullyFeasible() == true`（整条链都能合成）
2. **仅温度满足**：`temperatureOk == true`（即使材料不足）
3. **其他**：温度不满足或材料严重不足

这样让您一眼看到最容易完成的配方。

#### 温度来源

冶炼炉温度由 `SmelteryTemperatureReader.getCurrentSmelteryTemperature()` 读取，1 秒缓存：

1. 反射查找冶炼炉的 `FuelModule`
2. 清空其缓存字段（`heat / fuel / lastFuel / currentFuel`）
3. 调用 `FuelModule.update()` 强制刷新
4. 遍历 `tankSupplier.get()` 中所有燃料罐 BlockEntity
5. 查询每个罐的流体，按以下优先级获取温度：
   - `MeltingFuelLookup.findFuel(fluid).getTemperature()`（匠魂标准路径）
   - `Fluid.getAttributes().getTemperature()`
   - 内置兜底表（岩浆=1300，烈焰血=1500，烈焰=1500，燃料=1000，油=800，tconstruct 命名空间=900）

> 💡 兜底表的存在是为了兼容某些自定义燃料（如 KubeJS 添加的），它们可能没有注册到 `MeltingFuelLookup`。

#### 「Locked」状态在合金 Tab 的体现

合金 Tab 的材料列表中：

- 当前冶炼炉中**已有**该流体 → 卡片正常显示数量
- 当前冶炼炉中**没有**该流体 → 仍可点击，但卡片不会显示「locked」（因为合金查询是模拟查询，不需要实际存在）

这点与「材料 Tab」不同——材料 Tab 中不在冶炼炉的流体会显示 `locked`，因为该 Tab 的目的就是浏览，而合金 Tab 的目的是查询。

---

#

---

## English

## e-alloy-mode

## Alloy Mode

Alloy mode helps you find what alloys you can make with a selected material. It analyzes all available alloy recipes and shows you the results based on your smeltery's current temperature and available fluids, with chain synthesis up to 3 levels deep.

> 💡 **Important change**: Prior to 1.6.0, alloy mode was triggered by a `/a/` prefix. **This is deprecated.** Use the **Alloy** tab at the top of the panel.

#### How to Use

**1. Enter the Alloy Tab**
- Click the **[Alloy]** tab at the top of the panel
- The search box restyles to warm gold; the title shows "Alloy Query"

**2. Search for a Material**
- Type a material name (display name / registry / pinyin all work)
- e.g. `tong` or `Copper` or `copper` filters to "Copper"

**3. Select a Material**
- Click on any fluid card in the materials list
- That material is treated as **infinite** (10000 mB) for feasibility calculations
- The view switches to results; a `← Back to materials` link appears at the top

**4. View Results**
- All recipes using the selected material are displayed
- Each recipe card shows (see "Alloy Recipe Cards" below)
- Results auto-sort: fully feasible → temperature-only-ok → others

**5. Jump to Another Material**
- Click the **material name link** inside another recipe card (blue highlight)
- The view directly switches to that material's alloy query without going back

**6. Back to Materials List**
- Click the `← Back to materials` link at the top

**7. Exit Alloy Mode**
- Click another tab (Smeltery / Materials)
- The system automatically calls `exitQueryMode()`, clearing the selected material and query state

#### Alloy Recipe Cards

```
┌──────────────────────────────────────────────────────┐
│  ✅ Can craft                   200°C / 500°C       │  ← Status & current/required temp
│  ───────────────────────────────────────────────     │  ← Separator
│  Copper + Tin = Bronze                                │  ← Recipe chain (result name is a link)
│  Missing: Gold (0/144 mB)                            │  ← Missing fluids (if any)
│  Can perform 3 times                                  │  ← Execution count
│  Ingredients: Copper(90mB), Tin(50mB)                │  ← Ingredient list (auto-wrapped)
│  ↳ Can further alloy: Copper + Gold = Rose Gold       │  ← Next chain step (if any)
│  Next missing: Silver (0/72 mB)                       │  ← Next-step missing (if any)
└──────────────────────────────────────────────────────┘
```

#### Feasibility Algorithm

`AlloyRecipeData.checkFeasibility()`:

1. **Temperature check**: current smeltery temp ≥ required temp? No → `temperatureOk = false`
2. **Input check**: for each input fluid:
   - Find the matching fluid in `availableFluids` by registry name
   - If the input is the **selected material**: set available = `max(available, 10000)`, mark `isSelected = true` (does NOT constrain `maxTimes`)
   - Otherwise: `times = available / needed`; the minimum `times` across non-selected inputs becomes `maxTimes`
   - If `available < needed` → add to missing list, `maxTimes = 0`
3. **Feasibility**: `feasible = missing.isEmpty() && temperatureOk`
4. **maxTimes sentinel**: if `maxTimes == Integer.MAX_VALUE` (only the selected material was needed) → display as `9999`

#### Execution Count Example

```
Recipe: Copper (90 mB) + Tin (144 mB) = Bronze
Selected: Copper
Current: Copper 270 mB, Tin 288 mB

Copper is treated as infinite (10000 mB), does not limit count
Tin limits: 288 / 144 = 2 times
Final: Can perform 2 times
```

#### Chain Synthesis

`AlloyResultCalculator.calculateAlloyChain()` builds chains recursively:

- **Max depth**: 3 (`MAX_CHAIN_DEPTH = 3`)
- **Logic**: after finding a recipe's output, look for recipes that take that output as input
- **Sample chain**: `Iron + Copper = Pigiron → Pigiron + Cobalt = Manyullyn → Manyullyn + ... = ?`

Each chain node is an immutable linked-list node `AlloyChainResult (recipe, feasibility, next)`:
- `isFullyFeasible()`: recursive AND down the entire chain
- `formatChain()`: builds a human-readable string

#### Search Features

| Feature | Description |
|---------|-------------|
| Display name | Search by fluid display name (e.g. "Copper", "铜") |
| Registry name | Search by registry path (e.g. `copper`, `gold`) |
| Pinyin | Full pinyin (`tong`) or initials (`t`); Full build only |
| Real-time | Filters as you type |
| Post-selection search | After selecting a material, focusing the search box lets you type a new name to re-query |

#### Result Sorting

The results list is sorted by priority:

1. **Fully feasible**: `isFullyFeasible() == true` (entire chain craftable)
2. **Temperature-only OK**: `temperatureOk == true` (even if materials are short)
3. **Other**: temperature unsatisfied or materials severely insufficient

This lets you spot the easiest-to-complete recipes at a glance.

#### Temperature Source

Smeltery temperature is read by `SmelteryTemperatureReader.getCurrentSmelteryTemperature()`, cached 1 second:

1. Reflect to find the smeltery's `FuelModule`
2. Clear its cached fields (`heat / fuel / lastFuel / currentFuel`)
3. Call `FuelModule.update()` to force-refresh
4. Walk every fuel-tank BlockEntity from `tankSupplier.get()`
5. Query each tank's fluid, resolving temperature via (in priority order):
   - `MeltingFuelLookup.findFuel(fluid).getTemperature()` (canonical TiC path)
   - `Fluid.getAttributes().getTemperature()`
   - Hardcoded fallback table (lava=1300, blazing blood=1500, blaze=1500, fuel=1000, oil=800, tconstruct namespace=900)

> 💡 The fallback table exists for compatibility with custom fuels (e.g. KubeJS-added ones) that may not be registered with `MeltingFuelLookup`.

#### Locked State in the Alloy Tab

In the Alloy tab's materials list:

- Fluids **currently in** the smeltery → cards show the live amount
- Fluids **not in** the smeltery → still clickable; no `locked` label is shown (alloy query is a simulation, doesn't require the fluid to be present)

This differs from the **Materials tab**, where absent fluids display `locked` — the Materials tab is for browsing, while the Alloy tab is for querying.

---
