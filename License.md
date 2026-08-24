[中文](#中文) | [English](#english)

---

## 中文

## c-许可证

## 许可证

TinkersSearch 采用 **GNU Lesser General Public License v3.0 (LGPL-3.0)** 开源协议。

#### 协议要点

LGPL-3.0 是一种弱 copyleft 协议，主要规则：

| 行为 | 是否允许 |
|------|---------|
| 个人使用 | ✅ |
| 修改源码自用 | ✅ |
| 修改源码并公开发布 | ✅ 但必须开源您的修改 |
| 将 TinkersSearch 作为依赖集成到您的模组 | ✅ 您的模组可以选择任意许可证（不强制开源） |
| 将 TinkersSearch 代码直接复制到您的模组中 | ⚠️ 复制的代码部分需遵循 LGPL-3.0 |
| 闭源分发 TinkersSearch 修改版 | ❌ 禁止 |
| 商业使用 | ✅ 但需遵循 LGPL-3.0 条款 |

#### 第三方依赖

TinkersSearch 完整版包含以下第三方依赖（通过 Jar-in-Jar 内置）：

| 依赖 | 版本 | 许可证 |
|------|------|--------|
| **pinyin4j** | 2.5.1 | LGPL-2.1 |

- pinyin4j 采用 LGPL-2.1 许可证，与 TinkersSearch 的 LGPL-3.0 兼容
- 精简版（`-lite`）不含 pinyin4j

#### Tinkers' Construct 与本模组的关系

> ⚠️ **重要**：Tinker's Search 与 Tinkers' Construct 是两个**独立**的模组，请勿混淆。
>
> Tinkers' Construct 由 slimeknights 团队开发，采用 MIT 许可证。
>
> TinkersSearch 由 leipishu 开发，采用 LGPL-3.0 许可证，仅作为 Tinkers' Construct 的辅助扩展，未修改 Tinkers' Construct 的任何源码。

#### 完整协议文本

完整的 LGPL-3.0 协议文本请参见：
- 项目根目录的 [LICENSE.txt](https://github.com/leipishu/TinkersSearch/blob/master/LICENSE.txt)
- 或 [Free Software Foundation 官方页面](https://www.gnu.org/licenses/lgpl-3.0.html)

#### 致谢

TinkersSearch 的实现离不开以下项目：

- **Tinkers' Construct** — 提供冶炼炉 API、配方系统、材料系统
- **Mantle** — Tinkers' Construct 前置库
- **JEI (Just Enough Items)** — 提供配方查询 API
- **pinyin4j** — 提供汉字转拼音支持（仅完整版内置）
- **Forge** — 模组加载器与事件总线

以及所有反馈问题和提出建议的用户。

---

#

---

## English

## e-license

## License

TinkersSearch is licensed under the **GNU Lesser General Public License v3.0 (LGPL-3.0)**.

#### Key Points

LGPL-3.0 is a weak copyleft license. The main rules:

| Action | Allowed? |
|--------|----------|
| Personal use | ✅ |
| Modify source for personal use | ✅ |
| Modify source and publish publicly | ✅ but your modifications must be open-sourced |
| Use TinkersSearch as a dependency in your mod | ✅ your mod can use any license (not forced open) |
| Copy TinkersSearch code directly into your mod | ⚠️ the copied portion is subject to LGPL-3.0 |
| Closed-source distribution of modified TinkersSearch | ❌ prohibited |
| Commercial use | ✅ but subject to LGPL-3.0 terms |

#### Third-Party Dependencies

The TinkersSearch Full build bundles the following dependency via Jar-in-Jar:

| Dependency | Version | License |
|-----------|---------|---------|
| **pinyin4j** | 2.5.1 | LGPL-2.1 |

- pinyin4j is licensed under LGPL-2.1, compatible with TinkersSearch's LGPL-3.0
- The Lite build (`-lite`) does not include pinyin4j

#### Tinkers' Construct vs. This Mod

> ⚠️ **Important**: Tinker's Search and Tinkers' Construct are two **separate** mods. Please do not confuse them.
>
> Tinkers' Construct is developed by the slimeknights team under the MIT license.
>
> TinkersSearch is developed by leipishu under the LGPL-3.0 license. It is an auxiliary extension for Tinkers' Construct and does not modify any Tinkers' Construct source code.

#### Full License Text

The full LGPL-3.0 license text is available at:
- The project's [LICENSE.txt](https://github.com/leipishu/TinkersSearch/blob/master/LICENSE.txt)
- Or the [Free Software Foundation official page](https://www.gnu.org/licenses/lgpl-3.0.html)

#### Credits

TinkersSearch would not be possible without:

- **Tinkers' Construct** — Smeltery API, recipe system, material system
- **Mantle** — Tinkers' Construct dependency library
- **JEI (Just Enough Items)** — Recipe lookup API
- **pinyin4j** — Chinese pinyin conversion (bundled in Full build only)
- **Forge** — Mod loader and event bus

And all users who reported issues and suggested features.

---
