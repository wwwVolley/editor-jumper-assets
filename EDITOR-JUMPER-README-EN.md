# Editor Jumper Readme

Editor Jumper is a productivity plugin for DevEco Studio, IntelliJ IDEA, Android Studio, and other IntelliJ-based IDEs. Right-click in the editor (or press the shortcut) to open the **current file, cursor line and column, and project directory** in an external tool.

Supported tools: Cursor, Visual Studio Code, TRAE / TRAE CN, CodeBuddy, Lingma IDE, Qoder IDE, Comate AI IDE, OpenAI Codex CLI, Claude CLI, Android Studio, Sublime Text, Zed, plus any custom application.

## Key features

- **Jump to <current tool>** sits at the top of the editor context menu and lands on the cursor's line and column.
- The status bar shows and switches the default jump target; a tool can also be pinned as the default in Settings.
- Default shortcut: `Ctrl+Shift+Alt+J` on Windows/Linux and `Cmd+Shift+Option+J` on macOS (remap in `Settings > Keymap`).
- Windows and macOS are both supported. Tools are auto-detected from `PATH` (including `PATHEXT` on Windows), Homebrew, user directories, and common install locations. When detection fails, pick the app by hand: a `.exe`, `.cmd`, `.lnk` shortcut, install folder on Windows, or `.app` bundle on macOS.
- Argument templates support `{file}`, `{project}`, `{line}`, `{column}`, and `{selection}`. A running tool and its open project are reused whenever its CLI supports it.
- `Settings > Tools > Editor Jumper` configures each tool's CLI, argument template, enabled state, default target, and UI language (中文 / English).

## Documentation

- **All documents**: [Documentation hub](README.md)
- **Usage guide (English)**: [EDITOR-JUMPER-USAGE-EN.md](EDITOR-JUMPER-USAGE-EN.md)
- **使用说明（中文）**: [EDITOR-JUMPER-USAGE-ZH.md](EDITOR-JUMPER-USAGE-ZH.md)
- **中文说明（README）**: [EDITOR-JUMPER-README-ZH.md](EDITOR-JUMPER-README-ZH.md)
- **Changelog**: [EDITOR-JUMPER-CHANGELOG.md](EDITOR-JUMPER-CHANGELOG.md)
- **License**: [EDITOR-JUMPER-LICENSE.md](EDITOR-JUMPER-LICENSE.md)
