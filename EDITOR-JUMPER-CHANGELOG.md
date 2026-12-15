# Changelog

## 1.0.5 - 2026-12-14

- Fixed Windows jumps failing with `CreateProcess error=193, %1 is not a valid Win32 application`. Launcher scripts are now resolved to the real executable for VS Code, Cursor, TRAE / TRAE CN, CodeBuddy, Lingma IDE, Qoder IDE, Comate AI IDE, Android Studio, and Sublime Text, covering both `<install>\bin\<cli>` and `<install>\resources\app\bin\<cli>` layouts on any drive letter.
- Windows CLI lookup now follows `PATHEXT`, so `code.cmd` / `codex.cmd` style shims are found; a remaining `.cmd`/`.bat` launcher is started through `cmd.exe /c` instead of being passed to `CreateProcess` directly.
- Restored macOS fallback detection for Zed, Sublime Text, Android Studio, Codex, and Claude, which had been dropped, and added current Qoder IDE / TRAE CN / Comate paths. Windows defaults are derived from `LOCALAPPDATA`, `APPDATA`, and `ProgramFiles` so redirected or relocated installations still resolve.
- Launch failures now show the attempted command and point at `Settings > Tools > Editor Jumper`.
- Normalized quoted paths (`"D:\...\Code.exe"`, as produced by Explorer's "Copy as path") and forward-slash paths (`D:/.../bin/code`) so they resolve to the same launchable `.exe`.
- Windows `.lnk` shortcuts (desktop / Start Menu) are now accepted by the picker and resolved to the program they point at (`.exe`, `.cmd`, a launch folder, or an environment-variable target), so picking "Sublime Text" from the desktop works without hunting for the `.exe`.
- Added a manual application picker, so every tool stays usable even when automatic detection cannot find it. The settings page now has a **Browse…** button per tool next to the CLI field, **Reset to auto** restores the default lookup, and a status line shows whether the tool resolves, is missing, or points at a path that no longer exists. Picks are normalized instead of stored verbatim: folders are searched for the real program (including an `bin\` subfolder), macOS `.app` bundles map to the CLI inside them, `bin\code` shell scripts map to the `.exe`, quoted paths are unquoted, and uninstallers/crash-handler helpers are refused with an explanation.
- A failed jump now offers **Choose app…** right in the error notification: picking an application saves it and retries the jump immediately, without opening the settings dialog. The notification group is registered, so failure reports actually appear.
- Added a free **custom application** slot (`自定义应用 / Custom`) for editors outside the built-in list. It starts disabled and hidden, keeps its own display name and argument template, and enables itself as soon as an application is picked.
- Every tool listed in the README is covered on both Windows and macOS, and the test suite now enforces it: a missing macOS bundle path or Windows install path for any documented tool fails the build.
- Retained menu anchoring, cross-platform shortcuts, and direct file/line/column handoff from 1.0.4.
- Added bilingual readme files and usage guides, all hosted in the public assets repository: [中文说明（README）](https://github.com/wwwVolley/editor-jumper-assets/blob/main/EDITOR-JUMPER-README-ZH.md), [English readme](https://github.com/wwwVolley/editor-jumper-assets/blob/main/EDITOR-JUMPER-README-EN.md), [使用说明（中文）](https://github.com/wwwVolley/editor-jumper-assets/blob/main/EDITOR-JUMPER-USAGE-ZH.md), and [Usage guide (English)](https://github.com/wwwVolley/editor-jumper-assets/blob/main/EDITOR-JUMPER-USAGE-EN.md). The plugin description on the plugin page now opens with a **Documentation / 文档** block leading to the [documentation hub](https://github.com/wwwVolley/editor-jumper-assets/blob/main/README.md) and directly to every user-facing document (README, usage guides, changelog, license, demo). The settings page has a matching **View all documents** link, and the README and change notes point at the same hub. No user-facing page links to the private plugin repository.

## 1.0.4 - 2026-12-14

- Moved the "Jump to" action to the top of the editor right-click menu (`anchor="first"`), ahead of Cut/Copy/Paste and other standard actions, for faster access.
- Added a cross-platform default keyboard shortcut: Cmd+Shift+Option+J on macOS and Ctrl+Shift+Alt+J on Windows/Linux. Users can remap it in Settings > Keymap.
- Retained direct file, project, line, column, and selected-code handoff to all supported editors and AI coding tools, with compatibility for IntelliJ Platform builds 231 through 262.

## 1.0.3 - 2026-10-13

- Expanded IDE compatibility to IntelliJ Platform builds 231 through 262.
- Updated the plugin compatibility metadata and Marketplace description for IntelliJ Platform 262.
- Retained existing editor detection, command templates, settings migration, and source handoff behavior.

## 1.0.2 - 2026-09-04

- Expanded IDE compatibility to IntelliJ Platform builds 231 through 261, including DevEco Studio 6.1.1 and Android Studio 2026.1.2.
- Clarified that supported third-party tools are detected without version restrictions. Resolved executables can be selected and launched; exact source positioning depends on each tool's CLI capabilities.
- Added TRAE / TRAE CN, Tencent CodeBuddy IDE, Alibaba Cloud Lingma IDE, Qoder IDE, and Baidu Comate AI IDE, with location-aware command templates and common installation-path detection on macOS, Windows, and Linux.
- Added a settings migration that appends newly supported tools without overwriting existing executable paths, arguments, enabled states, pinned targets, or language preferences.
- Refreshed the Marketplace Overview and What's New content in English, with a link to the public Chinese documentation.
- Added memorable light and dark plugin icons combining code brackets with a jump arrow.
- Retained file, project, line, column, and selected-code handoff for Cursor, Visual Studio Code, Codex CLI, Claude CLI, Android Studio, Sublime Text, and Zed.
