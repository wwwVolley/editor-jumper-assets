# Editor Jumper 使用说明

Editor Jumper 是一个 DevEco Studio / IntelliJ 平台插件：在编辑器里右键（或按快捷键），就能把**当前文件、光标所在行列和项目目录**交给外部工具打开，支持 Cursor、VS Code、TRAE、CodeBuddy、Lingma IDE、Qoder IDE、Comate AI IDE、Codex、Claude、Android Studio、Sublime Text、Zed，以及任意自定义应用。

> English version: [EDITOR-JUMPER-USAGE-EN.md](EDITOR-JUMPER-USAGE-EN.md)

## 1. 安装

- 兼容 IntelliJ Platform build **231 – 262**（Android Studio、DevEco Studio、IntelliJ IDEA 等对应版本的 IDE 均可）。
- 打开 `Settings > Plugins`，点击右上角齿轮图标 → **Install Plugin from Disk...**，选择 `editor-jumper-1.0.5.zip`，重启 IDE。
- 首次使用前不需要额外配置：插件会自动在 `PATH` 和常见安装位置里查找各工具的启动程序。

## 2. 快速开始

### 2.1 从右键菜单跳转

1. 在 IDE 编辑器中打开任意文件，把光标放到需要跳转的行列位置。
2. 在编辑区右键，点击菜单最上方的 **「跳转到：<当前默认工具>」**。没有选中文字时定位到光标，选中文字时定位到选区起点。
3. 目标工具会打开该文件并定位到对应行、列。

### 2.2 使用快捷键

默认快捷键：

| 平台 | 快捷键 |
| --- | --- |
| Windows / Linux | `Ctrl + Shift + Alt + J` |
| macOS | `Cmd + Shift + Option + J` |

可在 `Settings > Keymap` 中搜索 `Editor Jumper` 修改。

### 2.3 切换默认跳转目标

- **状态栏**：点击 IDE 底部状态栏的 `editerJumper：<工具名>`，在弹出的列表里选一个工具，立即成为默认目标。
- **设置页**：在 `Settings > Tools > Editor Jumper` 中选中某个工具，勾选 **「固定为默认跳转目标」**。

默认目标是 Cursor。只有已启用的工具才会出现在选择列表里。

## 3. 支持的软件与默认参数

| 工具 | 默认 CLI | 默认参数模板 |
| --- | --- | --- |
| Cursor | `cursor` | `--goto "{file}:{line}:{column}" "{project}"` |
| VS Code | `code` | `--goto "{file}:{line}:{column}" "{project}"` |
| TRAE | `trae` | `--reuse-window --goto "{file}:{line}:{column}" "{project}"` |
| CodeBuddy | `buddy` | `--reuse-window --goto "{file}:{line}:{column}" "{project}"` |
| Lingma IDE | `lingma` | `--reuse-window --goto "{file}:{line}:{column}" "{project}"` |
| Qoder IDE | `qoder` | `--reuse-window --goto "{file}:{line}:{column}" "{project}"` |
| Comate AI IDE | `comate` | `--reuse-window --goto "{file}:{line}:{column}" "{project}"` |
| Codex | `codex` | `"{project}"` |
| Claude | `claude` | `"{project}"` |
| Android Studio | `studio` | `--line {line} --column {column} "{file}"` |
| Sublime Text | `subl` | `"{file}:{line}:{column}"` |
| Zed | `zed` | `"{file}:{line}:{column}"` |
| 自定义应用 / Custom | （空，需手动选择） | `"{file}:{line}:{column}"` |

Codex 和 Claude 默认把项目目录传给 CLI（打开项目），可按需修改参数模板。

### 3.1 参数模板占位符

| 占位符 | 含义 |
| --- | --- |
| `{file}` | 当前文件绝对路径 |
| `{project}` | 当前项目根目录（无项目时为空） |
| `{line}` | 光标所在行号（从 1 开始） |
| `{column}` | 光标所在列号（从 1 开始） |
| `{selection}` | 当前选中的文本（无选区时为空） |

