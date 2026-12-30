# 自定义颜色和动态背景

只想换聊天背景时，在 Agent Window 输入 `/theme`。要修改编辑器和侧栏颜色，使用桌面主题编辑器。终端里的 Ash Code 有独立的主题设置。

## 给项目换背景

在 Chat 或 Code 输入 `/theme` 并按 Enter 打开选择器。用左右方向键预览，Home/End 定位首尾，滚动或使用分页箭头浏览更多主题；选好应用范围后按 Enter 或空格保存，Esc 取消。预览图片加载失败时仍保留原背景，可以再试其他主题。输入命令后按空格可以查看当前语言下的可用主题名。选择已安装的主题无需模型。

| 输入 | 效果 |
| --- | --- |
| `/theme 珊瑚浅海` | 设置全局背景 |
| `/theme 海风来信 chat` | 只设置 Chat |
| `/theme "月下流云" --project "产品设计" --mode code` | 只设置指定项目的 Code 模式 |
| `/theme 海风来信 --coverage window` | 背景覆盖整个窗口 |
| `/theme inherit code` | 清除 Code 模式的覆盖，恢复继承 |
| `/theme off` | 关闭全局背景，范围更具体的设置仍可生效 |

项目和模式同时匹配时优先级最高，其次是整个项目、当前模式、全局。项目名与 `chat`、`code` 或 `global` 重名时加 `@`，例如 `@Chat`。`--coverage` 支持 `content`、`window` 和 `default`，分别表示主内容区、整个窗口和跟随主题。

也可以让 Agent 创建主题，例如“做一个深蓝背景、低亮度粒子的主题”。生成卡片时不会改变外观。选择 **预览** 临时查看，**添加到主题** 只收藏，**更换** 会保存并应用。包含多个场景的卡片可选择 **Add all to themes** 一次收藏整套，不会立即应用。在选择器里右键自制主题可重命名或删除。删除后，原聊天卡片仍可用于重新应用。

支持自定义场景前景色与背景色。两种颜色共同决定场景中的文字、侧栏、输入框、边框和半透明交互状态；场景配色可与窗口的普通明暗主题不同。给 Agent 描述主题时可明确指定一对不透明的十六进制颜色，旧配方和跟随窗口主题的场景仍可用。自定义配色覆盖优先，高对比度仍受尊重。预览时检查文字与输入区的对比度；颜色与预期不符时先核对显式主题覆盖。作者可参考[配色规则](https://github.com/chogng/ash/blob/381b0a5aecc53c7a289ae2cb500370e6f7f72f3e/docs/design-tokens.md)。

## 修改桌面主题

在命令面板打开 **主题编辑器**。按颜色 ID 或说明查找项目，调整颜色和透明度。重置会去掉这项覆盖。编辑 JSON 期间若语法有误，预览保留上一次有效的结果。只读主题先另存一份，再从颜色主题选择器核对正在使用的主题。

也可以在当前个人资料的 `themes` 目录中创建 `aurora.json`。文件名决定用户主题的身份，`name` 是显示名。

```json
{
  "$schema": "vscode://schemas/color-theme",
  "name": "Aurora",
  "type": "dark",
  "colors": {
    "editor.background": "#0b1020",
    "editor.foreground": "#dbe7ff",
    "sideBar.background": "#10172a",
    "panel.background": "#10172a",
    "toolbar.hoverBackground": "#ffffff33"
  },
  "tokenColors": [
    { "scope": "comment", "settings": { "foreground": "#8899aa", "fontStyle": "italic" } }
  ]
}
```

`type` 可用 `dark`、`light`、`hcDark` 或 `hcLight`。没有指定的颜色沿用主题类型的默认值。颜色值使用十六进制。外部修改会触发重新加载，保存冲突时应先比较磁盘内容。

## 只改少数颜色

把需要的字段合并到[设置 JSON](../configure/settings.md)，保留原有设置。下面的示例修改选区、注释和只读变量。方括号中的颜色只在匹配的主题下生效。

```json
{
  "workbench.colorCustomizations": {
    "editor.selectionBackground": "#264f78",
    "[Ash Light]": { "editor.selectionBackground": "#add6ff" }
  },
  "editor.tokenColorCustomizations": {
    "comments": { "foreground": "#8899aa", "fontStyle": "italic" }
  },
  "editor.semanticTokenColorCustomizations": {
    "enabled": true,
    "rules": { "variable.readonly": { "bold": false } }
  }
}
```

如果颜色与预览不同，检查设置里更具体的主题覆盖。启用 `window.autoDetectColorScheme` 或 `window.autoDetectHighContrast` 时，也要检查当前系统外观对应的首选主题。

## 更换终端主题

Ash Code 在当前个人资料的 `config.toml` 中读取 `[tui]` 下的 `theme`，例如 `theme = "graphite"`。保留表中已有的其他配置。自定义终端主题保存在 `code/themes` 中，文件格式与桌面主题不同。

[返回文档目录](../../)
