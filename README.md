# Macro Manager for Windows

## Download the application

**[Download Macro Manager 0.8.0 Setup for Windows x64](https://github.com/FISHheheYEYE/MacroManager-Downloads/releases/download/v0.8.0/MacroManager-Setup.exe)**

1. Download **MacroManager-Setup.exe** using the link above.
2. Double-click it. Type your preferred **Install location** or click **Browse** to select or create a folder. You can keep the suggested location.
3. Click **Install**, then **Finish** to open Macro Manager. Next time, open it from the Start menu.

Choose a new, empty or existing Macro Manager folder that your account can write to, such as `D:\Apps\MacroManager`. For updates, select the same installation location. Recordings and settings stay in your local application-data folder.

One download installs everything; no manual extraction or folder searching is needed. Requires Windows 10 x64 (1903 or newer) or Windows 11 x64. No administrator rights are needed for the default install location. No separate .NET, AutoHotkey, development tools or ChatGPT subscription is needed. The installer and application work offline after download. Close Macro Manager before running a newer installer; your recordings and settings are preserved.

**Do not download GitHub's “Source code (zip)” or use “Code → Download ZIP”.** This repository contains download instructions. The installer is **MacroManager-Setup.exe** under **Releases → Assets**.

This download is public: **no GitHub account or sign-in is required**. The development source is kept in a separate private repository.



## On-screen playback status

A small translucent box in the top-right corner shows the running macro, **Press F9 to stop** (or your configured stop key), completed loops and elapsed run time. **Ctrl+Alt+F12** remains the emergency shortcut. The box stays visible while Macro Manager is minimized and allows clicks through to the application underneath.

Paused playback is labelled, and the timer pauses too. Loops count complete passes through the macro, not unfinished attempts or individual segment repeats. Normal playback starts fresh; each image rule keeps its own totals across triggers until monitoring restarts. The box hides when execution ends or returns to image monitoring. Preview is labelled as sending no input.

## Image recognition

Open **Images**, add a rule and select the macro to run. Import small PNG/BMP reference crops or use **Win+Shift+S → Paste image** in the rule editor. Arrange rules with **Up/Down**; the highest-priority eligible match wins.

Leave **Search the entire screen (all monitors)** enabled. Detection watches visible pictures while you use other apps; no target-window selection is needed. **Test enabled rules** highlights one match without changing focus or sending input. **Start monitoring** keeps watching and runs assigned macros.

If a picture only triggers once, open its rule and choose **Repeat while visible (after cooldown)**. **Once per appearance** requires the picture to be observed missing before another run. The default cooldown is three seconds after the macro finishes. Detection pauses during macro execution, so use Repeat if a picture disappears and returns during the macro.

By default, a confirmed match waits for **two seconds without keyboard/mouse activity** before activating the matching window and starting the macro. Change **Wait for idle (s)** to 0 for immediate execution. Macros still share your keyboard and pointer; they cannot run independently of your input. Recorded clicks are not automatically moved to the matching picture.

Open **Images → Edit → Picture size** to search a range of sizes (default **50%–200% in 5% steps**), an exact width/height, or the original size only. References can be up to **1024 × 1024**, and matching sizes up to **2048 × 2048**. Smaller steps take longer but try more sizes. This is a finite search; if a resized picture is missed, use finer steps, exact dimensions, a little more colour tolerance or another crop. Pictures still need to be visible.

Use **Settings help** for explanations of size, tolerance, confirmation scans, cooldown, scan pause and delays. **Last check** and Activity show why a rule is waiting. New rules use colour tolerance 10; existing rules retain their saved value. This is template matching, not OCR or variable counters.

F9 disarms monitoring, F10 pauses/resumes, and Ctrl+Alt+F12 remains emergency stop. Switching apps while scanning keeps detection running. With focus safety enabled, changing focus during a triggered macro stops that macro and returns to monitoring. In Old Easy Mode, use **Options → Images…**. Imported rules stay disabled; monitoring never starts automatically. Libraries now use format 6 and read formats 1–5, so keep a backup before downgrading.

## Windows screen resolution

Open **Settings → Screen resolution…** while automation is stopped. Choose a supported display mode and preview it for 15 seconds. **Revert now**, closing the dialog or letting the timer expire restores the previous mode. **Keep for this Windows session** retains it temporarily; the dialog also links to Windows Display settings for persistent changes. These controls change the actual desktop, separately from the picture sizes used for matching.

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
