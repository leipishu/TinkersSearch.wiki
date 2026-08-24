[中文](#中文) | [English](#english)

---

## 中文

## c-故障排除

## 故障排除

#### 面板打不开

| 问题 | 解决方案 |
|------|----------|
| 按 `F` 键无反应 | 检查 `选项 → 控制 → 按键绑定 → Tinker's Search` 是否被改键 |
| 面板不可见 | 确保您在冶炼炉 GUI 中；面板仅在 SmelteryScreen 类界面打开时显示 |
| 面板卡在动画中 | 退出并重新进入冶炼炉 GUI；动画最长 350ms 应自动结束 |
| Tab 按钮找不到 | 面板收起时 Tab 按钮在屏幕左侧 x=0；展开时在面板右边缘 |
| 鼠标点击穿透到冶炼炉 | 这是预期行为——点击面板外的区域会穿透到下层 |

#### Tab 与材料

| 问题 | 解决方案 |
|------|----------|
| 点击 Tab 无反应 | 重启游戏；确认您在冶炼炉 GUI 内（非冶炼炉界面无 Tab） |
| 切换 Tab 后滚动位置错乱 | 这是预期行为——切换 Tab 会重置滚动；详情页打开/关闭则不会重置 |
| 材料 Tab 显示空列表 | 点击 `↻刷新` 按钮强制重载合金配方数据 |
| 材料 Tab 中部分卡片显示 `N/A` | 该流体不在冶炼炉中——属正常状态 |

#### 拼音搜索

| 问题 | 解决方案 |
|------|----------|
| 输入 `tong` 找不到「铜」 | 您可能在使用精简版（`-lite`）。请下载完整版 JAR，或用显示名「铜」/ 注册名 `copper` 搜索 |
| 输入拼音后无任何结果 | 检查日志 `Tinker's Search mod initialized!` 是否正常加载；若 pinyin4j 加载失败，会回退到普通文本匹配 |
| 多音字匹配错误 | pinyin4j 默认取第一个读音，属已知限制 |

#### 合金模式

| 问题 | 解决方案 |
|------|----------|
| 在合金 Tab 中无结果 | 确认材料名拼写；该材料必须参与某个合金配方；可尝试 `↻刷新` |
| 温度显示 0°C | 确保冶炼炉有燃料并已加热；尝试 `↻刷新` 强制重新读取温度 |
| 流体显示数量不正确 | 等待 1 秒让数据更新；点击 `↻刷新` 强制重载 |
| 合金链只显示一层 | 该配方的输出不参与任何其他合金配方；属正常情况 |
| 选中材料后无法取消 | 点击顶部 `← 返回材料列表`；或切换到其他 Tab |

#### 流体详情页

| 问题 | 解决方案 |
|------|----------|
| 右键卡片无反应 | 确认右键的是**卡片主体**（不是图标）；图标右键触发 JEI |
| 详情页打开后游戏卡顿 | 第一次加载需要扫描所有配方，正常现象；后续会用缓存 |
| 详情页中部件卡片空白 | 该流体不能制作工具部件，会显示「此流体不能制作工具部件」 |
| 详情页关闭后回到错误 Tab | 这是 bug——请提交日志到 GitHub Issues |
| 详情页字体乱码 | 检查游戏语言设置；模组仅内置中英文支持 |

#### JEI 集成

| 问题 | 解决方案 |
|------|----------|
| 点击图标 JEI 不显示 | 确认 JEI 已安装且 ≥9；点击的是流体图标（不是卡片主体） |
| A 键无法添加书签 | 仅 1.18.2 支持；1.19.2 / 1.20.1 暂未支持；鼠标必须悬停在图标上 |
| JEI 物品栏与面板重叠 | 应自动避让；若重叠，点击 `↻刷新` 触发 JEI 排除区域刷新 |
| JEI 配方窗口显示错误流体 | 反射调用失败已回退到模拟按键，可能命中错误的 JEI 上下文；尝试关闭并重新打开面板 |

#### 收藏功能

| 问题 | 解决方案 |
|------|----------|
| 收藏不保存 | 检查 `.minecraft/config/` 目录写入权限；手动检查 `tinkerssearch_favorites.json` 是否为有效 JSON |
| 收藏文件损坏 | 删除该文件，模组会自动重建空收藏列表 |
| 收藏显示但卡片无图标 | 该流体的 registry ID 在当前游戏版本中不存在（如跨版本复制文件） |

#### 渲染问题

| 问题 | 解决方案 |
|------|----------|
| 面板遮挡 JEI | 应自动避让；点击 `↻刷新` 触发 JEI 排除区域刷新 |
| 面板始终置顶 | 这是设计行为，便于操作；通过 z=500 层渲染保证 |
| OpenGL 错误 | 更新显卡驱动；关闭高级 OpenGL 设置；尝试关闭其他渲染相关模组 |
| 面板闪烁 | 可能与 Optifine 等渲染优化模组冲突；尝试关闭此类模组 |
| 卡片图标显示为黑白方块 | 资源包加载顺序问题；尝试切换资源包或重启游戏 |

#### 性能问题

| 问题 | 解决方案 |
|------|----------|
| 打开冶炼炉 GUI 后 FPS 下降 | 检查是否同时打开了过多 JEI 子窗口；可关闭 JEI 后重试 |
| 搜索响应慢 | 完整版的拼音搜索需要 `pinyin4j` 计算；首次搜索会缓存，后续很快 |
| 频繁的 `↻刷新` 卡顿 | 反射操作较重；正常使用无需频繁刷新 |

#### 日志诊断

如遇问题，请检查日志：
```
.minecraft/logs/latest.log
```

搜索以下前缀字符串：

| 前缀 | 含义 |
|------|------|
| `Tinker's Search mod initialized!` | 模组加载成功 |
| `Tinker's Search: JEI available: true/false` | JEI 检测结果 |
| `Tinker's Search: Panel created!` | 面板对象创建成功 |
| `Tinker's Search: SmelteryScreen detected!` | 检测到冶炼炉界面 |
| `Tinker's Search: Found via '...'` | 反射找到 BlockEntity 的字段名 |
| `Tinker's Search: Could not find smeltery BlockEntity` | 反射失败——可能是冶炼炉模组字段名变更 |
| `Tinker's Search: Panel added to renderables list` | 面板已注册到当前 Screen |
| `Tinker's Search: Panel closed due to smeltery screen closing` | 冶炼炉关闭，面板自动收起 |
| `Tinker's Search: Toggling panel!` | 面板切换触发 |
| `[Tinker's Search] Recipes updated, all caches invalidated` | 配方重载，所有缓存已清除 |

提交 Issue 时请附上完整日志（或上述前缀的相关行）以及：
- Minecraft 版本
- Forge 版本
- 匠魂版本
- JEI 版本（如已安装）
- TinkersSearch 版本（完整版 / 精简版）

---

#

---

## English

## e-troubleshooting

## Troubleshooting

#### Panel Not Opening

| Issue | Solution |
|-------|----------|
| `F` key does nothing | Check `Options → Controls → Keybindings → Tinker's Search` |
| Panel not visible | Make sure you're in a Smeltery GUI; panel only shows on `SmelteryScreen` class screens |
| Panel stuck in animation | Exit and re-enter the Smeltery GUI; animation max 350ms should auto-end |
| Can't find the Tab button | When collapsed, the button is at screen x=0; when expanded, at the panel's right edge |
| Mouse clicks pass through to the smeltery | This is intended — clicks outside the panel reach the layer below |

#### Tabs & Materials

| Issue | Solution |
|-------|----------|
| Tab click no response | Restart the game; confirm you're in the Smeltery GUI (no tabs outside it) |
| Tab switch leaves scroll position wrong | This is intended — switching tabs resets scroll; opening/closing detail screen does not |
| Materials tab shows empty list | Click `↻Refresh` to force-reload alloy recipe data |
| Some cards show `N/A` on Materials tab | That fluid isn't in your smeltery — normal state |

#### Pinyin Search

| Issue | Solution |
|-------|----------|
| Typing `tong` doesn't find "Copper" | You may be on the Lite build (`-lite`). Download the Full JAR, or search by display name "Copper / 铜" / registry `copper` |
| No results after typing pinyin | Check the log for `Tinker's Search mod initialized!`; if pinyin4j fails to load, the mod falls back to plain text matching |
| Polyphonic characters match incorrectly | pinyin4j takes the first reading by default — known limitation |

#### Alloy Mode

| Issue | Solution |
|-------|----------|
| No results on the Alloy tab | Confirm the material name; the material must participate in some alloy recipe; try `↻Refresh` |
| Temperature shows 0°C | Ensure the smeltery has fuel and is heated; try `↻Refresh` to force temperature re-read |
| Fluid amounts look wrong | Wait 1 second for data update; click `↻Refresh` to force reload |
| Alloy chain only shows one level | The recipe's output doesn't participate in any other alloy recipe — normal |
| Can't deselect a material after selecting | Click `← Back to materials` at the top; or switch to another tab |

#### Fluid Detail Screen

| Issue | Solution |
|-------|----------|
| Right-click card does nothing | Confirm you right-clicked the **card body** (not the icon); icon right-click triggers JEI |
| Game stutters when opening the detail screen | First-time loading scans all recipes — normal; subsequent opens are cached |
| Part cards in the detail screen are blank | That fluid cannot craft tool parts — shows "This fluid cannot craft tool parts" |
| Closing the detail screen returns to the wrong tab | This is a bug — please file a GitHub Issue with the log |
| Detail screen shows garbled text | Check the game language setting; the mod only ships Chinese and English |

#### JEI Integration

| Issue | Solution |
|-------|----------|
| Icon click doesn't open JEI | Confirm JEI is installed and ≥9; confirm you clicked the fluid icon (not the card body) |
| A key doesn't add bookmarks | Only supported on 1.18.2; 1.19.2 / 1.20.1 not yet supported; cursor must be over the icon |
| JEI item list overlaps the panel | Should auto-avoid; if overlapping, click `↻Refresh` to trigger JEI exclusion-area refresh |
| JEI recipe window shows the wrong fluid | Reflection failed and fell back to synthetic keypress, which may have hit the wrong JEI context; try closing and reopening the panel |

#### Favorites

| Issue | Solution |
|-------|----------|
| Favorites don't save | Check write permissions on `.minecraft/config/`; manually verify `tinkerssearch_favorites.json` is valid JSON |
| Favorites file corrupted | Delete the file; the mod rebuilds an empty favorites list automatically |
| Favorite shows but card has no icon | That fluid's registry ID doesn't exist in your current game version (e.g. cross-version file copy) |

#### Rendering

| Issue | Solution |
|-------|----------|
| Panel overlaps JEI | Should auto-avoid; click `↻Refresh` to refresh JEI exclusion areas |
| Panel always on top | This is intended for usability — rendered at z=500 |
| OpenGL errors | Update graphics drivers; disable advanced OpenGL settings; try disabling other rendering mods |
| Panel flickers | May conflict with Optifine or similar rendering-optimization mods; try disabling them |
| Card icons render as black-and-white squares | Resource-pack load order issue; try switching resource packs or restarting the game |

#### Performance

| Issue | Solution |
|-------|----------|
| FPS drops after opening Smeltery GUI | Check if too many JEI sub-windows are open; try disabling JEI and retry |
| Search responds slowly | Full-build pinyin search needs pinyin4j computation; first search caches, subsequent ones are fast |
| Frequent `↻Refresh` causes stutter | Reflection is heavy; normal use shouldn't require frequent refresh |

#### Log Diagnosis

If you encounter issues, check the log:
```
.minecraft/logs/latest.log
```

Search for these prefixes:

| Prefix | Meaning |
|--------|---------|
| `Tinker's Search mod initialized!` | Mod loaded successfully |
| `Tinker's Search: JEI available: true/false` | JEI detection result |
| `Tinker's Search: Panel created!` | Panel object created |
| `Tinker's Search: SmelteryScreen detected!` | Smeltery screen detected |
| `Tinker's Search: Found via '...'` | Reflection found the BlockEntity via that field name |
| `Tinker's Search: Could not find smeltery BlockEntity` | Reflection failed — Tinkers' field names may have changed |
| `Tinker's Search: Panel added to renderables list` | Panel added to the current screen |
| `Tinker's Search: Panel closed due to smeltery screen closing` | Smeltery closed; panel auto-collapsed |
| `Tinker's Search: Toggling panel!` | Panel toggle triggered |
| `[Tinker's Search] Recipes updated, all caches invalidated` | Recipes reloaded; all caches cleared |

When filing an Issue, please attach the full log (or the relevant prefixed lines) plus:
- Minecraft version
- Forge version
- Tinkers' Construct version
- JEI version (if installed)
- TinkersSearch version (Full / Lite)

---