## 4. 设置说明

打开 `Settings > Tools > Editor Jumper`，顶部下拉框选择要配置的工具：

| 配置项 | 说明 |
| --- | --- |
| **外置软件 / External tool** | 选择要配置的工具。 |
| **显示名称 / Display name** | 仅「自定义应用」可编辑，用于菜单和状态栏显示。 |
| **CLI 可执行文件** | 可填命令名（如 `code`）、完整路径、或 `.exe` / `.cmd` 路径。 |
| **浏览…** | 打开文件选择器，手动选择应用、安装目录或快捷方式（见第 6 节）。 |
| **恢复自动** | 把可执行文件恢复为默认命令，让插件重新自动查找。 |
| **参数模板** | 传给该工具的启动参数，支持上表占位符。 |
| **状态行** | 显示解析结果：`已找到：<实际路径>`、`未找到：…`、`路径已失效：<旧路径>`。 |
| **启用此工具** | 关闭后该工具不出现在选择列表里。 |
| **固定为默认跳转目标** | 勾选后，右键跳转与快捷键都使用该工具。 |
| **语言 / Language** | 切换插件界面文案（中文 / English）。 |

注意：点击 **浏览…** 选中的路径会**立即写入配置**，即使随后点击 Cancel 也不会丢失；其余修改（参数、启用状态、语言等）在点击 Apply / OK 后生效。「自定义应用」选定可执行文件后会自动启用。

## 5. 自动查找

插件按以下顺序解析启动程序：

1. **PATH**：在系统 `PATH` 中查找该工具的 CLI。Windows 上按 `PATHEXT` 依次尝试 `name`、`name.exe`、`name.cmd`、`name.bat`，所以只有 `code.cmd` 的安装也能命中。
2. **常见安装路径**：
   - macOS：自动尝试应用打包路径，例如 `/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code`、`/Applications/Cursor.app/...`，覆盖 Finder 启动 IDE 时 PATH 不含终端 CLI 的情况。
   - Windows：从 `LOCALAPPDATA`、`APPDATA`、`ProgramFiles`、`ProgramFiles(x86)` 推导默认安装位置，安装在非系统盘时依靠 PATH 定位。
