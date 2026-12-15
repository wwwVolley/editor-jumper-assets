# Editor Jumper Usage Guide

Editor Jumper is a DevEco Studio / IntelliJ Platform plugin. Right-click in the editor (or press the shortcut) to hand the **current file, caret line/column, and project folder** over to an external tool. It supports Cursor, VS Code, TRAE, CodeBuddy, Lingma IDE, Qoder IDE, Comate AI IDE, Codex, Claude, Android Studio, Sublime Text, Zed, plus any custom application you configure.

> 中文版：[EDITOR-JUMPER-USAGE-ZH.md](EDITOR-JUMPER-USAGE-ZH.md)

## 1. Installation

- Compatible with IntelliJ Platform builds **231 – 262** (Android Studio, DevEco Studio, IntelliJ IDEA, and other IntelliJ-based IDEs in that range).
- Open `Settings > Plugins`, click the gear icon → **Install Plugin from Disk...**, choose `editor-jumper-1.0.5.zip`, and restart the IDE.
- No extra setup is required on first use: the plugin looks for each tool's launcher on `PATH` and in common install locations.

## 2. Quick Start

### 2.1 Jump from the context menu

1. Open any file in the IDE editor and place the caret on the line/column you want to jump to.
2. Right-click in the editor and click **"Open in: <current default tool>"** at the very top of the menu. Without a selection the caret position is used; with a selection the selection start is used.
3. The target tool opens the file at that line and column.

### 2.2 Use the keyboard shortcut

| Platform | Shortcut |
| --- | --- |
| Windows / Linux | `Ctrl + Shift + Alt + J` |
| macOS | `Cmd + Shift + Option + J` |

Search for `Editor Jumper` under `Settings > Keymap` to remap it.

### 2.3 Change the default target

- **Status bar**: click `editerJumper: <tool name>` in the IDE status bar and pick a tool from the popup. It becomes the default immediately.
- **Settings page**: select a tool under `Settings > Tools > Editor Jumper` and tick **"Use as the default jump target"**.

The default target is Cursor. Only enabled tools are offered in the selection list.

## 3. Supported Tools and Default Arguments

| Tool | Default CLI | Default argument template |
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
| Custom | (empty, pick manually) | `"{file}:{line}:{column}"` |

Codex and Claude open the project folder by default; adjust the template if your CLI expects a file instead.

### 3.1 Template placeholders

| Placeholder | Meaning |
| --- | --- |
| `{file}` | Absolute path of the current file |
| `{project}` | Project root folder (empty when no project is open) |
| `{line}` | Caret line number (1-based) |
| `{column}` | Caret column number (1-based) |
| `{selection}` | Currently selected text (empty without a selection) |

## 4. Settings

Open `Settings > Tools > Editor Jumper` and pick a tool in the top dropdown:

| Control | Description |
| --- | --- |
| **External tool** | Choose which tool to configure. |
| **Display name** | Editable for the Custom slot only; used in the menu and status bar. |
| **CLI executable** | A command name (e.g. `code`), a full path, or a `.exe` / `.cmd` path. |
| **Browse…** | Opens the file chooser to pick the app, its install folder, or a shortcut (see section 6). |
| **Reset to auto** | Restores the default command so automatic detection runs again. |
| **Argument template** | Arguments passed to the tool; supports the placeholders above. |
| **Status line** | Shows the resolution result: `Found: <path>`, `Not found: ...`, or `Path no longer exists: <old path>`. |
| **Enable this tool** | When unchecked, the tool disappears from selection lists. |
| **Use as the default jump target** | Makes the right-click action and shortcut use this tool. |
| **Language** | Switches the plugin UI text (中文 / English). |

Note: a path chosen with **Browse…** is **written immediately**, even if you click Cancel afterwards. Other edits (arguments, enabled state, language, etc.) take effect after Apply / OK. The Custom slot enables itself as soon as an application is picked.

## 5. Automatic Detection

The launcher is resolved in this order:

1. **PATH**: look up the tool's CLI on the system `PATH`. On Windows the lookup follows `PATHEXT`, trying `name`, `name.exe`, `name.cmd`, `name.bat`, so installs that only ship `code.cmd` are still found.
2. **Common install locations**:
   - macOS: known app bundle launchers such as `/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code` and the Cursor equivalent, covering IDEs launched from Finder with a PATH that lacks terminal CLIs.
   - Windows: default locations derived from `LOCALAPPDATA`, `APPDATA`, `ProgramFiles`, and `ProgramFiles(x86)`. Installs on other drives are located through `PATH`.
