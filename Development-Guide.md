[中文](#中文) | [English](#english)

---

## 中文

## c-开发指南

## 开发指南

本指南面向希望参与 TinkersSearch 开发、构建自定义版本或理解内部架构的开发者。涵盖项目结构、构建流程、核心架构、扩展点与开发工作流。

#### 目录

1. [环境准备](#环境准备)
2. [项目结构](#项目结构)
3. [构建与运行](#构建与运行)
4. [核心架构](#核心架构)
5. [关键子系统](#关键子系统)
6. [扩展点](#扩展点)
7. [调试技巧](#调试技巧)
8. [开发工作流](#开发工作流)

---

### 环境准备

#### 必需工具

| 工具 | 版本 | 说明 |
|------|------|------|
| **JDK** | 17 | 必需；推荐 Eclipse Temurin 或 OpenJDK 17 |
| **Git** | 任意近期版本 | 用于克隆与提交 |
| **Gradle** | 7.x（可选） | 项目内置 `gradlew` 包装器，无需单独安装 |

#### 系统要求

- **内存**：≥ 8 GB（Gradle 需要 `-Xmx3G` 用于反编译）
- **磁盘**：≥ 5 GB 空闲（含 Minecraft 反编译源码）
- **OS**：Windows / macOS / Linux 均可

#### 拉取代码

```bash
git clone https://github.com/leipishu/TinkersSearch.git
cd TinkersSearch
```

首次构建会下载 Forge MDK 与依赖（约 1-2 GB），请耐心等待。

---

### 项目结构

```
TinkersSearch/
├── build.gradle                      # 构建脚本
├── gradle.properties                 # Gradle 配置（内存、daemon）
├── gradlew / gradlew.bat             # Gradle 包装器
├── settings.gradle
├── LICENSE.txt                       # LGPL-3.0 协议
├── CREDITS.txt                       # 致谢
├── README.md
└── src/
    └── main/
        ├── java/top/leipishu/tinkerssearch/
        │   ├── TinkersSearch.java              # 主入口（@Mod 类）
        │   ├── KeyBindings.java                # 按键注册
        │   ├── package-info.java
        │   │
        │   ├── client/
        │   │   ├── gui/
        │   │   │   ├── FloatingSearchPanel.java       # 面板门面（façade）
        │   │   │   ├── FluidDetailScreen.java          # 流体详情页
        │   │   │   ├── PanelInteractionHandler.java    # 鼠标/键盘/JEI 交互
        │   │   │   ├── panel/
        │   │   │   │   ├── PanelAnimationManager.java  # 滑入/滑出动画
        │   │   │   │   ├── PanelDataManager.java        # 状态与数据
        │   │   │   │   ├── PanelLayoutCalculator.java   # 几何计算
        │   │   │   │   ├── PanelRenderer.java           # 主渲染器
        │   │   │   │   └── package-info.java
        │   │   │   └── components/
        │   │   │       ├── SearchBox.java             # 通用搜索框
        │   │   │       ├── SearchBoxStyle.java        # 搜索框样式
        │   │   │       ├── ScrollBar.java             # 通用滚动条
        │   │   │       ├── CardBackground.java       # 卡片背景
        │   │   │       └── package-info.java
        │   │   └── render/
        │   │       ├── ScissorHelper.java            # GL scissor 包装
        │   │       └── package-info.java
        │   │
        │   ├── alloy/                                 # 合金查询子系统
        │   │   ├── AlloyQueryHandler.java            # 状态机
        │   │   ├── AlloyResultCalculator.java        # 链式计算
        │   │   ├── AlloyRecipeData.java              # 配方数据 + 可行性算法
        │   │   ├── TinkersAlloyReader.java           # 多策略加载器
        │   │   └── package-info.java
        │   │
        │   ├── recipe/                                # 配方与材料解析
        │   │   ├── CastingRecipeHelper.java          # 浇铸配方扫描
        │   │   ├── MaterialResolver.java             # 流体 → MaterialId
        │   │   ├── MaterialCompatibility.java        # 部件↔材料兼容性
        │   │   ├── MaterialCastingCost.java          # 反射读取 itemCost
        │   │   ├── PartRequirementsCache.java        # 部件 mB 需求缓存
        │   │   ├── RecipeReflection.java             # 反射工具集中地
        │   │   └── package-info.java
        │   │
        │   ├── smeltery/                             # 冶炼炉交互
        │   │   ├── SmelteryClickHandler.java         # 移至底部
        │   │   ├── SmelteryTemperatureReader.java    # 温度读取
        │   │   ├── SmelteryDataHelper.java           # 罐数据读取与图标渲染
        │   │   └── package-info.java
        │   │
        │   ├── data/                                  # 数据层
        │   │   ├── FavoritesManager.java             # 收藏持久化
        │   │   ├── FluidPartData.java                # 详情页数据树
        │   │   ├── FluidPartDataCache.java           # 数据树构建器
        │   │   └── package-info.java
        │   │
        │   ├── utils/                                 # 工具
        │   │   ├── SearchHelper.java                 # 多策略过滤
        │   │   ├── PartPropertyHelper.java            # 兼容 shim
        │   │   ├── pinyin/
        │   │   │   ├── PinyinSearch.java              # pinyin4j 包装
        │   │   │   └── ...
        │   │   └── package-info.java
        │   │
        │   ├── jei/                                   # JEI 集成
        │   │   ├── Jei.java                           # @JeiPlugin
        │   │   └── package-info.java
        │   │
        │   └── config/
        │       ├── PanelConfig.java                  # 所有 UI 常量
        │       └── package-info.java
        │
        └── resources/
            ├── assets/tinkerssearch/
            │   ├── lang/en_us.json                    # 英文本地化
            │   ├── lang/zh_cn.json                    # 中文本地化
            │   └── logo.png                           # 模组图标
            └── META-INF/mods.toml                     # 模组元数据
```

#### 包职责概览

| 包 | 职责 |
|----|------|
| `tinkerssearch` (根) | 主模组类、按键绑定 |
| `client.gui` | 面板与详情页的 UI |
| `client.gui.panel` | 面板的协作类（数据/动画/布局/渲染） |
| `client.gui.components` | 通用可复用 UI 组件 |
| `client.render` | GL 工具类 |
| `alloy` | 合金查询子系统 |
| `recipe` | 配方与材料解析（含反射工具） |
| `smeltery` | 冶炼炉读取与交互 |
| `data` | 数据持久化与详情页数据树 |
| `utils` | 通用工具（搜索、拼音） |
| `jei` | JEI 集成 |
| `config` | UI 常量集中地 |

---

### 构建与运行

#### 完整版构建（默认）

```bash
./gradlew build
```

构建产物：
- `build/libs/tinkerssearch-1.6.0-beta.jar` — 完整版（含 pinyin4j）
- 文件大小约 520 KB

#### 精简版构建

```bash
./gradlew build -PincludePinyin4j=false
```

构建产物：
- `build/libs/tinkerssearch-1.6.0-beta-lite.jar` — 精简版（不含 pinyin4j）
- 文件大小约 215 KB

#### 在 IDE 中导入

##### IntelliJ IDEA

1. `File → Open` 选择项目根目录
2. 等待 Gradle 同步（首次约 5-10 分钟）
3. 等待 ForgeGradle 反编译 Minecraft（首次约 10 分钟）
4. 运行配置 `Minecraft Client` 自动生成

##### Eclipse

1. `File → Import → Existing Gradle Project`
2. 选择项目根目录
3. 等待同步完成
4. 运行配置 `runClient` 自动生成

##### VS Code

推荐安装 `Extension Pack for Java`，然后 `File → Open Folder`。

#### 启动开发环境

```bash
# 完整版
./gradlew runClient

# 精简版
./gradlew runClient -PincludePinyin4j=false
```

会启动一个带有 TinkersSearch、Tinkers' Construct、Mantle、JEI 的开发用 Minecraft 客户端。需要一个新的测试世界，并放置一个冶炼炉进行测试。

#### 构建产物位置

```
build/libs/
├── tinkerssearch-1.6.0-beta.jar             # 完整版（reobfJar 输出）
├── tinkerssearch-1.6.0-beta-lite.jar        # 精简版（含 -PincludePinyin4j=false 时）
├── tinkerssearch-1.6.0-beta-sources.jar     # 源码 JAR（可选）
└── tinkerssearch-1.6.0-beta-dev.jar        # 开发版（含未 reobf 类）
```

**最终用户使用的文件**：`tinkerssearch-1.6.0-beta.jar` 或 `tinkerssearch-1.6.0-beta-lite.jar`。

#### 清理构建

```bash
./gradlew clean
```

会删除整个 `build/` 目录。如遇构建异常，先尝试 `clean` 再重新构建。

#### `includePinyin4j` 的实现

`build.gradle` 中通过条件判断是否打包 pinyin4j：

```gradle
if (project.hasProperty('includePinyin4j') && project.property('includePinyin4j') == 'false') {
    // 不打包 pinyin4j
} else {
    minecraftLibrary 'com.belerweb:pinyin4j:2.5.1'
    jarJar(group: 'com.belerweb', name: 'pinyin4j', version: '[2.5,3.0)') {
        jarJar.pin(it, '2.5.1')
    }
}
```

`PinyinSearch` 类在精简版中仍存在，但运行时找不到 pinyin4j 类，会捕获 `NoClassDefFoundError` 并返回空字符串，从而优雅降级。

---

### 核心架构

#### 1. 模组入口与事件路由

`TinkersSearch.java` 是 `@Mod("tinkerssearch")` 主类，负责：

1. **检测冶炼炉界面**：通过 `screen.getClass().getName().contains("SmelteryScreen")` 类名匹配（**避免硬依赖** Tinkers' Construct GUI 类）
2. **反射获取 BlockEntity**：依次尝试字段名 `te`、`tileEntity`、`blockEntity`、`smeltery`、`tile`
3. **注入面板**：将 `FloatingSearchPanel` 添加到 `screen.renderables` 列表，让 Minecraft 原版渲染循环调用它
4. **路由事件**：所有 Forge 屏幕事件（鼠标、键盘、滚轮、渲染）都被 `@SubscribeEvent` 拦截，转发给面板或详情页

**关键设计**：通过类名字符串匹配而非 `instanceof`，避免对 Tinkers' Construct GUI 类的硬依赖，让模组能跨多个匠魂版本工作。

#### 2. 面板门面（Façade）模式

`FloatingSearchPanel` 继承自 `AbstractWidget`（所以能加入 `screen.renderables`），但实际上是一个**门面**，将所有逻辑委托给 5 个协作类：

```
FloatingSearchPanel (façade)
    ├── PanelDataManager        (状态与数据)
    ├── PanelAnimationManager   (滑入/滑出动画)
    ├── PanelLayoutCalculator   (几何计算)
    ├── PanelRenderer           (渲染)
    └── PanelInteractionHandler (鼠标/键盘/JEI 交互)
```

这种拆分让每个类的职责单一：
- `PanelDataManager` 持有 5 个滚动偏移、3 个 Tab 状态、3 套流体列表
- `PanelAnimationManager` 仅管理动画时间与偏移
- `PanelLayoutCalculator` 是纯几何计算，无副作用
- `PanelRenderer` 渲染时构建 `clickableAreas` 列表（点击命中检测用）
- `PanelInteractionHandler` 持有 `SearchBox` 实例与 JEI 反射缓存

#### 3. 双层渲染机制

面板每帧渲染**两次**：

1. **第一遍**（vanilla 渲染循环）：`screen.renderables` 调用 `panel.renderButton()` —— 用于状态更新与 JEI 排除区域计算
2. **第二遍**（`ScreenEvent.DrawScreenEvent.Post`）：在 z=500 层重新渲染，确保面板显示在 JEI 之上

这种双层渲染确保：
- 第一遍让 JEI 能正确感知面板位置（避免重叠）
- 第二遍让面板视觉上始终在最上层

#### 4. 详情页的「不关闭冶炼炉」机制

`FluidDetailScreen` 通过以下技巧让用户感知详情页是「悬浮窗口」：

1. 打开前捕获当前 Screen 作为 `savedScreen`
2. `FluidDetailScreen.render` 第一步调用 `savedScreen.render(...)` 渲染底层
3. 然后绘制半透明黑色覆盖层
4. 在 z=500 层绘制详情窗口
5. 关闭时 `mc.setScreen(savedScreen)` 恢复
6. 主模组 `onScreenInit` 检测到 `FluidDetailScreen` 时早返回，**不**移除 `searchPanel`
7. 滚动位置快照通过 `saveScrollSnapshot()` / `restoreScrollSnapshotIfPresent()` 实现

#### 5. 反射容错

TinkersSearch 大量使用反射以兼容：
- 不同的 Tinkers' Construct 版本（字段名变更）
- KubeJS / CraftTweaker 等动态配方模组
- 不同的 Forge 映射（official / MCP）

所有反射调用通过 `RecipeReflection` 集中管理，统一返回 `null` 或空集合作为失败默认值。

---

### 关键子系统

#### 合金查询子系统

**状态机**：`AlloyQueryHandler` 是单例，维护以下状态：
- `isQueryMode` — 是否处于合金查询模式
- `selectedMaterial` — 当前选中的材料
- `currentResults` — 当前结果列表
- `currentSearchTerm` — 当前搜索词
- `lastKnownTemperature` / `lastTemperatureUpdate` — 200ms 温度缓存

**数据流**：

```
用户输入 → performQuery()
    ↓
TinkersAlloyReader.getAllSmelteryFluids()    (5秒缓存)
    ↓
SearchHelper.filterFluids()
    ↓
filteredMaterials (显示)
    ↓
用户点击材料卡片 → selectMaterial()
    ↓
selectedMaterial.amount = 10000  (假设足量)
    ↓
AlloyResultCalculator.calculateAlloyChain()
    ↓
递归构建链 (MAX_CHAIN_DEPTH = 3)
    ↓
按 isFullyFeasible() 排序
    ↓
currentResults (显示)
```

#### 配方与材料解析子系统

**核心难题**：Tinkers 3 的 `MaterialCastingRecipe` 是**单条通用配方**，其输出由 `IMaterialItem.withMaterial(mat)` 动态生成。无法通过简单的「配方流体列表匹配」判断「材料 X 能否制作部件 Y」。

**解决方案**：材料中心化设计

- `CastingRecipeHelper.getAllCastablePartTypes()` 扫描所有铸件配方的输出，过滤出 `IMaterialItem`，跳过铸模物品
- `CastingRecipeHelper.getPartTypesForMaterial(mat)` 对每个部件类型调用 `materialCanProduce(item, mat)`：
  1. `MaterialRegistry.getMaterialStats(mat, statType).isPresent()` — 是否有该 statType 的属性
  2. `item.canUseMaterial(mat)` — 部件是否接受该材料
  3. `statType == null` — 该部件结构特殊（如铸模），允许

**部件 mB 需求**：`PartRequirementsCache.build()` 四阶段：
1. `part_builder` 配方的 `getCost` × 90
2. `MaterialCastingRecipe` 的 `itemCost` × 90（通过 `MaterialCastingCost` 反射读取）
3. `ItemCastingRecipe` 输出 `_cast` 后缀的，用流体的 amount
4. recipe ID 路径含 `parts/` 的，默认 90

#### 冶炼炉温度读取

`SmelteryTemperatureReader.readTemperatureFromSmeltery()` 的「激进刷新」策略：

1. 反射获取 `HeatingStructureBlockEntity` 的 `FuelModule`
2. **清空** `FuelModule` 的缓存字段（`heat`、`fuel`、`lastFuel`、`currentFuel`）
3. 调用 `FuelModule.update()` 强制重新计算
4. 遍历 `tankSupplier.get()` 中所有燃料罐 BlockEntity
5. 对每个罐的流体，按以下优先级查温度：
   - `MeltingFuelLookup.findFuel(fluid).getTemperature()` — 匠魂标准
   - `Fluid.getAttributes().getTemperature()` — Forge 标准
   - **内置兜底表**（岩浆=1300、烈焰血=1500、烈焰=1500、燃料=1000、油=800、tconstruct 命名空间=900）— 应对 KubeJS 自定义燃料未注册的情况

这种兜底表的代价是某些自定义燃料的温度可能不准确，但保证了至少能给出合理默认值。

#### 详情页数据树

`FluidPartData` 是一个不可变数据树，描述「流体能制作哪些部件、每个部件的属性和词条」：

```
FluidPartData (fluidId, entries[], buildTime)
    └─ MaterialEntry (materialId, title, SourceKind kind, parts[])
         SourceKind = BASE | COMPOSITE | DIRECT
         └─ PartInfo (itemId, item, displayName, materialId, statType, PartProperties, requiredAmount, displayStack)
            └─ PartProperties (statLines: List<Component>, modifiers: List<ModifierInfo>)
               └─ ModifierInfo (id, displayName, level, descriptionLines: List<Component>)
```

**关键设计原则**（在 `FluidPartData.java` 的 javadoc 中明确）：
> "MaterialId is the primary key; properties are a function of `(material, statType)`. The same part name under different materials is an independent `PartInfo`."

#### 异步加载

`FluidDetailScreen` 打开时：

1. 主线程立即显示 `Loading...`，初始化 UI 骨架
2. 启动后台线程：
   - 加载浇铸配方
   - 加载 `FluidPartData`
3. 后台线程完成后通过 `Minecraft.getInstance().execute(...)` 切回主线程
4. 设置 `isLoading = false`，触发 `needsLayoutRecalc = true`
5. 下一帧重新布局并显示数据

**为什么不用 CompletableFuture**：Forge 1.18.2 的渲染必须在主线程，所以最终回调必须在主线程收尾。

---

### 扩展点

#### 添加新 Tab

如需添加第 4 个 Tab：

1. **修改 `PanelDataManager.Tab` 枚举**：增加新值，例如 `RECIPES`
2. **更新 `PanelConfig`**：将 `TAB_COUNT` 从 3 改为 4
3. **修改 `PanelLayoutCalculator`**：如果新 Tab 有不同的布局，扩展其方法
4. **修改 `PanelRenderer`**：增加 `renderRecipesContent()` 方法，并在 `renderButton` 中根据 Tab 分发
5. **修改 `FloatingSearchPanel.mouseClicked`**：增加新 Tab 的点击分发逻辑
6. **修改 `FloatingSearchPanel.switchTab`**：增加进入/退出新 Tab 时的状态管理
7. **添加语言键**：在 `en_us.json` 和 `zh_cn.json` 中添加 `gui.tinkerssearch.tab.recipes`

#### 添加新卡片类型

如需添加「合金结果」之外的特殊卡片：

1. 在 `PanelRenderer` 中增加 `drawSpecialCard()` 方法
2. 在 `renderAlloyContent()` 或新 Tab 的渲染方法中调用
3. 如果卡片可点击，需要在渲染时同步构建 `ClickableArea`（参考合金结果中的可点击材料名链接）
4. 在 `FloatingSearchPanel.mouseClicked` 中增加对应的点击处理

#### 添加新的搜索匹配方式

`SearchHelper.matches()` 当前有 4 种匹配方式。如需增加（如模糊搜索）：

1. 在 `SearchHelper.matches()` 中增加新的判断逻辑
2. 如果新方式有性能开销，考虑在 `PinyinSearch` 风格的缓存类中预计算
3. 确保新方式在「材料 Tab」、「合金 Tab」中都生效（它们都调用 `SearchHelper.filterFluids`）

#### 添加新 JEI 集成

`Jei.java` 是 `@JeiPlugin` 类。如需添加新功能：

1. 实现 `registerCategories(...)` 注册自定义 JEI 类别（如果需要）
2. 实现 `registerRecipes(...)` 注册配方（如果需要）
3. 在 `PanelInteractionHandler` 中扩展 JEI 反射缓存，参考 `cacheJeiMethods()` 模式

#### 添加新配置常量

如需添加运行时可调的配置（而非编译期常量）：

1. 创建 `Config.java` 类
2. 使用 Forge 的 `FMLConfig` 或 `ModConfig.Type.CLIENT`
3. 让 `PanelConfig` 中的常量从 `Config` 读取（需改为方法调用而非 `static final`）

---

### 调试技巧

#### 启用详细日志

`build.gradle` 中已设置：

```gradle
property 'forge.logging.console.level', 'debug'
```

开发时日志会非常详细。可通过修改为 `'info'` 减少输出。

#### 临时输出调试

在代码中加 `System.out.println("Tinker's Search: ...")` 是常见的调试方式。这些字符串在最终构建中**保留**（参考 `TinkersSearch.java` 多处使用），便于用户提交日志时附带。

#### 反射调试

如果反射调用失败但日志无提示，可以临时在 `RecipeReflection.findFieldValue()` 中加：

```java
System.out.println("[Reflection] Trying " + Arrays.toString(names) + " on " + obj.getClass().getName());
```

#### 渲染调试

- 鼠标位置：`Minecraft.getInstance().mouseHandler.xpos()` 返回物理像素，需乘以 GUI 缩放比例
- 检测面板区域：`searchPanel.isPointInsidePanel(mouseX, mouseY)`
- 检测具体卡片：`searchPanel.getFluidAt(mouseX, mouseY)` 返回 `FluidStack` 或 `null`

#### 缓存调试

如需观察缓存命中：

```java
// 在 TinkersAlloyReader.getAlloyRecipes() 顶部加
System.out.println("[Cache] Alloy recipes cache hit: " + (cachedAlloyRecipes != null && !isExpired()));
```

#### 单步调试

在 IntelliJ 中：
1. 在 `TinkersSearch.java` 的 `onScreenInit` 设置断点
2. 运行 `Minecraft Client` 配置
3. 在游戏中打开冶炼炉 GUI，调试器会暂停

#### 测试用例

项目目前**没有**单元测试。这是已知的改进点。如果您希望添加测试，推荐：

- 使用 JUnit 5 测试纯逻辑类（如 `AlloyResultCalculator`、`SearchHelper`、`PinyinSearch`）
- 反射与 Minecraft API 相关的代码难以单元测试，建议通过游戏内手动测试验证

---

### 开发工作流

#### 1. 选择任务

- 在 [GitHub Issues](https://github.com/leipishu/TinkersSearch/issues) 中寻找标有 `good-first-issue` 或 `help-wanted` 的 Issue
- 或者参考 [Contributing](Contributing#c-贡献) 中的「扩展点」章节自行设计

#### 2. 创建分支

```bash
git checkout master
git pull origin master
git checkout -b feature/my-feature
```

#### 3. 实现与测试

```bash
./gradlew runClient
```

在开发环境中测试您的修改。建议覆盖以下场景：
- 1.18.2 默认环境
- 安装 JEI 与不安装 JEI 各测试一次
- 完整版构建与精简版构建各测试一次（如果您的修改涉及拼音或反射）

#### 4. 代码检查清单

提交前自检：

- [ ] 是否添加了 `package-info.java`（新包）？
- [ ] 公开方法是否有 Javadoc？
- [ ] 反射调用是否容错？
- [ ] 新增缓存是否提供 `invalidate()` 方法？
- [ ] 渲染代码是否在 `finally` 块中恢复 GL 状态？
- [ ] 是否避免在渲染循环中创建对象？
- [ ] 是否更新了对应的语言文件（`en_us.json` 和 `zh_cn.json`）？
- [ ] 是否更新了对应 wiki 页面？

#### 5. 提交

```bash
git add .
git commit -m "feat(alloy): support pinyin search in alloy materials list

- Add PinyinSearch.getPinyin() call in AlloyQueryHandler.filterMaterials()
- Cache pinyin results
- Update zh_cn.json and en_us.json

Closes #42"
```

#### 6. 推送与 PR

```bash
git push origin feature/my-feature
```

在 GitHub 上向 `master` 提 Pull Request，描述：
- 做了什么改动
- 为什么改动（关联 Issue）
- 测试了哪些场景
- 是否有破坏性变更

#### 7. 版本号管理

- **patch**（1.6.0 → 1.6.1）：Bug 修复、小改进
- **minor**（1.6.0 → 1.7.0）：新功能、向后兼容
- **major**（1.6.0 → 2.0.0）：破坏性变更（API 变更、最低版本提升）

更新 `build.gradle` 中的 `version` 字段：
```gradle
version = '1.6.1'
```

并在 `Changelog.md` 中添加对应条目。

#### 8. 多版本同步

如果修改同时影响 1.18.2 / 1.19.2 / 1.20.1：

1. 先在 `master`（1.18.2）上完成开发
2. cherry-pick 到 `1.19.2` 分支：
   ```bash
   git checkout 1.19.2
   git cherry-pick <commit-hash>
   ```
3. 解决冲突（通常是 import 路径和 API 差异）
4. 同样 cherry-pick 到 `1.20.1` 分支

---

#

---

## English

## e-development-guide

## Development Guide

This guide is for developers who want to contribute to TinkersSearch, build custom versions, or understand the internal architecture. It covers project structure, build process, core architecture, extension points, and development workflow.

#### Table of Contents

1. [Environment Setup](#environment-setup)
2. [Project Structure](#project-structure)
3. [Build & Run](#build--run)
4. [Core Architecture](#core-architecture)
5. [Key Subsystems](#key-subsystems)
6. [Extension Points](#extension-points)
7. [Debugging Tips](#debugging-tips)
8. [Development Workflow](#development-workflow)

---

### Environment Setup

#### Required Tools

| Tool | Version | Note |
|------|---------|------|
| **JDK** | 17 | Required; Eclipse Temurin or OpenJDK 17 recommended |
| **Git** | any recent | for clone and commit |
| **Gradle** | 7.x (optional) | the `gradlew` wrapper is bundled; no separate install needed |

#### System Requirements

- **Memory**: ≥ 8 GB (Gradle needs `-Xmx3G` for decompilation)
- **Disk**: ≥ 5 GB free (includes Minecraft decompiled source)
- **OS**: Windows / macOS / Linux all work

#### Clone

```bash
git clone https://github.com/leipishu/TinkersSearch.git
cd TinkersSearch
```

The first build downloads Forge MDK and dependencies (~1-2 GB); please be patient.

---

### Project Structure

```
TinkersSearch/
├── build.gradle                      # Build script
├── gradle.properties                 # Gradle config (memory, daemon)
├── gradlew / gradlew.bat             # Gradle wrapper
├── settings.gradle
├── LICENSE.txt                       # LGPL-3.0
├── CREDITS.txt                       # Credits
├── README.md
└── src/
    └── main/
        ├── java/top/leipishu/tinkerssearch/
        │   ├── TinkersSearch.java              # Main entry (@Mod class)
        │   ├── KeyBindings.java                # Keybinding registration
        │   ├── package-info.java
        │   │
        │   ├── client/
        │   │   ├── gui/
        │   │   │   ├── FloatingSearchPanel.java       # Panel façade
        │   │   │   ├── FluidDetailScreen.java          # Fluid detail screen
        │   │   │   ├── PanelInteractionHandler.java    # Mouse/keyboard/JEI
        │   │   │   ├── panel/
        │   │   │   │   ├── PanelAnimationManager.java  # Slide in/out
        │   │   │   │   ├── PanelDataManager.java        # State + data
        │   │   │   │   ├── PanelLayoutCalculator.java   # Geometry
        │   │   │   │   ├── PanelRenderer.java           # Main renderer
        │   │   │   │   └── package-info.java
        │   │   │   └── components/
        │   │   │       ├── SearchBox.java             # Reusable search box
        │   │   │       ├── SearchBoxStyle.java        # Style presets
        │   │   │       ├── ScrollBar.java             # Reusable scrollbar
        │   │   │       ├── CardBackground.java        # Card background
        │   │   │       └── package-info.java
        │   │   └── render/
        │   │       ├── ScissorHelper.java            # GL scissor wrapper
        │   │       └── package-info.java
        │   │
        │   ├── alloy/                                 # Alloy query subsystem
        │   │   ├── AlloyQueryHandler.java            # State machine
        │   │   ├── AlloyResultCalculator.java        # Chain calculation
        │   │   ├── AlloyRecipeData.java              # Recipe data + feasibility
        │   │   ├── TinkersAlloyReader.java           # Multi-strategy loader
        │   │   └── package-info.java
        │   │
        │   ├── recipe/                                # Recipe + material parsing
        │   │   ├── CastingRecipeHelper.java          # Casting recipe scanner
        │   │   ├── MaterialResolver.java             # Fluid → MaterialId
        │   │   ├── MaterialCompatibility.java        # Part↔material compat
        │   │   ├── MaterialCastingCost.java          # Reflective itemCost read
        │   │   ├── PartRequirementsCache.java        # Part mB requirements
        │   │   ├── RecipeReflection.java             # Reflection toolkit
        │   │   └── package-info.java
        │   │
        │   ├── smeltery/                             # Smeltery interaction
        │   │   ├── SmelteryClickHandler.java         # Move to bottom
        │   │   ├── SmelteryTemperatureReader.java    # Temperature read
        │   │   ├── SmelteryDataHelper.java           # Tank data + icon render
        │   │   └── package-info.java
        │   │
        │   ├── data/                                  # Data layer
        │   │   ├── FavoritesManager.java             # Favorites persistence
        │   │   ├── FluidPartData.java                # Detail-screen data tree
        │   │   ├── FluidPartDataCache.java           # Tree builder
        │   │   └── package-info.java
        │   │
        │   ├── utils/                                 # Utilities
        │   │   ├── SearchHelper.java                 # Multi-strategy filter
        │   │   ├── PartPropertyHelper.java            # Compat shim
        │   │   ├── pinyin/
        │   │   │   ├── PinyinSearch.java              # pinyin4j wrapper
        │   │   │   └── ...
        │   │   └── package-info.java
        │   │
        │   ├── jei/                                   # JEI integration
        │   │   ├── Jei.java                           # @JeiPlugin
        │   │   └── package-info.java
        │   │
        │   └── config/
        │       ├── PanelConfig.java                  # All UI constants
        │       └── package-info.java
        │
        └── resources/
            ├── assets/tinkerssearch/
            │   ├── lang/en_us.json                    # English locale
            │   ├── lang/zh_cn.json                    # Chinese locale
            │   └── logo.png                           # Mod icon
            └── META-INF/mods.toml                     # Mod metadata
```

#### Package Responsibilities

| Package | Responsibility |
|---------|----------------|
| `tinkerssearch` (root) | Main mod class, keybindings |
| `client.gui` | Panel and detail screen UI |
| `client.gui.panel` | Panel collaborators (data/animation/layout/render) |
| `client.gui.components` | Reusable UI components |
| `client.render` | GL utilities |
| `alloy` | Alloy query subsystem |
| `recipe` | Recipe and material parsing (includes reflection toolkit) |
| `smeltery` | Smeltery reading and interaction |
| `data` | Data persistence and detail-screen data tree |
| `utils` | General utilities (search, pinyin) |
| `jei` | JEI integration |
| `config` | UI constants central |

---

### Build & Run

#### Full Build (default)

```bash
./gradlew build
```

Output:
- `build/libs/tinkerssearch-1.6.0-beta.jar` — Full build (with pinyin4j)
- ~520 KB

#### Lite Build

```bash
./gradlew build -PincludePinyin4j=false
```

Output:
- `build/libs/tinkerssearch-1.6.0-beta-lite.jar` — Lite build (without pinyin4j)
- ~215 KB

#### Importing into IDE

##### IntelliJ IDEA

1. `File → Open` and select the project root
2. Wait for Gradle sync (5-10 minutes first time)
3. Wait for ForgeGradle to decompile Minecraft (10 minutes first time)
4. The `Minecraft Client` run configuration is auto-generated

##### Eclipse

1. `File → Import → Existing Gradle Project`
2. Select the project root
3. Wait for sync to complete
4. The `runClient` run configuration is auto-generated

##### VS Code

Install `Extension Pack for Java`, then `File → Open Folder`.

#### Launching Dev Environment

```bash
# Full build
./gradlew runClient

# Lite build
./gradlew runClient -PincludePinyin4j=false
```

Launches a dev Minecraft client with TinkersSearch, Tinkers' Construct, Mantle, and JEI. Create a test world and place a Smeltery.

#### Build Output Location

```
build/libs/
├── tinkerssearch-1.6.0-beta.jar             # Full build (reobfJar output)
├── tinkerssearch-1.6.0-beta-lite.jar        # Lite build (with -PincludePinyin4j=false)
├── tinkerssearch-1.6.0-beta-sources.jar     # Sources JAR (optional)
└── tinkerssearch-1.6.0-beta-dev.jar        # Dev build (not reobf'd)
```

**For end users**: `tinkerssearch-1.6.0-beta.jar` or `tinkerssearch-1.6.0-beta-lite.jar`.

#### Clean Build

```bash
./gradlew clean
```

Deletes the entire `build/` directory. If builds fail inexplicably, try `clean` first.

#### How `includePinyin4j` Works

`build.gradle` uses a conditional to decide whether to bundle pinyin4j:

```gradle
if (project.hasProperty('includePinyin4j') && project.property('includePinyin4j') == 'false') {
    // Don't bundle pinyin4j
} else {
    minecraftLibrary 'com.belerweb:pinyin4j:2.5.1'
    jarJar(group: 'com.belerweb', name: 'pinyin4j', version: '[2.5,3.0)') {
        jarJar.pin(it, '2.5.1')
    }
}
```

The `PinyinSearch` class still exists in the Lite build, but at runtime pinyin4j classes are absent — `NoClassDefFoundError` is caught and an empty string is returned, achieving graceful degradation.

---

### Core Architecture

#### 1. Mod Entry & Event Routing

`TinkersSearch.java` is the `@Mod("tinkerssearch")` main class. It:

1. **Detects the smeltery screen**: via `screen.getClass().getName().contains("SmelteryScreen")` (a class-name match — **avoids hard dependency** on Tinkers' GUI classes)
2. **Reflects to get the BlockEntity**: tries field names `te`, `tileEntity`, `blockEntity`, `smeltery`, `tile` in order
3. **Injects the panel**: adds `FloatingSearchPanel` to `screen.renderables` so Minecraft's vanilla render loop calls it
4. **Routes events**: all Forge screen events (mouse, keyboard, wheel, render) are intercepted via `@SubscribeEvent` and forwarded to the panel or detail screen

**Key design**: class-name string matching instead of `instanceof` avoids hard dependency on Tinkers' Construct GUI classes, letting the mod work across Tinkers minor versions.

#### 2. Panel Façade Pattern

`FloatingSearchPanel` extends `AbstractWidget` (so it can be added to `screen.renderables`), but is actually a **façade** delegating all logic to five collaborators:

```
FloatingSearchPanel (façade)
    ├── PanelDataManager        (state and data)
    ├── PanelAnimationManager   (slide in/out animation)
    ├── PanelLayoutCalculator   (geometry)
    ├── PanelRenderer           (rendering)
    └── PanelInteractionHandler (mouse/keyboard/JEI interaction)
```

This split gives each class a single responsibility:
- `PanelDataManager` holds 5 scroll offsets, 3 tab states, 3 fluid-list pairs
- `PanelAnimationManager` only manages animation timing and offset
- `PanelLayoutCalculator` is pure geometry, no side effects
- `PanelRenderer` builds the per-frame `clickableAreas` list (for click hit-testing)
- `PanelInteractionHandler` owns the `SearchBox` instance and JEI reflection cache

#### 3. Double-Pass Rendering

The panel is rendered **twice** per frame:

1. **First pass** (vanilla render loop): `screen.renderables` calls `panel.renderButton()` — used for state updates and JEI exclusion-area computation
2. **Second pass** (`ScreenEvent.DrawScreenEvent.Post`): re-renders at z=500 to ensure the panel shows above JEI

This double-pass ensures:
- First pass lets JEI correctly perceive the panel position (avoids overlap)
- Second pass ensures the panel is visually always on top

#### 4. Detail Screen "Doesn't Close the Smeltery" Mechanism

`FluidDetailScreen` makes the user perceive a floating window via:

1. Capture the current Screen as `savedScreen` before opening
2. `FluidDetailScreen.render` first calls `savedScreen.render(...)` to render underneath
3. Then fill a semi-transparent black overlay
4. Draw the detail window at z=500
5. On close, `mc.setScreen(savedScreen)` restores
6. The main mod's `onScreenInit` detects `FluidDetailScreen` and returns early, **NOT** removing `searchPanel`
7. Scroll-position snapshot via `saveScrollSnapshot()` / `restoreScrollSnapshotIfPresent()`

#### 5. Reflection Tolerance

TinkersSearch heavily uses reflection for compatibility with:
- Different Tinkers' Construct versions (field-name changes)
- KubeJS / CraftTweaker dynamic recipe mods
- Different Forge mappings (official / MCP)

All reflection calls are centralized in `RecipeReflection` with consistent `null` / empty-collection defaults on failure.

---

### Key Subsystems

#### Alloy Query Subsystem

**State machine**: `AlloyQueryHandler` is a singleton, holding:
- `isQueryMode` — whether in alloy query mode
- `selectedMaterial` — the currently selected material
- `currentResults` — current result list
- `currentSearchTerm` — current search term
- `lastKnownTemperature` / `lastTemperatureUpdate` — 200ms temperature cache

**Data flow**:

```
User input → performQuery()
    ↓
TinkersAlloyReader.getAllSmelteryFluids()    (5s cache)
    ↓
SearchHelper.filterFluids()
    ↓
filteredMaterials (displayed)
    ↓
User clicks a material card → selectMaterial()
    ↓
selectedMaterial.amount = 10000  (treat as infinite)
    ↓
AlloyResultCalculator.calculateAlloyChain()
    ↓
Recursive chain building (MAX_CHAIN_DEPTH = 3)
    ↓
Sort by isFullyFeasible()
    ↓
currentResults (displayed)
```

#### Recipe & Material Parsing Subsystem

**Core challenge**: Tinkers 3's `MaterialCastingRecipe` is a **single universal recipe** whose output is dynamically generated by `IMaterialItem.withMaterial(mat)`. You cannot determine "can material X make part Y" by simple recipe-fluid-list matching.

**Solution**: material-centric design

- `CastingRecipeHelper.getAllCastablePartTypes()` scans every casting recipe's output, filters for `IMaterialItem`, skips cast-mold items
- `CastingRecipeHelper.getPartTypesForMaterial(mat)` calls `materialCanProduce(item, mat)` for each part type:
  1. `MaterialRegistry.getMaterialStats(mat, statType).isPresent()` — does this statType have stats
  2. `item.canUseMaterial(mat)` — does the part accept this material
  3. `statType == null` — the part is structurally special (e.g. cast mold), allow

**Part mB requirements**: `PartRequirementsCache.build()` has four stages:
1. `part_builder` recipes' `getCost` × 90
2. `MaterialCastingRecipe`'s `itemCost` × 90 (via `MaterialCastingCost` reflection)
3. `ItemCastingRecipe` outputs ending in `_cast`: use the fluid's amount
4. Recipe IDs containing `parts/`: default 90

#### Smeltery Temperature Reading

`SmelteryTemperatureReader.readTemperatureFromSmeltery()` uses an "aggressive refresh" strategy:

1. Reflect to get the `HeatingStructureBlockEntity`'s `FuelModule`
2. **Clear** `FuelModule`'s cached fields (`heat`, `fuel`, `lastFuel`, `currentFuel`)
3. Call `FuelModule.update()` to force a recalculation
4. Walk every fuel-tank BlockEntity from `tankSupplier.get()`
5. For each tank's fluid, query temperature in priority order:
   - `MeltingFuelLookup.findFuel(fluid).getTemperature()` — Tinkers canonical
   - `Fluid.getAttributes().getTemperature()` — Forge standard
   - **Hardcoded fallback table** (lava=1300, blazing blood=1500, blaze=1500, fuel=1000, oil=800, tconstruct namespace=900) — for KubeJS custom fuels not registered with `MeltingFuelLookup`

The cost of this fallback table is that some custom fuels' temperatures may be inaccurate, but it ensures at least a reasonable default.

#### Detail-Screen Data Tree

`FluidPartData` is an immutable data tree describing "what parts a fluid can make, and each part's stats and traits":

```
FluidPartData (fluidId, entries[], buildTime)
    └─ MaterialEntry (materialId, title, SourceKind kind, parts[])
         SourceKind = BASE | COMPOSITE | DIRECT
         └─ PartInfo (itemId, item, displayName, materialId, statType, PartProperties, requiredAmount, displayStack)
            └─ PartProperties (statLines: List<Component>, modifiers: List<ModifierInfo>)
               └─ ModifierInfo (id, displayName, level, descriptionLines: List<Component>)
```

**Key design principle** (from `FluidPartData.java` javadoc):
> "MaterialId is the primary key; properties are a function of `(material, statType)`. The same part name under different materials is an independent `PartInfo`."

#### Async Loading

When `FluidDetailScreen` opens:

1. The main thread immediately shows `Loading...` and initializes the UI skeleton
2. A background thread starts:
   - Load casting recipes
   - Load `FluidPartData`
3. On completion, the background thread hops to the main thread via `Minecraft.getInstance().execute(...)`
4. Sets `isLoading = false` and triggers `needsLayoutRecalc = true`
5. The next frame relayouts and displays data

**Why not CompletableFuture**: Forge 1.18.2 rendering must be on the main thread, so the final callback must finish on the main thread.

---

### Extension Points

#### Adding a New Tab

To add a 4th tab:

1. **Modify `PanelDataManager.Tab` enum**: add a new value, e.g. `RECIPES`
2. **Update `PanelConfig`**: change `TAB_COUNT` from 3 to 4
3. **Modify `PanelLayoutCalculator`**: if the new tab has a different layout, extend its methods
4. **Modify `PanelRenderer`**: add `renderRecipesContent()` and dispatch in `renderButton` by tab
5. **Modify `FloatingSearchPanel.mouseClicked`**: add click dispatch for the new tab
6. **Modify `FloatingSearchPanel.switchTab`**: add state management for entering/leaving the new tab
7. **Add lang keys**: `gui.tinkerssearch.tab.recipes` in both `en_us.json` and `zh_cn.json`

#### Adding a New Card Type

To add a special card type beyond "alloy result":

1. Add a `drawSpecialCard()` method in `PanelRenderer`
2. Call it from `renderAlloyContent()` or the new tab's render method
3. If the card is clickable, build a `ClickableArea` during render (see how the alloy-result material-name link does it)
4. Add click handling in `FloatingSearchPanel.mouseClicked`

#### Adding a New Search Match Strategy

`SearchHelper.matches()` currently has 4 strategies. To add (e.g. fuzzy search):

1. Add new logic to `SearchHelper.matches()`
2. If the new strategy has performance cost, pre-compute in a cache class (like `PinyinSearch`)
3. Make sure the new strategy works on both the Materials tab and the Alloy tab (both call `SearchHelper.filterFluids`)

#### Adding New JEI Integration

`Jei.java` is the `@JeiPlugin` class. To add new features:

1. Implement `registerCategories(...)` to register custom JEI categories (if needed)
2. Implement `registerRecipes(...)` to register recipes (if needed)
3. Extend the JEI reflection cache in `PanelInteractionHandler` following the `cacheJeiMethods()` pattern

#### Adding New Configuration

To add runtime-tunable config (not compile-time constants):

1. Create a `Config.java` class
2. Use Forge's `FMLConfig` or `ModConfig.Type.CLIENT`
3. Make `PanelConfig` constants read from `Config` (requires changing from `static final` to method calls)

---

### Debugging Tips

#### Enabling Verbose Logging

`build.gradle` already sets:

```gradle
property 'forge.logging.console.level', 'debug'
```

Dev logs will be very detailed. Change to `'info'` to reduce output.

#### Temporary Debug Output

Adding `System.out.println("Tinker's Search: ...")` is a common debug approach. These strings are **kept** in the final build (see `TinkersSearch.java`), making it easy for users to attach relevant lines when filing issues.

#### Reflection Debugging

If a reflection call fails silently, temporarily add to `RecipeReflection.findFieldValue()`:

```java
System.out.println("[Reflection] Trying " + Arrays.toString(names) + " on " + obj.getClass().getName());
```

#### Rendering Debugging

- Mouse position: `Minecraft.getInstance().mouseHandler.xpos()` returns physical pixels; multiply by GUI scale
- Test panel area: `searchPanel.isPointInsidePanel(mouseX, mouseY)`
- Test specific card: `searchPanel.getFluidAt(mouseX, mouseY)` returns `FluidStack` or `null`

#### Cache Debugging

To observe cache hits:

```java
// At the top of TinkersAlloyReader.getAlloyRecipes()
System.out.println("[Cache] Alloy recipes cache hit: " + (cachedAlloyRecipes != null && !isExpired()));
```

#### Step Debugging

In IntelliJ:
1. Set a breakpoint in `TinkersSearch.java`'s `onScreenInit`
2. Run the `Minecraft Client` configuration
3. Open a Smeltery GUI in-game; the debugger will pause

#### Test Cases

The project currently has **no** unit tests. This is a known improvement area. If you want to add tests:

- Use JUnit 5 for pure-logic classes (`AlloyResultCalculator`, `SearchHelper`, `PinyinSearch`)
- Reflection and Minecraft-API code is hard to unit test; verify via in-game manual testing

---

### Development Workflow

#### 1. Pick a Task

- Look for `good-first-issue` or `help-wanted` issues on [GitHub Issues](https://github.com/leipishu/TinkersSearch/issues)
- Or design your own based on the "Extension Points" section in [Contributing](Contributing#e-contributing)

#### 2. Create a Branch

```bash
git checkout master
git pull origin master
git checkout -b feature/my-feature
```

#### 3. Implement and Test

```bash
./gradlew runClient
```

Test your changes in the dev environment. Recommended test matrix:
- 1.18.2 default environment
- With and without JEI installed
- Both Full and Lite builds (if your change touches pinyin or reflection)

#### 4. Code Review Checklist

Before committing, self-check:

- [ ] Added `package-info.java` for new packages?
- [ ] Javadoc on public methods?
- [ ] Reflection calls tolerate failure?
- [ ] New caches expose `invalidate()`?
- [ ] Rendering code restores GL state in `finally`?
- [ ] Avoided creating objects in the render loop?
- [ ] Updated lang files (`en_us.json` AND `zh_cn.json`)?
- [ ] Updated corresponding wiki page?

#### 5. Commit

```bash
git add .
git commit -m "feat(alloy): support pinyin search in alloy materials list

- Add PinyinSearch.getPinyin() call in AlloyQueryHandler.filterMaterials()
- Cache pinyin results
- Update zh_cn.json and en_us.json

Closes #42"
```

#### 6. Push and PR

```bash
git push origin feature/my-feature
```

Open a Pull Request against `master` on GitHub, describing:
- What changed
- Why (link the Issue)
- What scenarios were tested
- Any breaking changes

#### 7. Version Numbering

- **patch** (1.6.0 → 1.6.1): bug fixes, small improvements
- **minor** (1.6.0 → 1.7.0): new features, backward compatible
- **major** (1.6.0 → 2.0.0): breaking changes (API changes, minimum version bumps)

Update the `version` field in `build.gradle`:
```gradle
version = '1.6.1'
```

And add an entry to `Changelog.md`.

#### 8. Multi-Version Sync

If your change affects 1.18.2 / 1.19.2 / 1.20.1 simultaneously:

1. Complete development on `master` (1.18.2) first
2. Cherry-pick to `1.19.2`:
   ```bash
   git checkout 1.19.2
   git cherry-pick <commit-hash>
   ```
3. Resolve conflicts (usually import paths and API differences)
4. Cherry-pick to `1.20.1` the same way

---
