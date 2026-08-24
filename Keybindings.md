[中文](#中文) | [English](#english)

---

## 中文

## c-按键绑定

## 按键绑定

TinkersSearch 只注册了一个真正的按键绑定（可通过 Minecraft 控制菜单自定义），其余交互通过鼠标完成。

#### 键盘按键

| 按键 | 动作 | 可自定义 |
|------|------|---------|
| `F` | 切换搜索面板（展开/收起） | ✅ 可在控制菜单修改 |
| `ESC` | 取消搜索框焦点 / 关闭详情页 | ❌ Minecraft 默认行为 |
| `Enter` / `小键盘 Enter` | 提交搜索（取消焦点，保留过滤） | ❌ 同上 |
| `Backspace` | 在搜索框中删除前一个字符 | ❌ 同上 |
| `Delete` | 在搜索框中删除后一个字符 | ❌ 同上 |
| `←` / `→` | 在搜索框中移动光标 | ❌ 同上 |
| `Home` / `End` | 跳到搜索框开头 / 末尾 | ❌ 同上 |
| `↑` / `↓` | 详情页内滚动详情内容 | ❌ 同上 |
| `←` / `→`（详情页） | 详情页部件分页上一页 / 下一页 | ❌ 同上 |
| `A`（鼠标悬停图标时） | 添加到 JEI 书签 | ❌ 仅 1.18.2 |

> ⚠️ 1.6.0 之前的版本中，`Backspace` 在合金模式下能删除 `/a/` 前缀并退出合金模式。**该行为已废弃**——合金模式现在通过独立 Tab 切换。

#### 鼠标交互

| 操作 | 对象 | 行为 |
|------|------|------|
| 左键 | 左侧 Tab 按钮（`▶`） | 展开面板 |
| 左键 | 右侧 Tab 按钮（`◀`） | 收起面板 |
| 左键 | Tab 名称（冶炼炉/材料/合金） | 切换到该 Tab |
| 左键 | 搜索框 | 聚焦搜索框 |
| 左键 | 搜索框 ✕ 按钮 | 清空搜索内容 |
| 左键 | `↻刷新` 按钮 | 刷新流体列表与温度缓存 |
| 左键 | 流体卡片主体 | 将流体移至冶炼炉底部 |
| 左键 | 流体卡片图标 | 调用 JEI 配方 |
| 左键 | 卡片右上角星标 | 收藏/取消收藏 |
| 左键 | 滚动条滑块 | 开始拖拽滚动 |
| 左键 | 合金结果中材料名链接 | 跳转到该材料的合金查询 |
| 左键 | 合金结果顶部 `← 返回` 链接 | 返回材料列表 |
| 右键 | 流体卡片主体 | 打开 [流体详情页](Fluid-Detail-Screen#c-流体详情页) |
| 右键 | 流体卡片图标 | 调用 JEI 用途 |
| 滚轮 | 面板内任意位置 | 滚动当前区域（详见 [Scrollbar-Interaction](Scrollbar-Interaction#c-滚动条交互)） |

#### 点击冷却

为防止误触，所有卡片点击有 **500ms 冷却**（`CLICK_COOLDOWN = 500`）：

- 同一张卡片在 500ms 内重复点击 → 后续点击被忽略
- 不同卡片之间的点击 → 不受影响
- 这是单卡片的去抖动，不是全局冷却

#### 面板切换冷却

`F` 键切换面板有 **200ms 冷却**（`TOGGLE_COOLDOWN = 200`）：

- 快速连按 `F` → 仅第一次生效
- 防止按键抖动导致面板状态错乱

#### 自定义按键

1. 打开 Minecraft **选项 → 控制 → 按键绑定**
2. 找到 **Tinker's Search** 分类
3. 找到 **Toggle Panel** 条目
4. 点击右侧的按键框
5. 按下您想要的按键
6. 点击 **完成** 保存

#### 自定义按键的限制

- 仅 `F` 键可自定义
- 其他按键（ESC、Enter、Backspace 等）由 Minecraft 原版控制
- 不能将面板切换绑定到鼠标按键
- 不能将面板切换绑定到组合键（如 Ctrl+F）

#### 冲突处理

如果您的 `F` 键与其他模组冲突（如某些模组用 `F` 切换物品），可以：

1. 修改 TinkersSearch 的 `F` 键为其他键（如 `G`、`V`）
2. 或修改冲突模组的按键
3. 两个模组同时按 `F` 时会**都触发**（Forge 不会自动屏蔽）

---

#

---

## English

## e-keybindings

## Keybindings

TinkersSearch registers only one true keybinding (customizable via Minecraft's Controls menu); all other interactions are mouse-based.

#### Keyboard Keys

| Key | Action | Customizable |
|-----|--------|--------------|
| `F` | Toggle the search panel (show/hide) | ✅ Editable in Controls menu |
| `ESC` | Unfocus search box / Close detail screen | ❌ Vanilla default |
| `Enter` / `Keypad Enter` | Submit search (unfocus, keep filter) | ❌ Vanilla |
| `Backspace` | Delete previous character in search box | ❌ Vanilla |
| `Delete` | Delete next character in search box | ❌ Vanilla |
| `←` / `→` | Move cursor in search box | ❌ Vanilla |
| `Home` / `End` | Jump to start / end of search text | ❌ Vanilla |
| `↑` / `↓` | Scroll content inside the detail screen | ❌ Vanilla |
| `←` / `→` (in detail screen) | Previous / next parts page | ❌ Vanilla |
| `A` (hovering icon) | Add to JEI bookmarks | ❌ 1.18.2 only |

> ⚠️ Prior to 1.6.0, `Backspace` in alloy mode would delete the `/a/` prefix and exit alloy mode. **This behavior is deprecated** — alloy mode is now a dedicated tab.

#### Mouse Interactions

| Action | Target | Behavior |
|--------|--------|----------|
| Left click | Left Tab button (`▶`) | Expand panel |
| Left click | Right Tab button (`◀`) | Collapse panel |
| Left click | Tab name (Smeltery/Materials/Alloy) | Switch to that tab |
| Left click | Search box | Focus search box |
| Left click | Search box ✕ button | Clear search text |
| Left click | `↻Refresh` button | Refresh fluid list & temperature cache |
| Left click | Fluid card body | Move fluid to the bottom of the smeltery |
| Left click | Fluid card icon | Open JEI recipes |
| Left click | Star icon (top-right of card) | Toggle favorite |
| Left click | Scrollbar thumb | Begin scrollbar drag |
| Left click | Material-name link in alloy result | Jump to that material's alloy query |
| Left click | `← Back` link at top of alloy results | Return to materials list |
| Right click | Fluid card body | Open [Fluid Detail Screen](Fluid-Detail-Screen#e-fluid-detail-screen) |
| Right click | Fluid card icon | Open JEI usages |
| Wheel | Anywhere inside the panel | Scroll current region (see [Scrollbar-Interaction](Scrollbar-Interaction#e-scrollbar-interaction)) |

#### Click Cooldown

To prevent accidental double-clicks, every card click has a **500ms cooldown** (`CLICK_COOLDOWN = 500`):

- Clicking the same card within 500ms → subsequent clicks ignored
- Clicks on different cards → not affected
- This is per-card debouncing, not a global cooldown

#### Panel-Toggle Cooldown

The `F` key has a **200ms cooldown** when toggling the panel (`TOGGLE_COOLDOWN = 200`):

- Rapidly pressing `F` → only the first press takes effect
- Prevents key-bounce from corrupting panel state

#### Customizing Keys

1. Open Minecraft's **Options → Controls → Keybindings**
2. Find the **Tinker's Search** category
3. Find the **Toggle Panel** entry
4. Click the keybind box on the right
5. Press your desired key
6. Click **Done** to save

#### Customization Limits

- Only the `F` key is customizable
- Other keys (ESC, Enter, Backspace, etc.) are controlled by vanilla Minecraft
- The panel-toggle cannot be bound to a mouse button
- The panel-toggle cannot be bound to a key combo (e.g. Ctrl+F)

#### Conflict Handling

If your `F` key conflicts with another mod (some mods use `F` to swap items), you can:

1. Rebind TinkersSearch's `F` to another key (e.g. `G`, `V`)
2. Or rebind the conflicting mod's key
3. When both mods use `F`, both will trigger on press (Forge doesn't auto-block)

---
