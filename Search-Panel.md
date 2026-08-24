[中文](#中文) | [English](#english)

---

### 搜索面板 {#c-搜索面板}

#### 布局说明

```
┌─────────────────────────────────────┐
│  Tinker's Search          [刷新]    │  ← 标题栏
├─────────────────────────────────────┤
│  [搜索框...]              10/25     │  ← 搜索框（实时过滤）
├─────────────────────────────────────┤
│  ★ 收藏 (3)                       │  ← 收藏区域
│  ┌──────┐ ┌──────┐                │
│  │⭐铜   │ │⭐铁   │                │  ← 收藏卡片
│  │ 90mB  │ │ 144mB │                │
│  └──────┘ └──────┘                │
├─────────────────────────────────────┤
│  ⚙️ 冶炼炉 (5)                    │  ← 冶炼炉区域
│  ┌──────┐ ┌──────┐                │
│  │🟢铜   │ │🔥金   │                │  ← 流体卡片
│  │ 90mB  │ │ 288mB │                │  （绿色边框 = 在底部）
│  └──────┘ └──────┘                │
│  ┌──────┐ ┌──────┐                │
│  │  锡   │ │  银   │                │
│  │ 72mB  │ │ 144mB │                │
│  └──────┘ └──────┘                │
│                           [滚动条]  │
└─────────────────────────────────────┘
```

#### 搜索框功能

| 功能 | 说明 |
|------|------|
| 实时过滤 | 输入内容时列表同步过滤 |
| 数量显示 | 显示 `匹配数/总数` |
| 焦点指示 | 聚焦时显示蓝色边框 |
| 快捷键拦截 | 聚焦时拦截所有游戏快捷键 |

#### 流体卡片

| 元素 | 交互方式 |
|------|----------|
| 流体图标 | 点击打开 JEI（左键配方 / 右键用途） |
| 流体名称 | 显示流体名称 |
| 数量 | 以 mB 或 B 显示流体数量 |
| 星标按钮 | 点击收藏/取消收藏 |
| 卡片主体 | 点击将流体移至底部 |

**卡片颜色说明：**
- 🔵 蓝色边框：悬停状态
- 🟢 绿色边框：流体在冶炼炉底部
- ⚪ 无边框：普通状态

---

---

### Search Panel {#e-search-panel}

#### Layout

```
┌─────────────────────────────────────┐
│  Tinker's Search          [Refresh] │  ← Title Bar
├─────────────────────────────────────┤
│  [Search...]              10/25     │  ← Search Box
├─────────────────────────────────────┤
│  ★ Favorites (3)                   │  ← Favorites Section
│  ┌──────┐ ┌──────┐                │
│  │⭐Copper│ │⭐Iron  │                │  ← Favorite Cards
│  │ 90mB  │ │ 144mB │                │
│  └──────┘ └──────┘                │
├─────────────────────────────────────┤
│  ⚙️ Smeltery (5)                   │  ← Smeltery Section
│  ┌──────┐ ┌──────┐                │
│  │🟢Copper│ │🔥Gold  │                │  ← Fluid Cards
│  │ 90mB  │ │ 288mB │                │  (Green border = at bottom)
│  └──────┘ └──────┘                │
│  ┌──────┐ ┌──────┐                │
│  │  Tin  │ │ Silver│                │
│  │ 72mB  │ │ 144mB │                │
│  └──────┘ └──────┘                │
│                           [Scroll]  │
└─────────────────────────────────────┘
```

#### Search Box Features

| Feature | Description |
|---------|-------------|
| Real-time filter | Filters as you type |
| Count display | Shows `matched/total` fluids |
| Focus indicator | Blue border when focused |
| Shortcut blocking | Blocks all shortcuts when focused |

#### Fluid Cards

| Element | Interaction |
|---------|-------------|
| Fluid Icon | Click to open JEI (L/R click) |
| Fluid Name | Displays fluid name |
| Amount | Displays amount in mB or B |
| Star Button | Click to favorite/unfavorite |
| Card Body | Click to move fluid to bottom |

**Card Colors:**
- 🔵 Blue border: Hovered
- 🟢 Green border: Fluid is at the bottom
- ⚪ No border: Normal state

---
