[中文](#中文) | [English](#english)

---

## 中文

## c-收藏功能

## 收藏功能

收藏系统让您标记常用流体以便快速访问。每个卡片右上角都有星标按钮，点击即可收藏/取消收藏；收藏列表持久化保存在本地文件中，跨游戏会话保留。

#### 使用方法

**1. 添加到收藏**
- 点击任意流体卡片右上角的 `☆` 灰色星标
- 星标变为黄色 `★`
- 该流体立即出现在面板顶部的「收藏」子区

**2. 取消收藏**
- 再次点击 `★` 黄色星标
- 星标变为灰色 `☆`
- 该流体从收藏区移除

**3. 收藏区的位置**
- 收藏区仅出现在 **冶炼炉 Tab**
- 位于搜索框下方、冶炼炉区上方
- 高度上限为面板高度的 35%
- 收藏为空时该区自动折叠（不占空间）
- 收藏区有独立的滚动条，与冶炼炉区互不干扰

**4. 收藏同步显示**
- 如果一个流体同时被收藏且在冶炼炉中：
  - 在收藏区显示其当前数量
  - 在冶炼炉区同样显示，且星标为 `★`
  - 流体被移至底部时，两个位置都显示绿色边框
- 如果一个流体被收藏但**不在冶炼炉中**：
  - 在收藏区显示 `N/A` 数量
  - 卡片变灰
  - 仍可点击星标取消收藏
  - 在「材料 Tab」中也会出现，并标记 `locked` 状态

**5. 跨 Tab 行为**
- 切换 Tab 不影响收藏列表（收藏是全局的，与 Tab 无关）
- 仅在「冶炼炉 Tab」可见收藏区
- 「材料 Tab」和「合金 Tab」不显示收藏区，但收藏的流体在卡片上仍显示 `★` 状态

#### 收藏卡片的可交互项

| 元素 | Locked 状态 | 正常状态 |
|------|------------|---------|
| 流体图标 | ✅ 可点击（JEI） | ✅ 可点击（JEI） |
| 卡片主体（左键） | ❌ 拦截（无法移至底部） | ✅ 移至底部 |
| 卡片主体（右键） | ✅ 可点击（打开详情页） | ✅ 可点击（打开详情页） |
| 星标按钮 | ✅ 可点击（取消收藏） | ✅ 可点击（取消收藏） |

#### 存储位置

收藏保存在：
```
.minecraft/config/tinkerssearch_favorites.json
```

**文件格式示例：**
```json
[
  { "fluidId": "tconstruct:molten_copper", "amount": 1 },
  { "fluidId": "tconstruct:molten_iron", "amount": 1 },
  { "fluidId": "tconstruct:molten_gold", "amount": 1 }
]
```

#### 持久化规则

- **存储内容**：仅保存流体的 registry ID（`fluidId` 字段）
- **不存储**：流体数量、NBT 标签（这些是动态的，不应跨会话保留）
- **加载时机**：模组加载时由静态初始化器调用 `FavoritesManager.load()`
- **保存时机**：每次 `toggleFavorite` 调用后立即 `save()`
- **格式**：JSON 数组，使用 pretty-printing Gson 序列化

#### 文件损坏处理

如果 `tinkerssearch_favorites.json` 文件损坏（如手动编辑错误）：
- 加载时捕获异常
- 清空收藏列表，不抛出错误
- 模组继续正常工作
- 下次 `toggleFavorite` 调用时会用新格式重写文件

#### 手动编辑

您可以手动编辑此文件：
1. 关闭 Minecraft
2. 编辑 `tinkerssearch_favorites.json`，确保 JSON 格式正确
3. 重新启动游戏

> ⚠️ 不要在游戏运行时编辑——`FavoritesManager.save()` 可能会覆盖您的修改。

#### 跨设备同步

将 `tinkerssearch_favorites.json` 复制到另一台机器的相同路径即可同步收藏列表：
- 收藏的流体如果在另一台机器上能找到对应 registry ID，即可正常显示
- 否则收藏列表仍保留 ID，但卡片无法渲染（这种情况极少）

---

#

---

## English

## e-favorites

## Favorites

The favorites system lets you bookmark frequently used fluids for quick access. Every card has a star button at the top-right; click to favorite/unfavorite. The favorites list is persisted to a local file across game sessions.

#### How to Use

**1. Add to Favorites**
- Click the gray `☆` star at the top-right of any fluid card
- The star turns yellow `★`
- The fluid immediately appears in the "Favorites" subsection at the top of the panel

**2. Remove from Favorites**
- Click the yellow `★` star again
- The star turns gray `☆`
- The fluid is removed from the Favorites section

**3. Location of the Favorites Section**
- Appears only on the **Smeltery tab**
- Located below the search box, above the smeltery section
- Height capped at 35% of the panel height
- Auto-collapses when empty (consumes no space)
- Has its own scrollbar independent of the smeltery section

**4. Sync Display**
- If a fluid is favorited AND in the smeltery:
  - The Favorites section shows its live amount
  - The Smeltery section also shows it, with a `★` star
  - When moved to the bottom, both locations show a green border
- If a fluid is favorited but **NOT in the smeltery**:
  - The Favorites section shows `N/A` as the amount
  - The card is dimmed
  - The star is still clickable to unfavorite
  - In the Materials tab, it also appears with a `locked` label

**5. Cross-Tab Behavior**
- Switching tabs does not affect the favorites list (favorites are global, not per-tab)
- The Favorites section is visible only on the **Smeltery tab**
- The Materials and Alloy tabs don't show a Favorites section, but favorited fluids still show `★` on their cards

#### Interactable Elements on Favorite Cards

| Element | Locked State | Normal State |
|---------|--------------|--------------|
| Fluid icon | ✅ Clickable (JEI) | ✅ Clickable (JEI) |
| Card body (left click) | ❌ Blocked (can't move to bottom) | ✅ Moves to bottom |
| Card body (right click) | ✅ Clickable (opens detail screen) | ✅ Clickable (opens detail screen) |
| Star button | ✅ Clickable (unfavorites) | ✅ Clickable (unfavorites) |

#### Storage

Favorites are stored at:
```
.minecraft/config/tinkerssearch_favorites.json
```

**Sample file format:**
```json
[
  { "fluidId": "tconstruct:molten_copper", "amount": 1 },
  { "fluidId": "tconstruct:molten_iron", "amount": 1 },
  { "fluidId": "tconstruct:molten_gold", "amount": 1 }
]
```

#### Persistence Rules

- **Stored**: only the registry ID (`fluidId` field)
- **NOT stored**: amount, NBT tags (these are dynamic and shouldn't survive a restart)
- **Load timing**: on mod load, `FavoritesManager.load()` is called by the static initializer
- **Save timing**: immediately after every `toggleFavorite` call
- **Format**: JSON array, serialized by a pretty-printing Gson

#### File-Corruption Handling

If `tinkerssearch_favorites.json` is corrupted (e.g. by manual mis-editing):
- The exception is caught during load
- The favorites list is cleared silently (no error thrown)
- The mod continues to work normally
- The next `toggleFavorite` call rewrites the file with the new format

#### Manual Editing

You can manually edit this file:
1. Close Minecraft
2. Edit `tinkerssearch_favorites.json` ensuring the JSON format is valid
3. Restart the game

> ⚠️ Do NOT edit while the game is running — `FavoritesManager.save()` may overwrite your changes.

#### Cross-Device Sync

Copy `tinkerssearch_favorites.json` to the same path on another machine to sync favorites:
- If the registry ID resolves to a real fluid on the other machine, the favorite displays normally
- Otherwise the entry is retained but the card can't render (extremely rare)

---
