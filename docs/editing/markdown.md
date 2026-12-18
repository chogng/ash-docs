---
ContentId: 35ea49c9-2f95-4e5c-bba0-36f8c5be8c3a
DateApproved: 10/16/2026
SourceRevision: 299b1e9fdbe489471ea4b945130be5891cb642dd
MetaDescription: 在 Ash 的 Markdown 和聊天中书写数学公式，配置公式开关与宏，并了解扩展禁用、不可用或公式错误时的源码回退。
MetaSocialImage: ../../og.png
Keywords:
  - Ash
  - Markdown
  - 数学公式
  - LaTeX
---
# 在 Markdown 中书写数学公式

Ash 的 Markdown 预览、富文本编辑和聊天使用独立的 Markdown Math 扩展渲染数学公式。你可以在文档中保留 LaTeX 源码，同时查看排版结果。

## 书写公式

支持以下形式：

| 形式 | 写法 |
| --- | --- |
| 行内公式 | `$a^2 + b^2 = c^2$` 或 `\(a^2 + b^2 = c^2\)` |
| 块公式 | `$$...$$` 或 `\[...\]` |
| 数学代码块 | 使用完整闭合的 `math` 代码围栏 |

例如，在 Markdown 文件中输入：

````markdown
勾股定理：$a^2 + b^2 = c^2$。

$$
\int_0^1 x^2\,dx = \frac{1}{3}
$$

```math
E = mc^2
```
````

保存后在 Markdown 预览或富文本编辑器中检查结果。公式需要完整的起止符；普通代码片段中的文字不应被当作公式。

## 开关和自定义宏

在设置中搜索以下 ID，或通过[用户设置 JSON](/docs/configure/settings.md)编辑：

| 设置 | 用途 |
| --- | --- |
| `markdown.math.enabled` | 控制数学公式渲染，默认开启 |
| `markdown.math.macros` | 为公式配置自定义 LaTeX 宏 |

例如，将以下配置片段放入现有设置对象中：

```json
"markdown.math.enabled": true,
"markdown.math.macros": {
  "\\RR": "\\mathbb{R}"
}
```

随后可以在公式中使用 `\RR`。宏定义的作用范围限于一次文档渲染，不会把某篇文档中定义的宏带入另一篇文档。

## 扩展禁用或公式渲染失败

**Markdown Math** 与 Markdown 编辑和预览扩展分别启用。关闭 `markdown.math.enabled`，或禁用 Markdown Math 扩展后，公式会保留为源码；Ash 不会自动换用另一套 JavaScript 数学渲染器。

公式有语法错误、超出渲染限制，或数学能力不可用时，也会保留源码，并在适用位置显示诊断。先检查公式起止符、LaTeX 写法和宏；其他正确公式仍可正常显示。

连接后端的桌面和浏览器客户端使用同一数学能力。纯离线浏览器页面不自带另一套公式渲染服务，Notebook 公式集成和 LaTeX 源文件高亮也不属于这项 Markdown 能力。

## 下一步

- [编辑文件和检查语言能力](/docs/editing/editing-and-navigation.md)
- [查找和调整设置](/docs/configure/settings.md)
