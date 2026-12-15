# Editor Jumper 中文说明（README）

Editor Jumper 是面向 DevEco Studio、IntelliJ IDEA、Android Studio 及其他 IntelliJ Platform IDE 的开发效率插件：在编辑器里右键（或按快捷键），把**当前文件、光标所在行列和项目目录**交给外部工具打开。

支持 Cursor、VS Code、TRAE / TRAE CN、CodeBuddy、Lingma IDE、Qoder IDE、Comate AI IDE、OpenAI Codex CLI、Claude CLI、Android Studio、Sublime Text、Zed，以及任意自定义应用。

## 主要特性

- 编辑器右键菜单顶部的「跳转到：<当前工具>」一键跳转，定位到光标所在行列。
- 状态栏显示并切换默认跳转目标；可在设置页固定默认工具。
- 默认快捷键：Windows / Linux `Ctrl+Shift+Alt+J`，macOS `Cmd+Shift+Option+J`，可在 `Settings > Keymap` 修改。
- Windows 与 macOS 双平台支持：自动探测 PATH、`PATHEXT`、Homebrew、用户目录与常见安装位置；自动查不到时可手动选择 `.exe` / `.cmd` / `.lnk` 快捷方式 / 安装目录 / macOS `.app`。
- 参数模板支持 `{file}`、`{project}`、`{line}`、`{column}`、`{selection}`；工具已经运行并打开项目时尽量复用现有窗口。
- 设置页（`Settings > Tools > Editor Jumper`）可配置每个工具的 CLI、参数模板、启用状态、默认目标与界面语言（中文 / English）。

## 文档

- **全部文档入口**：[文档中心](README.md)
- **完整使用说明（中文）**：[EDITOR-JUMPER-USAGE-ZH.md](EDITOR-JUMPER-USAGE-ZH.md)
- **Usage guide (English)**：[EDITOR-JUMPER-USAGE-EN.md](EDITOR-JUMPER-USAGE-EN.md)
- **从源码构建 / 调试**：[插件仓库 README](https://github.com/wwwVolley/editor-jumper/blob/main/README.md)
- **版本变更**：[CHANGELOG](https://github.com/wwwVolley/editor-jumper/blob/main/CHANGELOG.md)
- **许可协议**：[EDITOR-JUMPER-LICENSE.md](EDITOR-JUMPER-LICENSE.md)