3. **启动脚本归一化**：如果命中 `<安装目录>\bin\code`（Unix 脚本）或 `code.cmd`（批处理），会继续向上查找安装目录里的真实程序（如 `Code.exe`、`Cursor.exe`），适用于 `<安装目录>\bin\` 和 `<安装目录>\resources\app\bin\` 两种布局及任意盘符。
4. **批处理兜底**：如果最终只剩 `.cmd` / `.bat`（例如 npm 安装的 Codex / Claude），会通过 `cmd.exe /c` 启动；真实 `.exe` 直接启动，不会弹出命令行窗口。

## 6. 自动查不到时：手动选择应用

每个工具都可以手动指定程序。两个入口：

- `Settings > Tools > Editor Jumper` → 该工具行右侧 **浏览…**
- 跳转失败通知里的 **手动选择应用…** 按钮（选完立即保存并重试本次跳转）

可以选的内容：

| 你选择的内容 | 实际保存的结果 |
| --- | --- |
| `D:\Microsoft VS Code\Code.exe`（`.exe` / `.cmd` / `.bat`） | 直接使用该程序 |
| `D:\Sublime Text`（安装目录） | 自动查找目录里的主程序，如 `D:\Sublime Text\sublime_text.exe`；也会检查 `bin\`，如 `D:\androidstudio` → `D:\androidstudio\bin\studio64.exe` |
| `D:\cursor` 等安装根目录 | 自动找到 `D:\cursor\Cursor.exe` |
| 桌面 / 开始菜单的 `.lnk` 快捷方式 | 解析快捷方式指向的真实程序，如 `Sublime Text.lnk` → `D:\Sublime Text\sublime_text.exe` |
| 带引号的路径 `"D:\...\Code.exe"` | 去掉引号并统一分隔符 |
| macOS 的 `.app`（如 `Visual Studio Code.app`） | 映射到 bundle 内的 CLI；未知应用取 `Contents/MacOS` 下的主程序 |
| `bin\code` 这类启动脚本 | 换成同目录下的真实 `.exe` |

以下情况会被拒绝并给出原因：

- 卸载器、崩溃处理、隧道等辅助程序（如 `unins000.exe`、`crashpad_handler.exe`）
- 不存在或已删除的文件
- 无法解析的快捷方式、循环指向的快捷方式
- 文件夹里找不到任何可启动程序
- 没有执行权限的 macOS 文件

**恢复自动**：手动指定后如果换了安装位置或升级了软件，点「恢复自动」即可回到自动查找。

## 7. 跳转失败时怎么办

跳转失败会弹出错误通知，内容包含：

1. 失败原因（如找不到程序、路径失效、进程启动报错）
2. 实际执行的完整命令
3. 两个快捷按钮：**手动选择应用…**（选完保存并立即重试本次跳转）和 **打开设置**（跳到对应设置页）

常见原因：

| 现象 | 处理 |
| --- | --- |
| 之前出现 `CreateProcess error=193, %1 不是有效的 Win32 应用程序` | 1.0.5 已修复：`bin\code` / `code.cmd` 会解析成真实 `.exe`。确认插件已升级到 1.0.5。 |
| 设置页提示「未找到」 | 点 **浏览…** 选择 `.exe`、安装目录或快捷方式；也可以直接在输入框填写完整路径。 |
| 设置页提示「路径已失效」 | 应用被移动或卸载，重新点 **浏览…** 选择新位置，或点 **恢复自动**。 |
| 提示「无法读取这个快捷方式指向的程序」 | 该 `.lnk` 可能是 UWP 应用、已损坏或指向网络位置，请改选安装目录里的 `.exe` 或安装文件夹。 |
| 在安装目录里看不到 `.exe` | Windows 资源管理器默认隐藏已知扩展名，`subl.exe` / `sublime_text.exe` 会显示成 `subl` / `sublime_text`。直接选整个安装文件夹也可以。 |
| macOS 从 Finder 启动 IDE 后找不到工具 | 点 **浏览…** 选择 `/Applications/xxx.app`，插件会自动映射到应用内置命令行。 |

## 8. 自定义应用

如果要跳转到列表之外的编辑器（例如 Windsurf、Neovim GUI）：

1. 打开 `Settings > Tools > Editor Jumper`，在顶部下拉框选择 **自定义应用 / Custom**。
2. 修改 **显示名称**（可选）。
3. 点 **浏览…** 选择该应用的可执行文件、安装目录或快捷方式；选中后会自动启用该槽位。
4. 按该应用的命令行格式填写 **参数模板**（可使用 `{file}`、`{line}`、`{column}`、`{project}`、`{selection}`），点击 Apply / OK。
5. 在状态栏或本页把它设为默认跳转目标即可使用。

未选择可执行文件时，自定义应用不会出现在右键菜单和选择列表里，不会产生必然失败的操作。

## 9. 命令行参数与配置保存

- 设置保存在 IDE 配置目录的 `options/editor-jumper.xml` 中，升级插件不会丢失已配置的命令、参数、启用状态、默认工具和语言。
- 插件不限制第三方工具版本；文件/行列定位效果取决于对应工具版本提供的命令行能力。

## 10. 从源码构建 / 调试

构建与本地调试方式见项目仓库 [README.md](https://github.com/wwwVolley/editor-jumper/blob/main/README.md)。

## 11. 发布记录

各版本变更见 [CHANGELOG.md](https://github.com/wwwVolley/editor-jumper/blob/main/CHANGELOG.md)。
