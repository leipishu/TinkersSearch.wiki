[中文](#中文) | [English](#english)

---

## 中文

## c-常见问题

## 常见问题

#### 一般问题

**问：为什么面板不显示？**

答：请确保您在冶炼炉 GUI 中。面板仅在 `SmelteryScreen` 类的界面打开时显示。如果按 `F` 键无效，请检查 `选项 → 控制 → 按键绑定 → Tinker's Search` 中的按键绑定是否被修改。

**问：搜索不到流体？**

答：检查以下几点：
1. 拼写是否正确
2. 搜索支持显示名（如「铜」）、注册名（如 `copper`）、拼音（如 `tong`、`t`）——但拼音仅完整版可用
3. 若使用精简版，请改用显示名或注册名搜索
4. 在「合金 Tab」时，结果列表不响应文本搜索过滤

**问：可以在服务器上使用吗？**

答：可以。TinkersSearch 是纯客户端模组，服务端无需安装。所有交互（包括「移至底部」）都通过匠魂原版的网络包实现。

**问：支持其他语言吗？**

答：模组内置中文与英文本地化（`zh_cn.json` 和 `en_us.json`），随游戏语言自动切换。搜索始终支持中英文匹配。

**问：为什么 Tab 按钮的位置会变？**

答：这是设计行为——面板展开时 Tab 按钮在面板右边缘（`◀`），面板收起时在屏幕左侧 x=0（`▶`）。这种切换让按钮始终可见且易于点击。

#### Tab 与材料

**问：三个 Tab 有什么区别？**

答：
- **冶炼炉 Tab**：显示当前冶炼炉中的流体 + 已收藏流体
- **材料 Tab**：列出所有合金相关流体（不在冶炼炉的显示 `N/A`）
- **合金 Tab**：输入材料名查询合金配方链与可执行次数

**问：为什么材料 Tab 中有些卡片显示 `N/A`？**

答：该流体在合金配方中存在，但当前不在您的冶炼炉中。您仍可右键打开详情页、点击星标收藏，但无法左键移至底部（防止发送无效包）。

**问：搜索关键词在切换 Tab 后会保留吗？**

答：会保留——除非您切换出「合金 Tab」（此时会自动清空，因为合金查询有独立的搜索逻辑）。

**问：为什么输入 `tong` 找不到「铜」？**

答：您可能在使用精简版（`-lite`）。精简版不含 `pinyin4j`，拼音搜索不可用。请使用完整版 JAR 文件，或改用显示名「铜」/ 注册名 `copper` 搜索。

#### 合金模式

**问：为什么配方显示为不可行？**

答：可能原因：
1. **温度过低** — 配方卡片会显示当前温度与所需温度
2. **流体不足** — 卡片会列出缺失的流体及所需量
3. **不可执行** — 选中材料的量与其他原料的比例不匹配

**问：为什么显示「可执行 0 次」？**

答：某个非选中材料的现有量不足以完成一次配方。例如配方需要锡 144 mB，但冶炼炉只有 100 mB 锡，则可执行 0 次。

**问：可以链式合成多个合金吗？**

答：可以。TinkersSearch 显示最多 3 层合金链。例如：`铁 + 铜 = 生铁 → 生铁 + 钴 = 许多dalyn → 许多dalyn + ... = ?`。每个链节点的可行性是递归判定的。

**问：选中材料真的会被消耗吗？**

答：不会——合金查询是**模拟**。选中的材料被假定为 10000 mB（足够多），不参与实际消耗计算。这只是为了查询「如果我有了 X，能做什么合金」。

**问：温度显示 0°C？**

答：冶炼炉可能未加热，或燃料罐为空。也可能是温度读取失败（兼容性问题），请尝试点击面板上的 `↻刷新` 按钮。

**问：在合金 Tab 中如何返回材料列表？**

答：点击结果顶部的 `← 返回材料列表` 链接即可。或者直接切换到其他 Tab。

#### 流体详情页

**问：右键卡片没反应？**

答：请右键点击**卡片主体**（不是图标）。如果右键图标，会触发 JEI 用途查询（需安装 JEI）。

**问：详情页打开后冶炼炉 GUI 怎么还在？**

答：这是设计行为——详情页是悬浮窗口，底层渲染了原冶炼炉 GUI。关闭详情页（ESC 或点击 ✕）后会精确回到打开前的状态（Tab、滚动位置、搜索词都保留）。

**问：详情页中的部件卡片为什么有些是灰的？**

答：可能该部件需要铸模（卡片会标注「需要铸模」），或该流体不能制作工具部件（卡片显示「此流体不能制作工具部件」）。

**问：详情页加载很慢？**

答：第一次打开某种流体的详情页需要扫描所有相关配方与材料数据，可能需要 1-2 秒。后续打开会用缓存，速度很快。

#### JEI 问题

**问：点击图标 JEI 不显示配方？**

答：检查以下：
1. JEI 是否已安装且为最新版本（≥9）
2. 是否点击的是**流体图标**（不是卡片主体）
3. 检查日志 `Tinker's Search: JEI available:` 是否为 `true`

**问：按 A 键无效？**

答：A 键书签功能**仅 1.18.2 支持**。1.19.2 和 1.20.1 由于 JEI API 变更暂未支持。此外，鼠标必须悬停在流体图标上时按 A 才有效。

**问：不用 JEI 会怎样？**

答：图标点击区域变为不可用。所有其他功能（搜索、拼音、详情页、收藏、合金、移至底部）正常工作。

#### 收藏问题

**问：收藏保存在哪里？**

答：`config/tinkerssearch_favorites.json`。

**问：可以客户端之间共享收藏吗？**

答：可以，复制 `tinkerssearch_favorites.json` 文件到其他客户端即可。收藏按流体的 registry ID 持久化，只要目标客户端能解析同一 ID 就能显示。

**问：为什么收藏显示「N/A」/`Locked`？**

答：该流体在收藏列表中，但当前不在冶炼炉中。卡片仍可右键打开详情页、点击星标取消收藏，但左键移至底部会被拦截。

**问：跨 Tab 收藏会消失吗？**

答：不会。收藏是全局的，切换 Tab 不影响收藏列表。但收藏区仅显示在「冶炼炉 Tab」。

---

#

---

## English

## e-faq

## FAQ

#### General

**Q: Why is the panel not showing?**

A: Make sure you're in the Smeltery GUI. The panel only appears when a `SmelteryScreen` class is open. If `F` doesn't work, check `Options → Controls → Keybindings → Tinker's Search` to ensure the binding wasn't changed.

**Q: My search returns no results?**

A: Check these:
1. Spelling
2. The search supports display name (e.g. "Copper"), registry name (e.g. `copper`), and pinyin (e.g. `tong`, `t`) — but pinyin requires the Full build
3. If using the Lite build, search by display name or registry name instead
4. On the Alloy tab, the results list does not respond to text-search filtering

**Q: Can I use this mod on a server?**

A: Yes. TinkersSearch is client-side only; the server doesn't need it. All interactions (including "move to bottom") go through Tinkers' Construct's own network packets.

**Q: Does it support other languages?**

A: The mod ships with Chinese and English localization (`zh_cn.json` and `en_us.json`) and auto-switches with the game language. Search always supports both Chinese and English matching.

**Q: Why does the Tab button's position change?**

A: This is by design — when the panel is expanded, the Tab button is at the panel's right edge (`◀`); when collapsed, it's at screen x=0 (`▶`). This keeps the button always visible and clickable.

#### Tabs & Materials

**Q: What's the difference between the three tabs?**

A:
- **Smeltery**: shows fluids in the current smeltery + favorited fluids
- **Materials**: lists all alloy-relevant fluids (those not in the smeltery show `N/A`)
- **Alloy**: type a material name to query alloy recipe chains and execution counts

**Q: Why do some cards show `N/A` on the Materials tab?**

A: That fluid exists in alloy recipes but is not currently in your smeltery. You can still right-click to open the detail screen, click the star to favorite it, but left-click "move to bottom" is blocked (prevents sending invalid packets).

**Q: Does the search keyword persist when switching tabs?**

A: Yes — unless you switch OUT of the Alloy tab (which clears automatically because alloy query has its own search logic).

**Q: Why doesn't `tong` find "Copper"?**

A: You may be using the Lite build (`-lite`). The Lite build doesn't include `pinyin4j`, so pinyin search is unavailable. Use the Full JAR file, or search by display name "Copper / 铜" or registry name `copper` instead.

#### Alloy Mode

**Q: Why is a recipe shown as infeasible?**

A: Possible reasons:
1. **Temperature too low** — the recipe card shows current vs required temperature
2. **Insufficient fluids** — the card lists missing fluids and required amounts
3. **Not executable** — the ratio of the selected material to other inputs doesn't match

**Q: Why does it show "Can perform 0 times"?**

A: Some non-selected material is below the per-recipe requirement. For example, the recipe needs Tin 144 mB but the smeltery only has 100 mB → can perform 0 times.

**Q: Can I chain multiple alloys?**

A: Yes. TinkersSearch shows up to 3 levels of alloy chains. E.g. `Iron + Copper = Pigiron → Pigiron + Cobalt = Manyullyn → Manyullyn + ... = ?`. Each chain node's feasibility is recursive.

**Q: Is the selected material actually consumed?**

A: No — the alloy query is a **simulation**. The selected material is assumed to be 10000 mB (effectively infinite) and does not count toward consumption. This is to query "if I had X, what alloys could I make".

**Q: Temperature shows 0°C?**

A: The smeltery may not be heated, or the fuel tank is empty. It could also be a temperature-read failure (compatibility issue) — try the `↻Refresh` button on the panel.

**Q: How do I return to the materials list from alloy results?**

A: Click the `← Back to materials` link at the top of the results. Or switch to another tab.

#### Fluid Detail Screen

**Q: Right-click on a card does nothing?**

A: Right-click the **card body** (not the icon). Right-clicking the icon triggers JEI usages (requires JEI).

**Q: The Smeltery GUI is still visible after opening the detail screen?**

A: This is by design — the detail screen is a floating window with the Smeltery GUI rendered underneath. Closing the detail screen (ESC or ✕) precisely restores the prior state (tab, scroll, keyword all preserved).

**Q: Why are some part cards dim in the detail screen?**

A: The part may require a cast (the card shows "Requires cast"), or the fluid cannot craft tool parts (the card shows "This fluid cannot craft tool parts").

**Q: The detail screen loads slowly?**

A: The first time you open a fluid's detail screen, it scans all relevant recipes and material data, which may take 1-2 seconds. Subsequent opens use caches and are fast.

#### JEI

**Q: Clicking the icon doesn't open JEI recipes?**

A: Check:
1. Is JEI installed and up to date (≥9)?
2. Did you click the **fluid icon** (not the card body)?
3. Does the log show `Tinker's Search: JEI available: true`?

**Q: The A key doesn't work?**

A: The A-key bookmark feature is **only supported on 1.18.2**. 1.19.2 and 1.20.1 are not yet supported due to JEI API changes. Additionally, A only works while the cursor is over a fluid icon.

**Q: What happens without JEI?**

A: The icon-click area becomes inactive. All other features (search, pinyin, detail screen, favorites, alloy, move-to-bottom) work normally.

#### Favorites

**Q: Where are favorites saved?**

A: `config/tinkerssearch_favorites.json`.

**Q: Can I share favorites between clients?**

A: Yes, copy `tinkerssearch_favorites.json` to another client. Favorites are persisted by registry ID; as long as the target client can resolve the same ID, they'll show.

**Q: Why does a favorite show `N/A` / `Locked`?**

A: That fluid is in your favorites but not currently in the smeltery. The card can still be right-clicked for the detail screen, or the star clicked to unfavorite, but left-click "move to bottom" is blocked.

**Q: Do favorites disappear when switching tabs?**

A: No. Favorites are global and persist across tab switches. But the Favorites section is only shown on the Smeltery tab.

---
