[中文](#中文) | [English](#english)

---

## 中文

## c-流体详情页

## 流体详情页

流体详情页是一个**悬浮窗口**，右键点击任意流体卡片主体即可打开。它会展示该流体的浇筑配方、可制作部件、属性与词条，**且不关闭冶炼炉 GUI**——您可以一边查看详情一边继续操作冶炼炉。

#### 打开与关闭

| 操作 | 行为 |
|------|------|
| 右键点击流体卡片**主体** | 打开详情页 |
| 点击右上角 `✕` 关闭按钮 | 关闭详情页，恢复冶炼炉 GUI |
| 按 `ESC` | 关闭详情页，恢复冶炼炉 GUI |
| 点击详情页窗口**外部** | 关闭详情页，恢复冶炼炉 GUI |

> 💡 关闭后会精确恢复打开前的状态：**当前 Tab、滚动位置、搜索关键词全部保留**。这是通过打开详情页前快照、关闭后还原的机制实现的。

#### 窗口布局

```
┌──────────────────────────────────────────────┐
│  [图标] 流体详情                            ✕ │  ← 标题栏 + 关闭按钮
├──────────────────────────────────────────────┤
│  当前量: 270 mB                              │  ← 流体数量（汇总所有冶炼炉罐）
│  温度: 800°C                                  │  ← 当前冶炼炉温度
│  容量: 1440 mB                               │  ← 冶炼炉总容量
├──────────────────────────────────────────────┤
│  [搜索...]                                   │  ← 详情页搜索框
├──────────────────────────────────────────────┤
│  可浇铸物品 (3/5)                            │  ← 浇筑配方区
│  ┌────────┐ ┌────────┐                       │
│  │ [物品]  │ │ [物品]  │                      │  ← 浇铸卡片
│  │ 90 mB  │ │ 144 mB │                      │
│  └────────┘ └────────┘                       │
├──────────────────────────────────────────────┤
│  可制作部件 (8)              [◀ 1/3 ▶]       │  ← 部件区 + 翻页
│  ┌────┐ ┌────┐ ┌────┐                        │
│  │头 │ │柄 │ │绑定│                          │  ← 部件卡片（默认折叠）
│  └────┘ └────┘ └────┘                        │
│  ┌────────────┐                              │
│  │ 展开后:     │                              │
│  │  名称       │                              │  ← 展开后显示属性与词条
│  │  消耗: 90mB│                              │
│  │  耐久: 250 │                              │
│  │  词条: ...  │                              │
│  └────────────┘                              │
├──────────────────────────────────────────────┤
│  右键 / ESC 关闭                             │  ← 底部提示
└──────────────────────────────────────────────┘
```

#### 信息来源

| 信息 | 来源 |
|------|------|
| 流体数量 | 汇总所有冶炼炉罐中的同种流体量（`FluidDetailScreen.resolveActualAmount`） |
| 冶炼炉温度 | `SmelteryTemperatureReader` 1 秒缓存 |
| 容量 | `SmelteryBlockEntity.getTank().getCapacity()` |
| 浇铸配方 | `CastingRecipeHelper.getAllCastingOutputs(fluidStack)`（异步加载） |
| 可制作部件 | `FluidPartDataCache.get(fluidStack)`（按材料 ID 分组，每个材料一页） |
| 部件属性 | `IMaterialStats.getLocalizedInfo()` |
| 词条 | `IMaterialRegistry.getTraits(materialId, statType)` 或 `getDefaultTraits(materialId)` |

#### 异步加载

打开详情页时，后台线程立即开始：
1. 加载所有浇铸配方（过滤掉 `IMaterialItem` 输出，避免与部件区重复）
2. 加载 `FluidPartData`（部件 + 属性 + 词条）
3. 加载完成后通过 `Minecraft.getInstance().execute` 切回主线程
4. 设置 `isLoading = false`，触发重排

加载期间显示 `加载数据中...` / `Loading data...`。

#### 部件卡片交互

| 操作 | 行为 |
|------|------|
| 点击折叠部件卡片 | 展开（250ms 立方缓出 + 150ms 内容淡入） |
| 点击已展开部件卡片 | 折叠 |
| 同时只能展开一个 | （实际上不限制，可同时展开多个） |
| 鼠标悬停词条标签 | 显示该词条的详细描述（tooltip） |
| 翻页箭头 `◀` / `▶` | 切换到上一页 / 下一页（按材料分组） |
| 翻页键盘 ← / → | 同上 |
| 搜索框输入 | 过滤浇铸物品 + 部件（按物品/部件名匹配，非拼音） |

#### 分页规则

详情页的「可制作部件」按**材料 ID** 分页：

- **基础材料页**：直接由该流体熔炼得到的材料（如「熔融铁」→「铁」）
- **复合材料页**：以该流体为输入之一合成的复合材料（如「熔融青铜」→「青铜（由铜+锡复合）」）
- 每页独立显示该材料可制作的所有部件
- 复合材料页仅在材料具有 `HeadMaterialStats`/`HandleMaterialStats`/`LimbMaterialStats` 时显示维修工具包

#### 与冶炼炉 GUI 的关系

详情页通过以下机制实现「不关闭冶炼炉」：

1. 打开详情页前，捕获当前 Screen（即 SmelteryScreen）作为 `savedScreen`
2. 详情页的 `render` 方法第一步：调用 `savedScreen.render(poseStack, -1, -1, partialTick)`——把冶炼炉 GUI 画出来
3. 然后填充半透明黑色覆盖层 `0x80000000`
4. 在 z=500 层绘制详情窗口
5. 关闭时调用 `mc.setScreen(savedScreen)`，恢复冶炼炉 GUI
6. 主模组的 `onScreenInit` 检测到 `FluidDetailScreen` 时早返回，**不**移除 `searchPanel` 的渲染注册
7. 滚动位置快照在 `openFluidDetailScreen` 时保存，恢复时由 `restoreScrollSnapshotIfPresent` 应用

> 💡 这种「渲染上一个屏幕」的技巧让用户感知到一个连续的体验——冶炼炉始终可见，详情页只是浮在上层。

#### 屏幕尺寸自适应

详情窗口尺寸：

- **默认**：宽 400 像素，高 480 像素
- **小屏自适应**：宽 = `min(440, screenWidth - 20)`，高 = `min(540, screenHeight - 20)`
- 居中显示
- 改变窗口大小时自动重新布局

---

#

---

## English

## e-fluid-detail-screen

## Fluid Detail Screen

The Fluid Detail Screen is a **floating window** opened by right-clicking any fluid card body. It shows the fluid's casting recipes, craftable parts, stats, and traits — **without closing the Smeltery GUI** — so you can keep operating the smeltery while reading the detail.

#### Opening & Closing

| Action | Behavior |
|--------|----------|
| Right-click fluid card **body** | Opens the detail screen |
| Click the `✕` close button at the top-right | Closes the detail screen, restores the Smeltery GUI |
| Press `ESC` | Closes the detail screen, restores the Smeltery GUI |
| Click outside the detail window | Closes the detail screen, restores the Smeltery GUI |

> 💡 Closing precisely restores the prior state — **current tab, scroll position, search keyword are all preserved**. This is implemented via a snapshot taken before opening and restored after closing.

#### Window Layout

```
┌──────────────────────────────────────────────┐
│  [icon] Fluid Details                      ✕ │  ← Title bar + close button
├──────────────────────────────────────────────┤
│  Amount: 270 mB                              │  ← Fluid amount (summed across all smeltery tanks)
│  Temperature: 800°C                          │  ← Current smeltery temperature
│  Capacity: 1440 mB                           │  ← Total smeltery capacity
├──────────────────────────────────────────────┤
│  [Search...]                                 │  ← Detail-screen search box
├──────────────────────────────────────────────┤
│  Castable Items (3/5)                        │  ← Casting recipes section
│  ┌────────┐ ┌────────┐                       │
│  │ [item] │ │ [item] │                       │  ← Casting cards
│  │ 90 mB  │ │ 144 mB │                       │
│  └────────┘ └────────┘                       │
├──────────────────────────────────────────────┤
│  Craftable Parts (8)         [◀ 1/3 ▶]       │  ← Parts section + pagination
│  ┌────┐ ┌────┐ ┌────┐                         │
│  │Head│ │Bind│ │Grip │                        │  ← Part cards (collapsed by default)
│  └────┘ └────┘ └────┘                         │
│  ┌────────────┐                              │
│  │ Expanded:   │                              │
│  │  Name       │                              │  ← Expanded shows stats & traits
│  │  Cost: 90mB │                              │
│  │  Durab: 250 │                              │
│  │  Traits:... │                              │
│  └────────────┘                              │
├──────────────────────────────────────────────┤
│  Right-click / ESC to close                 │  ← Footer hint
└──────────────────────────────────────────────┘
```

#### Information Sources

| Info | Source |
|------|--------|
| Fluid amount | Sum across all smeltery tanks (`FluidDetailScreen.resolveActualAmount`) |
| Smeltery temperature | `SmelteryTemperatureReader` 1-second cache |
| Capacity | `SmelteryBlockEntity.getTank().getCapacity()` |
| Casting recipes | `CastingRecipeHelper.getAllCastingOutputs(fluidStack)` (async) |
| Craftable parts | `FluidPartDataCache.get(fluidStack)` (grouped by material ID; one page per material) |
| Part stats | `IMaterialStats.getLocalizedInfo()` |
| Traits | `IMaterialRegistry.getTraits(materialId, statType)` or `getDefaultTraits(materialId)` |

#### Async Loading

On open, a background thread immediately:
1. Loads all casting recipes (filtering out `IMaterialItem` outputs to avoid duplicating the parts section)
2. Loads `FluidPartData` (parts + stats + traits)
3. On completion, hops back to the main thread via `Minecraft.getInstance().execute`
4. Sets `isLoading = false` and triggers a relayout

While loading, the screen shows `加载数据中...` / `Loading data...`.

#### Part Card Interaction

| Action | Behavior |
|--------|----------|
| Click a collapsed part card | Expand (250ms cubic ease-out + 150ms content fade-in) |
| Click an expanded part card | Collapse |
| Multiple expanded simultaneously | Allowed (no limit) |
| Hover a trait tag chip | Show that trait's full description as a tooltip |
| Page arrows `◀` / `▶` | Previous / next page (grouped by material) |
| Page keys ← / → | Same as arrows |
| Search box input | Filter casting items + parts (by item/part name, NOT pinyin) |

#### Pagination Rules

The "Craftable Parts" section paginates by **material ID**:

- **Base material page**: the material directly produced by melting this fluid (e.g. "Molten Iron" → "Iron")
- **Composite material pages**: composite materials synthesized using this fluid as one of the inputs (e.g. "Molten Bronze" → "Bronze (composite from Copper + Tin)")
- Each page independently shows every part craftable from that material
- Composite pages only show repair kits if the material has `HeadMaterialStats`/`HandleMaterialStats`/`LimbMaterialStats`

#### Relationship with the Smeltery GUI

The "doesn't close the Smeltery" effect is achieved by:

1. Before opening the detail screen, capture the current Screen (the SmelteryScreen) as `savedScreen`
2. The detail screen's `render` method first calls `savedScreen.render(poseStack, -1, -1, partialTick)` — drawing the Smeltery GUI underneath
3. Then it fills a 50%-black overlay (`0x80000000`) on top
4. Then draws the detail window at z=500
5. On close, `mc.setScreen(savedScreen)` re-installs the Smeltery GUI as the current screen
6. The main mod's `onScreenInit` detects `FluidDetailScreen` and returns early, **NOT** removing `searchPanel` from the Smeltery's renderables
7. Scroll snapshot is saved in `openFluidDetailScreen` and applied via `restoreScrollSnapshotIfPresent` on restore

> 💡 This "render the previous screen" trick makes the experience feel continuous — the smeltery is always visible; the detail screen just floats on top.

#### Screen-Size Adaptation

Detail window dimensions:

- **Default**: 400 wide × 480 tall
- **Small-screen adaptation**: width = `min(440, screenWidth - 20)`, height = `min(540, screenHeight - 20)`
- Centered on screen
- Auto-relayouts on window resize

---
