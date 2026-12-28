# 构建首个 SDK 扩展

要通过命令读取工作区已保存的文件，可以从 TypeScript 示例 Inspect 开始。只有扩展需要自己的原生程序或专用资源编辑器时，才需要考虑独立的 Rust 开发环境。

## 构建 Inspect

准备[源码环境](../getstarted/run-from-source.md)，在 Ash 根目录进入 [Inspect 示例](https://github.com/chogng/ash/tree/main/examples/extensions/inspect)。示例通过相对路径依赖同一份源码里的 `sdk/typescript`，单独下载子目录会丢失类型声明。

```sh
cd examples/extensions/inspect
npm install --ignore-scripts
npm run build
```

检查 `dist/extension.js` 是否已生成。运行时由 Ash 提供 `@ash/sdk`。如果改用打包器，保留这个模块为外部依赖。

## 核对命令与授权

1. 在 `package.json` 中查找 `ash.example.inspect`，对照 `plugin.json` 的 `onCommand` 激活事件和 `dist/extension.js` 入口。标识和输出路径必须一致。
2. 在 Ash 打开包含示例的工作区，运行 **从工作区安装扩展**，选择示例目录。在 **管理本地扩展** 中核对代码来源、启用状态和目录读取权限。
3. 检查命令处理函数。调用方要传入已授权工作区内文件的本机路径。示例读取磁盘上的 UTF-8 文本，编辑器中尚未保存的修改不会出现在结果里。若命令缺少路径，先检查调用方传参。

修改后重新构建并安装。找不到命令时，依次核对安装版本、激活事件和命令名称。读取被拒绝时，检查目录权限和路径所属工作区，保留最小授权范围。

## 何时使用 Rust

需要自定义文件格式和原生程序时，可从 [Note 编辑器示例](https://github.com/chogng/ash/tree/main/sdk/examples/note) 开始。它为 `.note` 文件提供文本模型和简单编辑界面。[Rust 开发环境说明](https://github.com/chogng/ash/blob/main/sdk/docs/development.md)包含与源码版本匹配的导出、构建、检查和调试命令。开发宿主允许直接运行受信任的本机程序，调试包仍需经过正式发布流程。

只想给聊天增加一个交互面板时，可以先试[计数器示例](first-mod.md)。

[返回文档目录](../../)
