# Macro Manager for Windows

## Download the application

**[Download Macro Manager 0.5.0 Setup for Windows x64](https://github.com/FISHheheYEYE/MacroManager-Downloads/releases/download/v0.5.0/MacroManager-Setup.exe)**

1. Download **MacroManager-Setup.exe** using the link above.
2. Double-click it. Type your preferred **Install location** or click **Browse** to select or create a folder. You can keep the suggested location.
3. Click **Install**, then **Finish** to open Macro Manager. Next time, open it from the Start menu.

Choose a new, empty or existing Macro Manager folder that your account can write to, such as `D:\Apps\MacroManager`. For updates, select the same installation location. Recordings and settings stay in your local application-data folder.

One download installs everything; no manual extraction or folder searching is needed. Requires Windows 10 x64 (1903 or newer) or Windows 11 x64. No administrator rights are needed for the default install location. No separate .NET, AutoHotkey, development tools or ChatGPT subscription is needed. The installer and application work offline after download. Close Macro Manager before running a newer installer; your recordings and settings are preserved.

**Do not download GitHub's “Source code (zip)” or use “Code → Download ZIP”.** This repository contains download instructions. The installer is **MacroManager-Setup.exe** under **Releases → Assets**.

This download is public: **no GitHub account or sign-in is required**. The development source is kept in a separate private repository.

## Image recognition

Open **Images**, add a rule and select the macro to run. Import small PNG/BMP reference crops or use **Win+Shift+S → Paste image** in the rule editor. Arrange rules with **Up/Down**; the highest-priority eligible match wins.

Use **Test enabled rules** first: select the target within three seconds and matching highlights the picture without sending input. **Start monitoring** runs the assigned macro when a match is confirmed. A picture must disappear before it can trigger again. F9 stops monitoring, F10 pauses/resumes, and Ctrl+Alt+F12 remains emergency stop. In Old Easy Mode, use **Options → Images…**.

References must match the displayed size. This first version supports visible PNG/BMP-style template matching, not OCR or variable counters. Imports leave rules disabled; the app never starts monitoring automatically. Libraries now use format 4, so keep a backup before downgrading to an older app.

## Playback duration and recording countdown

Playback defaults to **unlimited duration (∞)**. In **Settings → Playback**, turn off **Unlimited playback duration** and enter **Stop after (minutes)** to choose a limit. Enable **Repeat continuously** if you want a macro to keep repeating; unlimited duration alone does not repeat a completed macro.

Recording starts **instantly by default**. For preparation time, enable **Settings → Recording → Use a countdown before recording**. The enabled delay starts at **3 seconds** and can be changed. Playback keeps its own countdown for selecting the target window. These defaults also apply when upgrading from 0.3.x, and later choices are saved.

## Focus safety

**Settings → Safety → Force stop when another window gains focus** is on by default. Switching to another window stops playback and releases held keys/buttons, including when the other window belongs to the same application. Turn it off for macros that intentionally switch windows. Existing saved choices are preserved during updates.

## Old Easy Mode

Open **Settings** and enable **Use old Easy Mode**. It provides the classic compact category checklist, segment list, Up/Down, Set wait, Message, repeat playback, Activity and Options tabs. It shares the same macro library as the studio.

Default hotkeys: **F8** record/finish, **F9** start/stop, **F10** pause/resume, **Ctrl+Alt+F12** emergency stop. Use automation only where the target application permits it.

## Distribution and licences

Macro Manager is proprietary commercial software in development. This is an **unsigned development preview**, not a completed paid release. This repository contains no proprietary C# application source or development history.

The package includes the unmodified AutoHotkey v2 interpreter, its GPL licence and exact matching corresponding source archive, plus the .NET/WPF notices. Those third-party rights remain intact. Read the included user guide and third-party notices for details. No online activation, payment or mandatory account is used by the application.
