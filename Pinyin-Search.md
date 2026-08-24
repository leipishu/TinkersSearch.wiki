[中文](#中文) | [English](#english)

---

## 中文

## c-拼音搜索

## 拼音搜索

拼音搜索让您可以用**全拼**或**拼音首字母**搜索中文流体名称。例如输入 `tong` 或 `t` 都能匹配「铜 / 熔融铜」。

> ⚠️ **仅完整版支持**：精简版（`-lite`）不含 `pinyin4j`，拼音搜索不可用。请使用完整版 JAR 文件。详见 [Installation](Installation#c-安装)。

#### 支持的匹配方式

| 匹配方式 | 示例 | 匹配目标 |
|---------|------|---------|
| 显示名包含 | `铜` | 任何名称包含「铜」的流体 |
| 注册名包含 | `copper` | 注册路径包含 `copper` 的流体 |
| 拼音全拼包含 | `tong` | 名称中字符的拼音连写包含 `tong` |
| 拼音首字母包含 | `t` | 名称中字符的拼音首字母连写包含 `t` |
| 首字母组合 | `rt` | 「熔融铁」→ 拼音 `rong tie` → 首字母 `rt` |

四个匹配方式采用 **OR 关系**——任意一种匹配成功即显示该流体。

#### 拼音转换规则

由 `top.leipishu.tinkerssearch.utils.pinyin.PinyinSearch` 类负责，使用 `pinyin4j 2.5.1`（Jar-in-Jar 内置）：

- **大小写**：所有拼音小写
- **声调**：去除声调标记
- **ü**：写作 `v`（如「女」→ `nv`）
- **多音字**：取第一个读音（pinyin4j 的默认行为）
- **非中文字符**：英文字母和数字保留并转小写，标点和空格跳过
- **缓存**：`ConcurrentHashMap` 缓存，已转换过的文本不重复计算

**示例转换：**

| 输入文本 | 全拼 | 首字母 |
|---------|------|--------|
| `熔融铁` | `rongtie` | `rt` |
| `熔融 铜` | `rongtie`（中间空格跳过） | `rt` |
| `青铜` | `qingtong` | `qt` |
| `Molten Iron` | `molteniron`（字母保留） | `mi` |
| `Nickel 1` | `nickel1` | `n1` |

#### 搜索过滤流程

`SearchHelper.filterFluids(list, keyword)` 的执行流程：

1. 关键词 `trim()` + `toLowerCase()`
2. 若关键词为空 → 返回完整列表
3. 对每个流体，依次尝试 4 种匹配方式：
   - 显示名（去除 `Molten `/`熔融` 前缀，小写）包含 keyword
   - 注册路径（小写）包含 keyword
   - 拼音全拼包含 keyword
   - 拼音首字母包含 keyword
4. 任意一种匹配 → 加入结果列表
5. 返回结果列表

> 💡 因为 4 种方式是 OR 关系，输入 `t` 会匹配所有拼音首字母为 `t` 的流体，结果可能很多；输入 `tong` 则只匹配「铜」「同」等具体读音的流体。

#### 适用范围

拼音搜索在以下场景下都生效：

| 场景 | 是否生效 |
|------|---------|
| 冶炼炉 Tab 搜索框 | ✅ |
| 材料 Tab 搜索框 | ✅ |
| 合金 Tab 搜索框（材料列表阶段） | ✅ |
| 合金 Tab 结果过滤 | ❌（结果是配方卡片，无文本搜索） |
| 流体详情页搜索框 | ❌（按物品/部件名匹配，非拼音） |

#### Lite 版本的影响

精简版（`-lite`）：

- 移除 `pinyin4j` 依赖（节省约 305 KB）
- `PinyinSearch` 类仍存在，但对中文返回空字符串
- 4 种匹配方式中前 2 种（显示名、注册名）仍然生效
- 后 2 种（拼音全拼、首字母）始终返回 false

因此精简版用户仍可用显示名（如「铜」）或注册名（如 `copper`）搜索，只是无法用 `tong` 或 `t` 搜索。

---

#

---

## English

## e-pinyin-search

## Pinyin Search

Pinyin search lets you match Chinese fluid names by **full pinyin** or **pinyin initials**. Typing `tong` or `t` will both match "Copper / 铜 / 熔融铜".

> ⚠️ **Full build only**: The Lite build (`-lite`) does not bundle `pinyin4j`; pinyin search is unavailable. Use the Full JAR file. See [Installation](Installation#e-installation).

#### Matching Strategies

| Match type | Example | Targets |
|-----------|---------|---------|
| Display name contains | `铜` | Any fluid whose name contains "铜" |
| Registry name contains | `copper` | Any fluid whose registry path contains "copper" |
| Full pinyin contains | `tong` | The concatenated pinyin of all name characters contains "tong" |
| Pinyin initials contains | `t` | The concatenated first letters of each character's pinyin contains "t" |
| Initials combination | `rt` | "熔融铁" → pinyin `rong tie` → initials `rt` |

All four strategies use an **OR relationship** — any one passing is enough to show the fluid.

#### Pinyin Conversion Rules

Implemented by `top.leipishu.tinkerssearch.utils.pinyin.PinyinSearch`, using `pinyin4j 2.5.1` (bundled via Jar-in-Jar):

- **Case**: all pinyin lowercase
- **Tone marks**: stripped
- **ü**: written as `v` (so "女" → `nv`)
- **Polyphonic characters**: takes the first reading (pinyin4j's default)
- **Non-Chinese characters**: ASCII letters and digits preserved and lowercased; punctuation and spaces skipped
- **Cache**: `ConcurrentHashMap` — already-converted text is not re-computed

**Sample conversions:**

| Input text | Full pinyin | Initials |
|-----------|-------------|----------|
| `熔融铁` | `rongtie` | `rt` |
| `熔融 铜` | `rongtie` (middle space skipped) | `rt` |
| `青铜` | `qingtong` | `qt` |
| `Molten Iron` | `molteniron` (letters preserved) | `mi` |
| `Nickel 1` | `nickel1` | `n1` |

#### Filter Flow

`SearchHelper.filterFluids(list, keyword)`:

1. Trim the keyword, lowercase it
2. If empty → return the full list
3. For each fluid, try four match strategies:
   - Display name (with `Molten `/`熔融` stripped, lowercased) contains the keyword
   - Registry path (lowercased) contains the keyword
   - Full pinyin contains the keyword
   - Pinyin initials contain the keyword
4. Any match → add to result list
5. Return the result list

> 💡 Because the four strategies are OR'd, typing `t` will match every fluid whose initials start with `t` (often a long list); typing `tong` will only match fluids containing characters pronounced `tong` (like 铜 / 同).

#### Applicable Scope

Pinyin matching applies to:

| Context | Effective? |
|---------|-----------|
| Smeltery Tab search box | ✅ |
| Materials Tab search box | ✅ |
| Alloy Tab search box (materials list stage) | ✅ |
| Alloy Tab results filter | ❌ (results are recipe cards, no text search) |
| Fluid Detail Screen search box | ❌ (matches by item/part name, not pinyin) |

#### Lite Build Impact

The Lite build (`-lite`):

- Removes the `pinyin4j` dependency (saves ~305 KB)
- `PinyinSearch` class still exists but returns empty strings for Chinese
- Of the four match strategies, the first two (display name, registry name) still work
- The latter two (full pinyin, initials) always return false

So Lite users can still search by display name (e.g. `铜`) or registry name (e.g. `copper`), just not by `tong` or `t`.

---
