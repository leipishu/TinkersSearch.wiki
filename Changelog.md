[中文](#中文) | [English](#english)

---

## 中文

## c-版本历史

## 版本历史

#### 1.6.0-beta - 2026-09

> 当前最新版本，对应 master 分支。

**新增**
- 三 Tab 布局（冶炼炉 / 材料 / 合金），替代旧版 `/a/` 前缀
- 「全部材料」Tab：列出所有合金相关流体，不在冶炼炉中的显示 `locked` 状态
- 拼音搜索（全拼 + 首字母），通过 `pinyin4j 2.5.1` Jar-in-Jar 内置
- 完整版 / 精简版分离：`-PincludePinyin4j=false` 构建无拼音版本
- 流体详情页：右键卡片主体打开悬浮窗口，展示浇筑配方、可制作部件、属性与词条
- 详情页不关闭冶炼炉 GUI（通过 savedScreen 渲染机制实现）
- 详情页内分页：按材料 ID 分组，复合材料页独立显示
- 详情页内展开式部件卡片：250ms 立方缓出 + 150ms 内容淡入
- 详情页内搜索过滤（按物品/部件名匹配）
- 滚动条拖拽支持：4 像素宽滑块，按内容比例映射
- 滚动位置快照：详情页打开/关闭不丢失滚动状态
- 卡片右上角星标：所有 Tab 都可点击收藏
- 反射式 JEI 兼容：三级回退（recipesGui.show → recipeManager.showFocus → 模拟按键）
- 多策略合金配方加载：Forge API → RecipeType → 反射 → KubeJS → CraftTweaker
- 冶炼炉温度多源回退：MeltingFuelLookup → FluidAttributes → 内置兜底表
- 模组加载时检测 JEI 可用性，输出 `Tinker's Search: JEI available:` 日志

**修复**
- 合金模式深拷贝问题（流体数据污染）
- 退出合金模式后列表为空
- 合金模式显示名称不一致
- 搜索框聚焦时快捷键冲突
- 面板收起时 Tab 按钮被隐藏
- 详情页关闭后滚动位置丢失
- JEI 排除区域在面板动画期间未刷新
- 卡片点击冷却（500ms）防止误触
- 面板切换冷却（200ms）防止按键抖动

**优化**
- 面板内部架构重构：FloatingSearchPanel 拆分为 5 个协作类
- 添加 `PanelDataManager`、`PanelAnimationManager`、`PanelLayoutCalculator`、`PanelRenderer`、`PanelInteractionHandler`
- 流体详情页拆分为独立的 `FluidDetailScreen` 类
- 通用组件抽取：`SearchBox`、`ScrollBar`、`CardBackground`、`SearchBoxStyle`
- `ScissorHelper` 工具类：安全的 GL scissor 包装
- 反射工具集中到 `RecipeReflection`，统一容错
- 5 秒 / 1 秒 / 200ms 多层缓存策略
- 异步加载详情页数据（后台线程 + 主线程收尾）
- 部件布局算法重构：网格碰撞检测，支持展开/折叠动画
- 文本截断改用二分查找，效率更高
- 长文本自动换行（含单词内硬断 + 省略号）

**变更**
- 许可证从 MIT 变更为 LGPL-3.0
- 不再支持 Minecraft 1.16.5
- `A` 键书签功能仅 1.18.2 可用（1.19.2 / 1.20.1 因 JEI API 变更暂未支持）

---

#### 1.5.1 - 2026-08-24

**新增**
- 合金查询模式（`/a/` 前缀，**1.6.0 起废弃**）
- 合金配方可行性判断
- 合金链式合成显示（最多 3 层）
- 合金配方可执行次数计算
- 冶炼炉温度实时检测
- 合金模式注册名搜索支持
- 搜索框快捷键拦截
- 退格键一键退出合金模式（**1.6.0 起移除**）

**修复**
- 合金模式深拷贝问题（流体数据污染）
- 退出合金模式后列表为空
- 合金模式显示名称不一致
- 搜索框聚焦时快捷键冲突

**优化**
- 合金查询性能优化（配方缓存）
- 流体数据深拷贝
- 搜索框交互优化

---

#### 1.4.2 - 2026-08-15

**新增**
- 收藏系统，持久化存储
- 面板收藏区域
- 收藏与冶炼炉区域独立滚动
- 收藏流体同步高亮
- 冶炼炉关闭自动收折面板
- JEI 降级支持

**修复**
- 面板关闭后 JEI 排除区域未刷新
- 冶炼炉关闭后面板渲染残留
- 收藏流体不在冶炼炉时显示异常
- 无收藏时冶炼炉标签不显示
- 面板收起时 Tab 按钮被隐藏

**优化**
- OpenGL 渲染层逻辑重构
- JEI 排除区域计算优化
- 收藏存储升级
- 面板状态管理优化
- 代码结构优化

---

#

---

## English

## e-version-history

## Version History

#### 1.6.0-beta - 2026-09

> Current latest version, corresponds to the master branch.

**Added**
- Three-tab layout (Smeltery / Materials / Alloy), replacing the old `/a/` prefix
- "All Materials" tab: lists all alloy-relevant fluids; absent ones show `locked` state
- Pinyin search (full + initials), via `pinyin4j 2.5.1` bundled as Jar-in-Jar
- Full / Lite build split: `-PincludePinyin4j=false` produces a no-pinyin build
- Fluid Detail Screen: right-click a card body to open a floating window showing casting recipes, craftable parts, stats, and traits
- Detail screen does not close the Smeltery GUI (via savedScreen render mechanism)
- Pagination inside the detail screen: grouped by material ID; composite-material pages shown independently
- Expandable part cards in the detail screen: 250ms cubic ease-out + 150ms content fade-in
- In-detail-screen search filter (by item/part name)
- Scrollbar drag support: 4-pixel-wide thumb, content-ratio mapping
- Scroll-position snapshot: opening/closing the detail screen preserves scroll state
- Star icon at top-right of every card: favorites work on all tabs
- Reflection-based JEI compatibility: three-tier fallback (recipesGui.show → recipeManager.showFocus → synthetic keypress)
- Multi-strategy alloy-recipe loader: Forge API → RecipeType → reflection → KubeJS → CraftTweaker
- Smeltery temperature multi-source fallback: MeltingFuelLookup → FluidAttributes → hardcoded table
- JEI availability detected on mod load; `Tinker's Search: JEI available:` logged

**Fixed**
- Deep-copy issue in alloy mode (fluid data pollution)
- Empty list after exiting alloy mode
- Display name inconsistency in alloy mode
- Shortcut conflict when search box is focused
- Tab button being hidden when panel is collapsed
- Scroll position lost after closing the detail screen
- JEI exclusion areas not refreshed during panel animation
- Card-click cooldown (500ms) prevents accidental double-clicks
- Panel-toggle cooldown (200ms) prevents key bounce

**Improved**
- Panel internal architecture refactor: FloatingSearchPanel split into 5 collaborators
- Added `PanelDataManager`, `PanelAnimationManager`, `PanelLayoutCalculator`, `PanelRenderer`, `PanelInteractionHandler`
- Fluid detail screen extracted to its own `FluidDetailScreen` class
- Extracted reusable components: `SearchBox`, `ScrollBar`, `CardBackground`, `SearchBoxStyle`
- `ScissorHelper` utility: safe GL scissor wrapper
- Reflection toolkit centralized in `RecipeReflection` with consistent error tolerance
- Multi-tier caching strategy: 5s / 1s / 200ms
- Async loading of detail-screen data (background thread + main-thread finish)
- Part layout algorithm rewritten: grid collision detection, supports expand/collapse animation
- Text truncation uses binary search for efficiency
- Long text auto-wraps (with hard break inside words + ellipsis)

**Changed**
- License changed from MIT to LGPL-3.0
- Minecraft 1.16.5 no longer supported
- `A`-key bookmark feature restricted to 1.18.2 (1.19.2 / 1.20.1 unsupported due to JEI API changes)

---

#### 1.5.1 - 2026-08-24

**Added**
- Alloy query mode (`/a/` prefix, **deprecated in 1.6.0**)
- Alloy recipe feasibility checking
- Alloy chain synthesis display (up to 3 levels)
- Alloy recipe execution count calculation
- Real-time temperature detection
- Registry name search support in alloy mode
- Search box shortcut interception
- Backspace to exit alloy mode (**removed in 1.6.0**)

**Fixed**
- Deep Copy issue in alloy mode (fluid data pollution)
- Empty list after exiting alloy mode
- Display name inconsistency in alloy mode
- Shortcut conflict when search box is focused

**Improved**
- Alloy query performance with recipe caching
- Fluid data deep copy for alloy simulation
- Search box interaction in alloy mode

---

#### 1.4.2 - 2026-08-15

**Added**
- Favorites system with persistent storage
- Favorites section in the panel
- Independent scrolling for favorites and smeltery sections
- Favorite fluid sync highlighting
- Auto-close panel when smeltery closes
- JEI fallback support

**Fixed**
- JEI exclusion areas not refreshing after panel close
- Panel render layer residue after smeltery close
- Favorited fluids not in smeltery displaying as Air/Empty
- Smeltery label not showing when no favorites exist
- Tab button being incorrectly hidden when panel is collapsed

**Improved**
- Refactored OpenGL render layer logic
- Optimized JEI exclusion area calculation
- Upgraded favorites storage from registry names to complete fluid data
- Panel state management optimization
- Code structure improvements

---
