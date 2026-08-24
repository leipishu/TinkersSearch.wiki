[中文](#中文) | [English](#english)

---

## 中文

## c-配置

## 配置

TinkersSearch 是 **纯客户端模组**，没有专门的配置文件。所有可调参数都是源码常量，需要修改后重新编译。

#### 客户端持久化数据

| 文件 | 内容 | 由谁写入 |
|------|------|---------|
| `.minecraft/options.txt` | `key.tinkerssearch.toggle_panel` 按键映射 | Minecraft 原版（按键设置） |
| `.minecraft/config/tinkerssearch_favorites.json` | 收藏列表（registry ID 数组） | `FavoritesManager`（每次 `toggleFavorite` 后保存） |

> 💡 模组本身**没有** `tinkerssearch-client.toml` 之类的配置文件——所有面板布局都通过 `PanelConfig.java` 编译期常量决定。

#### 面板配置常量

修改这些值需要编辑 `src/main/java/top/leipishu/tinkerssearch/config/PanelConfig.java` 后重新构建。

##### 面板尺寸

| 常量 | 默认值 | 说明 |
|------|--------|------|
| `PANEL_WIDTH` | 220 | 面板宽度（像素） |
| `TITLE_BAR_HEIGHT` | 18 | 标题栏高度 |
| `TAB_START_X` | 4 | Tab 栏起始 X |
| `TAB_ITEM_WIDTH` | 48 | 每个 Tab 宽度 |
| `TAB_ITEM_Y` | 19 | Tab 栏 Y 坐标 |
| `TAB_ITEM_HEIGHT` | 14 | 每个 Tab 高度 |
| `TAB_COUNT` | 3 | Tab 数量 |

##### 搜索框

| 常量 | 默认值 | 说明 |
|------|--------|------|
| `SEARCH_BOX_Y` | 35 | 搜索框 Y 坐标 |
| `SEARCH_BOX_H` | 16 | 搜索框高度 |

##### 卡片布局

| 常量 | 默认值 | 说明 |
|------|--------|------|
| `CARDS_START_Y` | 55 | 卡片区起始 Y |
| `CARD_HEIGHT` | 36 | 每张卡片高度 |
| `CARD_SPACING` | 6 | 卡片间距 |
| `ITEMS_PER_ROW` | 2 | 每行卡片数 |
| `ICON_SIZE` | 18 | 流体图标尺寸 |
| `ICON_TEXT_GAP` | 6 | 图标与文字间距 |

##### 滚动条

| 常量 | 默认值 | 说明 |
|------|--------|------|
| `SCROLL_BAR_WIDTH` | 4 | 滚动条宽度 |
| `SCROLL_BAR_PADDING` | 2 | 滚动条右侧内边距 |
| `SCROLL_SPEED` | 16 | 滚轮滚动速度（像素/格） |

##### 刷新按钮

| 常量 | 默认值 | 说明 |
|------|--------|------|
| `REFRESH_BTN_X` | 160 | 刷新按钮 X |
| `REFRESH_BTN_Y` | 3 | 刷新按钮 Y |
| `REFRESH_BTN_W` | 55 | 刷新按钮宽度 |
| `REFRESH_BTN_H` | 13 | 刷新按钮高度 |

##### 区段布局

| 常量 | 默认值 | 说明 |
|------|--------|------|
| `SECTION_SPACING` | 8 | 区段间距 |
| `SECTION_LABEL_HEIGHT` | 14 | 区段标签高度 |
| `TITLE_CARD_SPACING` | 4 | 标题与卡片间距 |

##### 交互参数

| 常量 | 默认值 | 说明 |
|------|--------|------|
| `CLICK_COOLDOWN` | 500 | 卡片点击冷却（毫秒） |

##### 颜色

| 常量 | 默认值 | 说明 |
|------|--------|------|
| `COLOR_BG` | `0xD0101010` | 面板背景色（半透明深黑） |
| `COLOR_BORDER` | `0xFF666666` | 面板边框色 |
| `COLOR_TITLE_BG` | `0xFF2A2A2A` | 标题栏背景色 |
| `COLOR_CARD_BG` | `0xFF222222` | 卡片背景色 |
| `COLOR_CARD_HOVER` | `0xFF3A3A3A` | 卡片悬停色 |
| `COLOR_CARD_BORDER` | `0xFF333333` | 卡片边框色 |
| `COLOR_CARD_BORDER_HOVER` | `0xFF888888` | 卡片悬停边框色 |

#### 构建开关：`-PincludePinyin4j`

构建时可通过 Gradle 属性控制是否打包 `pinyin4j`：

| 命令 | 结果 |
|------|------|
| `./gradlew build` | 完整版（约 520 KB），含 pinyin4j |
| `./gradlew build -PincludePinyin4j=false` | 精简版（约 215 KB），不含 pinyin4j |

详见 [Development-Guide](Development-Guide#c-开发指南)。

#### 服务器端配置

**无需任何服务器端配置**。

- 模组声明 `side="CLIENT"`
- 服务端不需要安装 TinkersSearch
- 服务端无需任何插件或脚本支持
- 所有交互（包括「移至底部」）都通过匠魂原版的 `SmelteryFluidClickedPacket` 实现，服务端不感知 TinkersSearch 的存在

#### 客户端优化建议

如果您的机器性能有限，可考虑以下调整（需修改源码后重编译）：

| 调整 | 修改 | 效果 |
|------|------|------|
| 减少渲染负载 | `ITEMS_PER_ROW` 改为 1 | 每行只显示 1 张卡片，渲染压力小 |
| 提高信息密度 | `CARD_HEIGHT` 改为 28 | 卡片更小，同屏显示更多 |
| 提高滚动速度 | `SCROLL_SPEED` 改为 24 | 滚动更快，但更难精确控制 |
| 降低动画影响 | 编辑 `PanelAnimationManager.ANIMATION_DURATION` | 加快或减慢动画 |

---

#

---

## English

## e-configuration

## Configuration

TinkersSearch is a **client-side-only mod** with no dedicated config file. All tunable parameters are source-code constants and require recompilation to change.

#### Client-Side Persisted Data

| File | Content | Writer |
|------|---------|---------|
| `.minecraft/options.txt` | The `key.tinkerssearch.toggle_panel` key mapping | Vanilla Minecraft (keybind settings) |
| `.minecraft/config/tinkerssearch_favorites.json` | Favorites list (array of registry IDs) | `FavoritesManager` (saved after each `toggleFavorite`) |

> 💡 The mod itself does **NOT** have a `tinkerssearch-client.toml` config file — all panel layout is decided by compile-time constants in `PanelConfig.java`.

#### Panel Configuration Constants

Modifying these requires editing `src/main/java/top/leipishu/tinkerssearch/config/PanelConfig.java` and rebuilding.

##### Panel Dimensions

| Constant | Default | Description |
|----------|---------|-------------|
| `PANEL_WIDTH` | 220 | Panel width (pixels) |
| `TITLE_BAR_HEIGHT` | 18 | Title bar height |
| `TAB_START_X` | 4 | Tab strip start X |
| `TAB_ITEM_WIDTH` | 48 | Each tab width |
| `TAB_ITEM_Y` | 19 | Tab strip Y |
| `TAB_ITEM_HEIGHT` | 14 | Each tab height |
| `TAB_COUNT` | 3 | Number of tabs |

##### Search Box

| Constant | Default | Description |
|----------|---------|-------------|
| `SEARCH_BOX_Y` | 35 | Search box Y |
| `SEARCH_BOX_H` | 16 | Search box height |

##### Card Layout

| Constant | Default | Description |
|----------|---------|-------------|
| `CARDS_START_Y` | 55 | Cards area start Y |
| `CARD_HEIGHT` | 36 | Each card height |
| `CARD_SPACING` | 6 | Card spacing |
| `ITEMS_PER_ROW` | 2 | Cards per row |
| `ICON_SIZE` | 18 | Fluid icon size |
| `ICON_TEXT_GAP` | 6 | Icon-to-text gap |

##### Scrollbar

| Constant | Default | Description |
|----------|---------|-------------|
| `SCROLL_BAR_WIDTH` | 4 | Scrollbar width |
| `SCROLL_BAR_PADDING` | 2 | Right padding of scrollbar |
| `SCROLL_SPEED` | 16 | Wheel scroll speed (pixels/notch) |

##### Refresh Button

| Constant | Default | Description |
|----------|---------|-------------|
| `REFRESH_BTN_X` | 160 | Refresh button X |
| `REFRESH_BTN_Y` | 3 | Refresh button Y |
| `REFRESH_BTN_W` | 55 | Refresh button width |
| `REFRESH_BTN_H` | 13 | Refresh button height |

##### Section Layout

| Constant | Default | Description |
|----------|---------|-------------|
| `SECTION_SPACING` | 8 | Section gap |
| `SECTION_LABEL_HEIGHT` | 14 | Section label height |
| `TITLE_CARD_SPACING` | 4 | Title-to-card gap |

##### Interaction

| Constant | Default | Description |
|----------|---------|-------------|
| `CLICK_COOLDOWN` | 500 | Card-click cooldown (ms) |

##### Colors

| Constant | Default | Description |
|----------|---------|-------------|
| `COLOR_BG` | `0xD0101010` | Panel background (semi-transparent dark) |
| `COLOR_BORDER` | `0xFF666666` | Panel border |
| `COLOR_TITLE_BG` | `0xFF2A2A2A` | Title bar background |
| `COLOR_CARD_BG` | `0xFF222222` | Card background |
| `COLOR_CARD_HOVER` | `0xFF3A3A3A` | Card hovered |
| `COLOR_CARD_BORDER` | `0xFF333333` | Card border |
| `COLOR_CARD_BORDER_HOVER` | `0xFF888888` | Card hovered border |

#### Build Flag: `-PincludePinyin4j`

At build time, you can control whether `pinyin4j` is bundled via a Gradle property:

| Command | Result |
|---------|--------|
| `./gradlew build` | Full build (~520 KB), with pinyin4j |
| `./gradlew build -PincludePinyin4j=false` | Lite build (~215 KB), without pinyin4j |

See [Development-Guide](Development-Guide#e-development-guide).

#### Server-Side Configuration

**No server-side configuration required at all**.

- The mod declares `side="CLIENT"`
- The server does not need TinkersSearch installed
- The server needs no plugins or scripts
- All interactions (including "move to bottom") go through Tinkers' Construct's own `SmelteryFluidClickedPacket` — the server is unaware of TinkersSearch

#### Client Performance Tuning

If your machine is performance-constrained, consider these adjustments (requires source modification and rebuild):

| Adjustment | Modification | Effect |
|-----------|--------------|--------|
| Reduce render load | Set `ITEMS_PER_ROW` to 1 | Only one card per row, less render pressure |
| Higher info density | Set `CARD_HEIGHT` to 28 | Smaller cards, more visible per screen |
| Faster scroll | Set `SCROLL_SPEED` to 24 | Faster scroll, but harder to control precisely |
| Reduce animation impact | Edit `PanelAnimationManager.ANIMATION_DURATION` | Speed up or slow down animation |

---
