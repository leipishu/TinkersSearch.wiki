[中文](#中文) | [English](#english)

---

## 中文

## c-贡献

## 贡献

欢迎为 TinkersSearch 贡献代码、提交 Issue 或改进文档！提交 Pull Request 前请先阅读 [开发指南](Development-Guide#c-开发指南) 了解项目架构与构建流程。

#### 贡献流程

1. **Fork 仓库**：在 GitHub 上 Fork [leipishu/TinkersSearch](https://github.com/leipishu/TinkersSearch)
2. **克隆到本地**：`git clone https://github.com/<your-username>/TinkersSearch.git`
3. **创建分支**：`git checkout -b feature/<your-feature-name>` 或 `fix/<your-fix-name>`
4. **编写代码**：遵循下方「代码规范」
5. **本地测试**：`./gradlew runClient` 启动开发环境测试
6. **提交 commit**：使用清晰的 commit message（详见「Commit 规范」）
7. **推送并提 PR**：推送到您的 Fork，向 `master` 分支提 Pull Request
8. **等待 review**：维护者会尽快回复

#### Issue 标签说明

提交 Issue 时请选择合适的标签：

| 标签 | 说明 |
|------|------|
| `bug` | 缺陷 |
| `enhancement` | 新功能请求 |
| `documentation` | 文档改进 |
| `performance` | 性能相关 |
| `ui` | 界面相关 |
| `localization` | 翻译相关 |
| `compatibility` | 与其他模组兼容性 |
| `triage` | 待分类 |
| `confirmed` | 已确认 |
| `in-progress` | 开发中 |
| `help-wanted` | 需要帮助 |
| `good-first-issue` | 适合新贡献者 |
| `priority-critical` | 严重问题 |
| `priority-high` | 高优先级 |
| `priority-medium` | 中优先级 |
| `priority-low` | 低优先级 |
| `module-panel` | 搜索面板模块 |
| `module-alloy` | 合金模式模块 |
| `module-materials` | 全部材料模块 |
| `module-detail-screen` | 流体详情页模块 |
| `module-favorites` | 收藏模块 |
| `module-jei` | JEI 集成模块 |
| `module-pinyin` | 拼音搜索模块 |
| `module-config` | 配置与常量 |
| `module-rendering` | 渲染层（OpenGL、Scissor 等） |
| `module-reflection` | 反射工具类 |

#### 代码规范

##### Java 风格

- **JDK**：17
- **包名**：`top.leipishu.tinkerssearch.<module>`
- **类名**：大驼峰（`FloatingSearchPanel`）
- **方法名**：小驼峰（`refreshMoltenFluids`）
- **常量**：全大写下划线（`PANEL_WIDTH`）
- **字段**：小驼峰（`currentTab`）
- 每个包必须有 `package-info.java` 描述用途
- 公开 API 必须有 Javadoc

##### 反射容错

任何使用反射的代码必须：
1. 捕获通用 `Exception`（不要捕获具体子类，避免遗漏）
2. 失败时返回合理的默认值（`null`、`Optional.empty()`、`ItemStack.EMPTY`、空列表）
3. 不向调用方抛出反射异常
4. 优先使用 `RecipeReflection` 中已有的工具方法

##### 缓存策略

- 短期缓存（< 1 秒）：温度、BlockEntity 引用等易变数据
- 中期缓存（1-5 秒）：流体列表、合金配方等
- 长期缓存（直到 invalidate）：部件数据、material registry 等不变的注册表
- 所有缓存必须提供 `invalidate()` / `clear()` / `clearCache()` 方法
- 配方重载时通过 `CastingRecipeHelper.invalidateCache()` 级联清除

##### 渲染规则

- 任何 GL 状态修改必须保存原状态，在 `finally` 块中恢复
- 使用 `ScissorHelper` 而非直接调用 `GL11.glScissor`
- 文本截断用 `font.plainSubstrByWidth` + "…"
- 颜色常量集中在 `PanelConfig`
- 避免在渲染循环中创建新对象

##### Commit 规范

使用 [Conventional Commits](https://www.conventionalcommits.org/) 风格：

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type：**

| Type | 含义 |
|------|------|
| `feat` | 新功能 |
| `fix` | 修复缺陷 |
| `docs` | 文档变更 |
| `style` | 代码格式（不影响功能） |
| `refactor` | 重构（既不是 feat 也不是 fix） |
| `perf` | 性能优化 |
| `test` | 测试相关 |
| `chore` | 构建/工具/依赖变更 |
| `ci` | CI 配置变更 |

**Scope：** 可选，受影响模块，如 `panel`、`alloy`、`jei`、`detail-screen`

**示例：**

```
feat(alloy): support pinyin search in alloy materials list

- Add PinyinSearch.getPinyin() call in AlloyQueryHandler.filterMaterials()
- Cache pinyin results to avoid repeated computation
- Add test case for matching "tong" to "Copper / 铜"

Closes #42
```

#### 分支管理

- `master`：1.18.2 主开发分支（默认）
- `1.19.2`：1.19.2 适配分支
- `1.20.1`：1.20.1 适配分支
- `refactor/package-structure`：长期重构分支

新功能请在 `master` 上开发。1.19.2 / 1.20.1 的适配通过 cherry-pick 或 rebase 同步。

#### 提 Issue 的建议

提 Bug Issue 时请包含：

1. **环境信息**：Minecraft / Forge / 匠魂 / JEI / TinkersSearch 版本
2. **复现步骤**：详细的步骤让维护者能复现
3. **预期行为**：您认为应该发生什么
4. **实际行为**：实际发生了什么
5. **日志**：附上 `.minecraft/logs/latest.log` 中 `Tinker's Search:` 开头的所有行
6. **截图/录屏**（可选）：帮助理解 UI 问题

提 Feature Request 时请包含：

1. **使用场景**：您在什么情况下需要这个功能
2. **建议的实现**（可选）：您觉得应该怎么做
3. **替代方案**（可选）：是否有现成的解决方法

#### 文档贡献

Wiki 文档与本仓库分离，位于 `TinkersSearch.wiki` 仓库。修改文档：

1. Fork [leipishu/TinkersSearch.wiki](https://github.com/leipishu/TinkersSearch.wiki)
2. 编辑对应 .md 文件
3. **必须保持中英双语对照**（详见现有页面格式）
4. 提 PR 到 wiki 仓库

#### 行为准则

请保持友善和尊重。我们欢迎所有水平的贡献者，无论您是初学者还是资深开发者。

---

#

---

## English

## e-contributing

## Contributing

Contributions to TinkersSearch — code, issues, or docs — are welcome! Before opening a Pull Request, please read the [Development Guide](Development-Guide#e-development-guide) for project architecture and build process.

#### Contribution Workflow

1. **Fork the repo** on GitHub: [leipishu/TinkersSearch](https://github.com/leipishu/TinkersSearch)
2. **Clone locally**: `git clone https://github.com/<your-username>/TinkersSearch.git`
3. **Create a branch**: `git checkout -b feature/<your-feature-name>` or `fix/<your-fix-name>`
4. **Write code** following the "Code Conventions" below
5. **Test locally**: `./gradlew runClient` to launch the dev environment
6. **Commit** with a clear message (see "Commit Conventions")
7. **Push and open a PR** against the `master` branch
8. **Wait for review**: maintainers will respond ASAP

#### Issue Labels

When filing an Issue, choose an appropriate label:

| Label | Description |
|-------|-------------|
| `bug` | Something isn't working |
| `enhancement` | New feature or request |
| `documentation` | Documentation improvements |
| `performance` | Performance related |
| `ui` | UI/UX related |
| `localization` | Translation related |
| `compatibility` | Compatibility with other mods |
| `triage` | Needs triage |
| `confirmed` | Confirmed issue |
| `in-progress` | Being worked on |
| `help-wanted` | Need contributors |
| `good-first-issue` | Good for newcomers |
| `priority-critical` | Game-breaking |
| `priority-high` | High priority |
| `priority-medium` | Medium priority |
| `priority-low` | Low priority |
| `module-panel` | Search panel module |
| `module-alloy` | Alloy mode module |
| `module-materials` | All Materials module |
| `module-detail-screen` | Fluid Detail Screen module |
| `module-favorites` | Favorites module |
| `module-jei` | JEI integration module |
| `module-pinyin` | Pinyin search module |
| `module-config` | Configuration and constants |
| `module-rendering` | Rendering layer (OpenGL, Scissor, etc.) |
| `module-reflection` | Reflection toolkit |

#### Code Conventions

##### Java Style

- **JDK**: 17
- **Package**: `top.leipishu.tinkerssearch.<module>`
- **Class names**: UpperCamelCase (`FloatingSearchPanel`)
- **Method names**: lowerCamelCase (`refreshMoltenFluids`)
- **Constants**: UPPER_SNAKE_CASE (`PANEL_WIDTH`)
- **Fields**: lowerCamelCase (`currentTab`)
- Every package must have a `package-info.java` describing its purpose
- Public API must have Javadoc

##### Reflection Tolerance

Any code using reflection must:
1. Catch generic `Exception` (don't catch specific subclasses — avoid missing edge cases)
2. Return a sensible default on failure (`null`, `Optional.empty()`, `ItemStack.EMPTY`, empty list)
3. Never propagate reflection exceptions to callers
4. Prefer existing helpers in `RecipeReflection`

##### Caching Strategy

- Short-term cache (< 1s): temperature, BlockEntity refs (mutable data)
- Mid-term cache (1-5s): fluid lists, alloy recipes
- Long-term cache (until invalidate): part data, material registry (immutable registry)
- All caches must expose `invalidate()` / `clear()` / `clearCache()`
- Recipe reloads cascade through `CastingRecipeHelper.invalidateCache()`

##### Rendering Rules

- Any GL state modification must save the previous state and restore it in a `finally` block
- Use `ScissorHelper` instead of calling `GL11.glScissor` directly
- Truncate text with `font.plainSubstrByWidth` + "…"
- Centralize color constants in `PanelConfig`
- Avoid creating new objects inside the render loop

##### Commit Conventions

Use [Conventional Commits](https://www.conventionalcommits.org/) style:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**

| Type | Meaning |
|------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation |
| `style` | Code formatting (no functional change) |
| `refactor` | Refactor (neither feat nor fix) |
| `perf` | Performance improvement |
| `test` | Tests |
| `chore` | Build / tooling / dependency |
| `ci` | CI configuration |

**Scope**: optional, the affected module — e.g. `panel`, `alloy`, `jei`, `detail-screen`

**Example:**

```
feat(alloy): support pinyin search in alloy materials list

- Add PinyinSearch.getPinyin() call in AlloyQueryHandler.filterMaterials()
- Cache pinyin results to avoid repeated computation
- Add test case for matching "tong" to "Copper / 铜"

Closes #42
```

#### Branch Management

- `master`: main development branch for 1.18.2 (default)
- `1.19.2`: 1.19.2 adaptation branch
- `1.20.1`: 1.20.1 adaptation branch
- `refactor/package-structure`: long-running refactor branch

New features should be developed on `master`. Adaptation to 1.19.2 / 1.20.1 is synced via cherry-pick or rebase.

#### Filing Issues

For Bug Reports, please include:

1. **Environment**: Minecraft / Forge / Tinkers' / JEI / TinkersSearch versions
2. **Reproduction steps**: detailed steps so maintainers can reproduce
3. **Expected behavior**: what you thought would happen
4. **Actual behavior**: what actually happened
5. **Logs**: attach all lines starting with `Tinker's Search:` from `.minecraft/logs/latest.log`
6. **Screenshots/videos** (optional): help clarify UI issues

For Feature Requests, please include:

1. **Use case**: when would you need this feature
2. **Suggested implementation** (optional): how you think it should work
3. **Alternatives** (optional): any current workaround

#### Documentation Contributions

Wiki docs live in a separate `TinkersSearch.wiki` repo. To modify docs:

1. Fork [leipishu/TinkersSearch.wiki](https://github.com/leipishu/TinkersSearch.wiki)
2. Edit the relevant .md file
3. **Maintain bilingual CN/EN layout** (see existing pages for the format)
4. Open a PR against the wiki repo

#### Code of Conduct

Please be kind and respectful. Contributors of all skill levels are welcome — beginner or veteran alike.

---
