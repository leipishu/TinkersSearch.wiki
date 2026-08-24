[中文](#中文) | [English](#english)

---

### 故障排除 {#c-故障排除}

#### 面板打不开

| 问题 | 解决方案 |
|------|----------|
| F 键无效 | 检查 选项 → 控制 中的按键绑定 |
| 面板不可见 | 确保您在冶炼炉 GUI 中 |
| 面板卡在动画 | 退出并重新进入冶炼炉 GUI |

#### 合金模式问题

| 问题 | 解决方案 |
|------|----------|
| 未找到配方 | 检查该材料是否参与任何合金配方 |
| 温度显示 0°C | 确保冶炼炉有燃料并已加热 |
| 流体显示不正确 | 点击面板上的刷新按钮 |

#### 渲染问题

| 问题 | 解决方案 |
|------|----------|
| 面板遮挡 JEI | JEI 会自动调整边界 |
| 面板始终置顶 | 这是设计行为，便于操作 |
| OpenGL 错误 | 更新显卡驱动或关闭高级 OpenGL 设置 |

#### 日志

如遇问题，请检查日志：
```
.minecraft/logs/latest.log
```

查找以 `Tinker's Search:` 开头的条目，这些是模组特定的日志信息。

---

---

### Troubleshooting {#e-troubleshooting}

#### Panel Not Opening

| Issue | Solution |
|-------|----------|
| F key not working | Check keybinding in Options → Controls |
| Panel not visible | Make sure you're in the Smeltery GUI |
| Panel stuck animating | Exit and re-enter the Smeltery GUI |

#### Alloy Mode Issues

| Issue | Solution |
|-------|----------|
| No recipes found | Check if the material is used in any alloy recipes |
| Temperature showing 0°C | Make sure the smeltery has fuel and is heated |
| Fluids not showing correctly | Click the refresh button on the panel |

#### Rendering Issues

| Issue | Solution |
|-------|----------|
| Panel overlapping JEI | JEI should auto-adjust its boundary |
| Panel rendering on top of everything | This is intended behavior for usability |
| OpenGL errors | Update graphics drivers or disable advanced OpenGL settings |

#### Logs

If you encounter issues, check the logs:
```
.minecraft/logs/latest.log
```

Look for entries starting with `Tinker's Search:` for mod-specific messages.

---