3. **Launcher script resolution**: if the hit is a Unix script (`<install>\bin\code`) or a batch wrapper (`code.cmd`), the plugin walks up to the real program in the install folder (`Code.exe`, `Cursor.exe`, ...). This works for both `<install>\bin\` and `<install>\resources\app\bin\` layouts on any drive letter.
4. **Batch fallback**: if only a `.cmd` / `.bat` remains (for example the npm shims for Codex / Claude), it is started through `cmd.exe /c`. Real `.exe` files are started directly, so no console window flashes up.

## 6. When Detection Fails: Pick the App Manually

Every tool can be pointed at an application by hand. There are two entry points:

- `Settings > Tools > Editor Jumper` → **Browse…** next to the tool
- **Choose app…** in the failure notification (saves the path and retries that same jump immediately)

What you can pick:

| What you pick | What gets stored |
| --- | --- |
| `D:\Microsoft VS Code\Code.exe` (`.exe` / `.cmd` / `.bat`) | The program itself |
| `D:\Sublime Text` (install folder) | The main program inside, e.g. `D:\Sublime Text\sublime_text.exe`; a `bin\` subfolder is checked too, e.g. `D:\androidstudio` → `D:\androidstudio\bin\studio64.exe` |
| `D:\cursor` and similar install roots | Resolves to `D:\cursor\Cursor.exe` |
| A desktop / Start Menu `.lnk` shortcut | Resolves to the program it points at, e.g. `Sublime Text.lnk` → `D:\Sublime Text\sublime_text.exe` |
| A quoted path `"D:\...\Code.exe"` | Quotes removed, separators normalised |
| A macOS `.app` bundle (e.g. `Visual Studio Code.app`) | Maps to the CLI inside the bundle; for unknown apps, the binary under `Contents/MacOS` |
| Shell launchers such as `bin\code` | Replaced by the real `.exe` next to it |

The following are refused with an explanation:

- Uninstallers, crash handlers, tunnel helpers, and similar helper programs (`unins000.exe`, `crashpad_handler.exe`, ...)
- Missing or deleted files
- Shortcuts that cannot be parsed or point at each other in a loop
- Folders containing no launchable program
- macOS files without execute permission

**Reset to auto**: after moving or upgrading an app, click "Reset to auto" to return to automatic lookup.

## 7. When a Jump Fails

A failed jump shows an error notification containing:

1. The failure reason (tool not found, configured path missing, process launch error, ...)
2. The exact command that was attempted
3. Two buttons: **Choose app…** (pick, save, and retry the same jump immediately) and **Open settings**

Common causes:

| Symptom | What to do |
| --- | --- |
| Previously failed with `CreateProcess error=193, %1 is not a valid Win32 application` | Fixed in 1.0.5: `bin\code` / `code.cmd` are resolved to the real `.exe`. Make sure the plugin is updated to 1.0.5. |
| Settings shows "Not found" | Click **Browse…** and pick the `.exe`, install folder, or shortcut; you can also type the full path. |
| Settings shows "Path no longer exists" | The app was moved or uninstalled. Pick the new location with **Browse…**, or click **Reset to auto**. |
| "Could not read the program this shortcut points to" | The `.lnk` may be a UWP app, broken, or point to a network location. Pick the app's `.exe` or install folder instead. |
| You cannot see any `.exe` in the install folder | Windows Explorer hides known file extensions by default, so `subl.exe` / `sublime_text.exe` appear as `subl` / `sublime_text`. Selecting the whole install folder works too. |
| On macOS launched from Finder some tools are not found | Click **Browse…** and pick `/Applications/xxx.app`; the plugin maps it to the CLI bundled inside. |

## 8. Custom Application

To jump to an editor outside the built-in list (Windsurf, Neovim GUI, ...):

1. Open `Settings > Tools > Editor Jumper` and choose **Custom** in the tool dropdown.
2. Optionally edit **Display name**.
3. Click **Browse…** and pick the app's executable, install folder, or shortcut; the slot enables itself once a valid application is picked.
4. Fill in the **Argument template** for that app's CLI (placeholders `{file}`, `{line}`, `{column}`, `{project}`, `{selection}` are supported) and click Apply / OK.
5. Make it the default target from the status bar or the settings page.

Until an application is picked, the Custom slot is hidden from selection lists, so it never produces a guaranteed failure.

## 9. Arguments and Persistence

- Settings are stored in `options/editor-jumper.xml` under the IDE config directory. Upgrading the plugin preserves configured commands, arguments, enabled states, default tool, and language.
- The plugin does not restrict third-party tool versions. Line/column positioning depends on the CLI capabilities of the installed version.

## 10. Build and Debug from Source

See [README.md](https://github.com/wwwVolley/editor-jumper/blob/main/README.md) in the plugin repository for build and local debugging instructions.

## 11. Release Notes

See [CHANGELOG.md](https://github.com/wwwVolley/editor-jumper/blob/main/CHANGELOG.md).
