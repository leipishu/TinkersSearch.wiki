[中文](#中文) | [English](#english)

---

## 中文

## c-快速开始

## 快速开始

本指南用 7 步带您熟悉 TinkersSearch 的核心工作流。

#### 基本操作

**1. 打开冶炼炉 GUI**
- 右键点击冶炼炉控制器（Smeltery Controller）

**2. 呼出搜索面板**
- 按 **F** 键，或
- 点击屏幕左侧的 **Tab 按钮**（`▶`）
- 面板会以 350ms 滑入动画从屏幕左侧展开

**3. 切换 Tab**
- 点击面板顶部的 **冶炼炉 / 材料 / 合金** 三个 Tab 之一
- 每次切换会重置滚动位置并刷新数据
- Tab 栏下方搜索框样式会随当前 Tab 改变（合金 Tab 时为暖金色）

**4. 搜索流体**
- 点击搜索框使其聚焦（蓝边）
- 输入流体名称、注册名或拼音：
  - 显示名：`铜` / `Copper`
  - 注册名：`copper` / `gold`
  - 拼音全拼：`tong`、`tie`
  - 拼音首字母：`t`、`rt`（匹配 `熔融铁`）
- 列表实时过滤，右上角显示 `匹配数/总数`

**5. 浏览全部材料（可选）**
- 切换到 **材料** Tab
- 列出所有合金相关流体（不只限于当前冶炼炉内的）
- 不在冶炼炉中的流体显示 `不在冶炼炉中` / `N/A`（`locked` 状态，不可移动）

**6. 与流体交互**
- **左键点击卡片主体**：将该流体移至冶炼炉最底部（被移至底部的卡片会有绿色边框高亮）
- **右键点击卡片主体**：打开 [流体详情页](Fluid-Detail-Screen#c-流体详情页)，查看浇筑配方、可制作部件、属性与词条
- **左键点击流体图标**：调用 JEI 查看配方（需安装 JEI）
- **右键点击流体图标**：调用 JEI 查看用途（需安装 JEI）
- **鼠标悬停图标时按 `A` 键**：添加到 JEI 书签（仅 1.18.2）

**7. 关闭面板**
- 再次按 **F** 键，或
- 点击面板右侧的 **Tab 按钮**（`◀`）
- 也可关闭冶炼炉 GUI，面板会自动收起

#### 视频速览（文字版）

```
冶炼炉已打开 → 按 F → 面板从左侧滑入
  ↓
顶部 Tab：[冶炼炉] [材料] [合金]
  ↓
点击搜索框 → 输入 "tong" → 列表过滤出 "铜"
  ↓
右键 "铜" 卡片 → 流体详情页弹出
  ↓
ESC 关闭详情页 → 面板回到原位置、原 Tab、原滚动位置
```

> 💡 详情页关闭后，面板会恢复到打开详情前的状态（Tab、滚动位置、搜索关键词全部保留），这是通过快照机制实现的，详见 [Fluid Detail Screen](Fluid-Detail-Screen#c-流体详情页)。

---

#

---

## English

## e-quick-start

## Quick Start

Seven steps to get familiar with the core TinkersSearch workflow.

#### Basic Usage

**1. Open the Smeltery GUI**
- Right-click the Smeltery Controller

**2. Summon the Search Panel**
- Press **F**, or
- Click the **Tab button** on the left side of the screen (`▶`)
- The panel slides in from the left with a 350ms animation

**3. Switch Tabs**
- Click one of **Smeltery / Materials / Alloy** at the top of the panel
- Each switch resets scroll positions and refreshes data
- The search box restyles based on the active tab (warm gold on Alloy)

**4. Search Fluids**
- Click the search box to focus it (blue border)
- Type a fluid name, registry name, or pinyin:
  - Display name: `Copper` / `铜`
  - Registry name: `copper` / `gold`
  - Full pinyin: `tong`, `tie`
  - Pinyin initials: `t`, `rt` (matches `Molten Iron / 熔融铁`)
- The list filters in real time; the count `matched/total` is shown top-right

**5. Browse All Materials (Optional)**
- Switch to the **Materials** tab
- Lists every alloy-relevant fluid (not just those currently in the smeltery)
- Fluids not in the smeltery display `N/A` (the `locked` state — cannot be moved)

**6. Interact with Fluids**
- **Left-click card body**: move the fluid to the bottom of the smeltery (highlighted with a green border)
- **Right-click card body**: open the [Fluid Detail Screen](Fluid-Detail-Screen#e-fluid-detail-screen) showing casting recipes, craftable parts, stats, and traits
- **Left-click fluid icon**: open JEI recipes (requires JEI)
- **Right-click fluid icon**: open JEI usages (requires JEI)
- **Press `A` while hovering the icon**: add to JEI bookmarks (1.18.2 only)

**7. Close the Panel**
- Press **F** again, or
- Click the **Tab button** on the right side of the panel (`◀`)
- Closing the Smeltery GUI also auto-collapses the panel

#### Quick Visual Overview

```
Smeltery open → Press F → panel slides in from the left
  ↓
Top tabs: [Smeltery] [Materials] [Alloy]
  ↓
Click search box → type "tong" → list filters to "Copper"
  ↓
Right-click "Copper" card → fluid detail screen pops up
  ↓
ESC closes the detail screen → panel returns to its previous tab, scroll, and keyword
```

> 💡 After closing the detail screen, the panel restores exactly to its prior state (tab, scroll position, search keyword) via a snapshot mechanism. See [Fluid Detail Screen](Fluid-Detail-Screen#e-fluid-detail-screen).

---
