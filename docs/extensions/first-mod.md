# 为聊天添加一个计数器

这个示例在输入框上方显示一个计数器。输入 `/slot-demo 5 --step 2` 后，点击一次就能把 5 改成 7。计数保存在内存中，无需模型请求或编译步骤。

## 安装示例

1. 准备支持本地扩展的 Ash 桌面开发环境，用独立的开发资料打开 [Ash 仓库](https://github.com/chogng/ash)。示例在 [examples/extensions/mod-slots](https://github.com/chogng/ash/tree/main/examples/extensions/mod-slots)。
2. 阅读该目录的三个文件。`plugin.json` 声明运行环境和 `dataChannel` 能力，`package.json` 声明 `counter` 和命令 `slot-demo`，`extension.js` 处理输入和点击。
3. 从命令面板执行 **从工作区安装扩展**，选择 `examples/extensions/mod-slots` 目录。打开 **管理本地扩展**，核对来源和 Node 执行权限。只对已检查并信任的代码授权和启用。

## 运行并检查参数

在 Agent Window 的聊天输入框输入 `/slot-demo 5 --step `，末尾保留一个空格。候选值为 1、2、5。输入 `tw` 可以找到 2。提交后面板应显示 5。点击 **Add 2** 后应显示 7，再点击 **Close** 或按 Esc 关闭。

改用 `/slot-demo 10 --step `，候选值会变成 1、5、10。这个差异来自 `choices.search` 读取了前一个参数。用户可以跳过补全直接输入，处理函数仍需要检查整数和步长。

## 给计数器换个位置

复制示例到开发目录，在副本的 `extension.js` 中找到 `show` 函数，只把 `slot: 'abovePrompt'` 改成 `slot: 'belowPrompt'`。保留 `id: 'count'` 和两个按钮。用修改后的目录重新安装并核对授权，再执行同一命令。

面板应出现在输入框下方。点击按钮时数字原地更新。直接修改源目录不会更新已经安装的副本。如果仍在上方，检查实际安装目录和版本。

## 验证退出

停用扩展后检查命令和面板均已消失，原聊天草稿仍在。需要了解各事件可以调用哪些操作时，参阅 [Mod 的 SDK 契约](https://github.com/chogng/ash/blob/main/sdk/typescript/README.md)。

[返回文档目录](../../)
