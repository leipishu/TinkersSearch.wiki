[中文](#中文) | [English](#english)

---

## 中文

## c-滚动条交互

## 滚动条交互

TinkersSearch 的搜索面板支持两种滚动方式：**鼠标滚轮** 和 **滚动条拖拽**。每个滚动区域都是独立的，互不影响。

#### 鼠标滚轮

| 状态 | 行为 |
|------|------|
| 鼠标在面板内 | 滚动事件被面板拦截，触发当前 Tab 对应区域的滚动 |
| 鼠标在面板外 | 滚动事件由 Minecraft 原版处理 |
| 详情页打开 | 面板不响应滚轮；详情页有自己的滚动逻辑 |
| 面板动画中 | 不响应滚轮 |

**滚动速度**：固定为 `SCROLL_SPEED = 16` 像素/格（每格滚轮）。

**滚动方向**：向下滚动 → 内容向上滚动（即 scrollOffset 增大）；向上滚动 → 内容向下滚动（scrollOffset 减小）。

#### 冶炼炉 Tab 的智能滚动

由于冶炼炉 Tab 有两个独立区域（收藏区 + 冶炼炉区），鼠标滚轮的滚动目标根据 Y 坐标自动判断：

```
y < 收藏区结束 y   → 滚动收藏区
y ≥ 冶炼炉区开始 y → 滚动冶炼炉区
```

#### 滚动条拖拽

每个可滚动区域右侧都有一条细窄滚动条：

```
│                           │▌│  ← 4 像素宽滚动条
│   [卡片]   [卡片]          │ │
│   [卡片]   [卡片]          │ │
│   [卡片]   [卡片]          │█│  ← 当前滑块位置
│   [卡片]   [卡片]          │ │
│                           │ │
```

**交互行为：**

| 操作 | 行为 |
|------|------|
| 鼠标按下滚动条轨道 | 开始拖拽 |
| 鼠标拖动 | 滑块跟随，offset 按比例缩放（详见下方算法） |
| 鼠标释放 | 结束拖拽 |
| 鼠标按下轨道空白处 | 当前版本不跳转（仅响应滑块拖拽） |

#### 拖拽映射算法

滑块的位置和内容偏移量按比例映射：

```
滑块高度: thumbH = max(16, trackHeight * thumbRatio)
   thumbRatio 默认 = 0.3
可拖动像素: scrollablePixels = trackHeight - thumbH
缩放系数: scale = maxOffset / scrollablePixels
新偏移:   newOffset = dragStartOffset + (mouseY - dragStartMouseY) * scale
```

**这种按内容比例映射的优势：**
- 当内容远大于视口（滑块很短）时，每像素鼠标移动对应较多内容滚动
- 当内容接近视口大小时（滑块较长），每像素鼠标移动对应较少内容滚动
- 拖拽手感始终与内容量匹配，不会因滑块短而难以精确控制

#### 滚动条视觉规范

| 元素 | 颜色 | 说明 |
|------|------|------|
| 轨道（track） | `0x33FFFFFF` | 半透明白色 |
| 滑块（thumb）默认 | `0x99FFFFFF` | 60% 白色 |
| 滑块悬停 | `0xCCFFFFFF` | 80% 白色 |
| 滑块拖拽中 | `0xCCFFFFFF` | 80% 白色 |
| 滑块最小高度 | 16 像素 | 防止过短不可见 |
| 滑块比例 | 0.3 | 视口/内容比例 |
| 轨道宽度 | 4 像素 | 视觉简洁 |
| 滚动条右侧内边距 | 2 像素 | 不贴边 |
| 悬停横向容差 | 0 像素 | 点击必须精确命中轨道 |

#### 五个独立滚动偏移

整个面板维护 **5 个独立的滚动偏移量**：

| 偏移 | 用途 | 所在 Tab |
|------|------|---------|
| `scrollOffset` | 冶炼炉区流体列表 | 冶炼炉 Tab |
| `favScrollOffset` | 收藏区流体列表 | 冶炼炉 Tab |
| `allMaterialsScrollOffset` | 全部材料列表 | 材料 Tab |
| `alloyMaterialsScrollOffset` | 合金材料列表 | 合金 Tab（材料选择阶段） |
| `alloyResultsScrollOffset` | 合金结果列表 | 合金 Tab（结果查看阶段） |

每个偏移都有对应的 `maxScrollOffset`，由 `updateMaxScrollOffset()` 动态计算：
```
totalRows = ceil(size / ITEMS_PER_ROW)
totalContentHeight = totalRows * (CARD_HEIGHT + CARD_SPACING) - CARD_SPACING
maxOffset = max(0, totalContentHeight - areaHeight)
```

#### 滚动条共享机制

合金 Tab 的「材料列表」与「结果列表」**共用同一个 UI 滚动条**，但底层偏移量不同：

```java
public int getAlloyScrollOffset() {
    if (alloyHandler.getSelectedMaterial() == null) {
        return alloyMaterialsScrollOffset;  // 材料选择阶段
    } else {
        return alloyResultsScrollOffset;  // 结果查看阶段
    }
}
```

这避免了两个独立滚动条的 UI 重复，同时保持各阶段的状态独立。

#### 滚动位置快照

打开 [流体详情页](Fluid-Detail-Screen#c-流体详情页) 时，面板会调用 `saveScrollSnapshot()` 保存所有 5 个偏移量。关闭详情页回到冶炼炉 GUI 时，由 `restoreScrollSnapshotIfPresent()` 恢复：

- 保存时机：`openFluidDetailScreen(fluid)` 调用前
- 恢复时机：`onScreenInit` 检测到 SmelteryScreen 重新初始化时
- 恢复后：所有滚动偏移精确还原，包括 clamp 到当前 `maxScrollOffset` 以防数据变化

#### 滚动重置时机

下列操作会将相关滚动偏移重置为 0：

| 操作 | 重置范围 |
|------|---------|
| 切换 Tab | 所有 5 个偏移（`resetScrollOffsets`） |
| 关闭面板（动画开始） | 所有 5 个偏移 |
| 选中合金材料 | 仅 `alloyResultsScrollOffset` |
| 返回合金材料列表 | 仅 `alloyMaterialsScrollOffset` |
| 数据刷新（refreshMoltenFluids） | 不重置（保持当前位置，clamp 到新 max） |

---

#

---

## English

## e-scrollbar-interaction

## Scrollbar Interaction

The TinkersSearch panel supports two scrolling methods: **mouse wheel** and **scrollbar drag**. Each scrollable region is independent.

#### Mouse Wheel

| State | Behavior |
|-------|----------|
| Cursor inside panel | Wheel event intercepted by panel; scrolls the current tab's region under the cursor |
| Cursor outside panel | Wheel event handled by vanilla Minecraft |
| Detail screen open | Panel ignores wheel; detail screen has its own scroll |
| Panel animating | Wheel ignored |

**Scroll speed**: fixed at `SCROLL_SPEED = 16` pixels per notch.

**Direction**: wheel down → content scrolls up (scrollOffset increases); wheel up → content scrolls down (scrollOffset decreases).

#### Smart Scrolling on the Smeltery Tab

The Smeltery tab has two independent regions (Favorites + Smeltery), and the wheel target is decided by Y coordinate:

```
y < favorites-section-end-y   → scroll favorites
y ≥ smeltery-section-start-y   → scroll smeltery
```

#### Scrollbar Drag

Every scrollable region has a thin scrollbar on its right edge:

```
│                           │▌│  ← 4-pixel-wide scrollbar
│   [card]   [card]          │ │
│   [card]   [card]          │ │
│   [card]   [card]          │█│  ← current thumb position
│   [card]   [card]          │ │
│                           │ │
```

**Interactions:**

| Action | Behavior |
|--------|----------|
| Mouse-down on the scrollbar track | Begin drag |
| Mouse drag | Thumb follows; offset scales proportionally (see algorithm below) |
| Mouse release | End drag |
| Mouse-down on empty track | Currently no jump (drag-only) |

#### Drag-Mapping Algorithm

The thumb position and content offset are mapped proportionally:

```
Thumb height: thumbH = max(16, trackHeight * thumbRatio)
   default thumbRatio = 0.3
Scrollable pixels: scrollablePixels = trackHeight - thumbH
Scale:             scale = maxOffset / scrollablePixels
New offset:        newOffset = dragStartOffset + (mouseY - dragStartMouseY) * scale
```

**Why content-ratio mapping is better:**
- When content is much larger than viewport (short thumb): each pixel of mouse movement scrolls a lot of content
- When content is close to viewport size (long thumb): each pixel of mouse movement scrolls a little content
- Drag feel always matches content size — no fiddly short-thumb issues

#### Scrollbar Visual Specification

| Element | Color | Note |
|---------|-------|------|
| Track | `0x33FFFFFF` | 20% white |
| Thumb default | `0x99FFFFFF` | 60% white |
| Thumb hovered | `0xCCFFFFFF` | 80% white |
| Thumb dragging | `0xCCFFFFFF` | 80% white |
| Thumb min height | 16 px | Prevents invisibility |
| Thumb ratio | 0.3 | viewport/content ratio |
| Track width | 4 px | Visually minimal |
| Right padding | 2 px | Not flush to edge |
| Horizontal tolerance | 0 px | Clicks must hit the track exactly |

#### Five Independent Scroll Offsets

The panel maintains **5 independent scroll offsets**:

| Offset | Use | Tab |
|--------|-----|-----|
| `scrollOffset` | Smeltery fluid list | Smeltery |
| `favScrollOffset` | Favorites fluid list | Smeltery |
| `allMaterialsScrollOffset` | All materials list | Materials |
| `alloyMaterialsScrollOffset` | Alloy materials list | Alloy (selection stage) |
| `alloyResultsScrollOffset` | Alloy results list | Alloy (results stage) |

Each offset has its own `maxScrollOffset`, computed dynamically by `updateMaxScrollOffset()`:
```
totalRows = ceil(size / ITEMS_PER_ROW)
totalContentHeight = totalRows * (CARD_HEIGHT + CARD_SPACING) - CARD_SPACING
maxOffset = max(0, totalContentHeight - areaHeight)
```

#### Shared Scrollbar Trick

The Alloy tab's "materials list" and "results list" **share the same UI scrollbar** but use different underlying offsets:

```java
public int getAlloyScrollOffset() {
    if (alloyHandler.getSelectedMaterial() == null) {
        return alloyMaterialsScrollOffset;  // materials stage
    } else {
        return alloyResultsScrollOffset;  // results stage
    }
}
```

This avoids duplicating scrollbar UI for two stages while keeping their state independent.

#### Scroll Snapshots

When opening the [Fluid Detail Screen](Fluid-Detail-Screen#e-fluid-detail-screen), the panel calls `saveScrollSnapshot()` capturing all five offsets. When the Smeltery GUI is reinitialized after closing the detail screen, `restoreScrollSnapshotIfPresent()` restores them:

- Save time: just before `openFluidDetailScreen(fluid)`
- Restore time: when `onScreenInit` detects the SmelteryScreen re-initializing
- Restore behavior: each offset is clamped to its current `maxScrollOffset` (in case data changed)

#### Reset Timing

The following operations reset relevant scroll offsets to 0:

| Operation | Reset Scope |
|-----------|-----------|
| Switch tab | All 5 offsets (`resetScrollOffsets`) |
| Hide panel (animation starts) | All 5 offsets |
| Select alloy material | Only `alloyResultsScrollOffset` |
| Back to alloy materials list | Only `alloyMaterialsScrollOffset` |
| Data refresh (refreshMoltenFluids) | Not reset (preserves position; clamped to new max) |

---
