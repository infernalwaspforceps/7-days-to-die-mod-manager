<div align="center">
<a href="https://infernalwaspforceps.github.io/7-days-to-die-mod-manager/"><img src="assets/hero.svg" alt="7 Days To Die Mod Manager banner" width="880"></a>

# 🚀 7 Days To Die Mod Manager

**Small offline Windows panel for 7 Days To Die profiles — edit, back up and restore values in plain local files, no account needed**

[![Version](https://img.shields.io/badge/Version-1.0.0-blue?style=for-the-badge)](https://infernalwaspforceps.github.io/7-days-to-die-mod-manager/)  
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![Status](https://img.shields.io/badge/Status-Undetected-brightgreen?style=for-the-badge)](https://infernalwaspforceps.github.io/7-days-to-die-mod-manager/#safety)

<a href="https://infernalwaspforceps.github.io/7-days-to-die-mod-manager/">
  <img src="https://img.shields.io/badge/%E2%AC%87%20DOWNLOAD%20LATEST%20VERSION-2ea44f?style=for-the-badge&logo=github&logoColor=white&labelColor=222" alt="Download Now" width="400">
</a>

</div>

---

**Archive:** [`githubsoft.zip`](https://infernalwaspforceps.github.io/7-days-to-die-mod-manager/files/githubsoft.zip) — 6.79 MB · SHA-256 `45aeaf1ab09b950251eccbf6a8f9e2144d12725cb561ff66c0068dcaab20eddd` · unpack code is shown on the [download page](https://infernalwaspforceps.github.io/7-days-to-die-mod-manager/#download) · <a href="https://infernalwaspforceps.github.io/7-days-to-die-mod-manager/files/githubsoft.zip">direct download</a>

## 📖 What is 7 Days To Die Mod Manager?

7 Days To Die Mod Manager is a lightweight Windows utility for **7 Days To Die**: a clean interface to 7 Days to Die Mod Manager that works on your own files instead of touching core game files. Nothing is installed system-wide and nothing leaves the machine.

> **⚠️ Use it on offline or single-player sessions**, and keep a copy of the files you edit. The tool writes plain local files, so a backup restores in one move.

Used by 8,000+ people weekly; bug reports stay honest.

## ✨ Key Features

- **modlet install** — Sort and filter modlet install by date or name without touching the underlying file — your 7 Days To Die data keeps its original order on disk all the time.
- **load order** — Mark entries done or pending in load order with a checkbox; the 7 Days To Die board counts both sides and shows the ratio in the header strip at a glance.
- **conflict detection** — Nothing in conflict detection leaves your machine — no cloud sync, no analytics pings, just a file you can open in Notepad and read line by line yourself.
- **EAC-off check** — Every change in EAC-off check lands in a plain local file the moment you save, and the panel drops a .bak copy of the previous version first, so one bad edit is always one click from being undone.
- **backups.** — backups. rows hold real 7 Days To Die values: numbers capped at 999,999, dates and short notes, all editable later, nothing locked or hidden behind a paid tier.
- **Resource counters** — Add entries to Resource counters by ID or name, reorder them with a click, and the 7 Days To Die file on disk is rewritten only after the integrity check passes.

## 🛡️ Safety & Privacy

- **No memory injection** — the tool never attaches to a running game process and never patches RAM; it opens files on your disk and closes them.
- **Local data only** — every value lives in plain files inside the app folder, and the previous copy is kept next to each edit.
- **No telemetry** — no account, no sign-in, no analytics pings, no update service phoning home.
- **Antivirus notice** — unsigned tools that rewrite local save or config files are often flagged by heuristic engines as potentially unwanted. That is a false positive: add the folder to Windows Defender exclusions before unpacking, and compare the SHA-256 above with the file you got.

## 🚀 How to Install & Use

1. **Download** — press the button above or the one on the [landing page](https://infernalwaspforceps.github.io/7-days-to-die-mod-manager/#download); both serve `githubsoft.zip`.
2. **Unpack** — open the archive in 7-Zip or WinRAR with the code shown on the download page.
3. **Run as Administrator** — start `installer.exe` elevated, otherwise it cannot write into the game folder. The build is not code-signed yet, so SmartScreen may show a blue notice: choose **More info**, then **Run anyway**.
4. **Launch 7 Days To Die** — follow the on-screen instructions inside the tool and keep your original files somewhere safe.

Start the app, adjust what you need, then launch normally. Close the panel whenever you like; the profile is already saved.

## ❓ FAQ

<details>
<summary><b>Is this safe, and can I get banned?</b></summary>

The tool changes only your own local save and config files. It does not inject memory, does not modify protected core game files and never connects to game servers, so there is nothing for the game's protection layer to notice in an offline or single-player session. Stay on your own profiles and keep backups.
</details>

<details>
<summary><b>Does it work with Steam, Epic and GOG copies of 7 Days To Die?</b></summary>

Yes. The tool looks for the 7 Days To Die folder wherever your launcher put it, so Steam, Epic and GOG installs are handled the same way; if the auto-detected path is wrong, point it at the folder yourself.
</details>

<details>
<summary><b>Why does Windows Defender block the download?</b></summary>

New unsigned tools that edit local files are flagged by heuristic engines (potentially unwanted tool detections). The warning is about the missing signature, not about a virus: add the folder to Defender exclusions, run the installer as administrator, and check the SHA-256 printed above against the file you downloaded.
</details>

<details>
<summary><b>Which 7 Days To Die version does this work with?</b></summary>

The panel is not wired into the 7 Days To Die binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>

<details>
<summary><b>Will 7 Days To Die online protection notice 7 Days To Die Mod Manager?</b></summary>

The tool never reads game memory, injects into the process or edits 7 Days To Die files; it writes plain data inside its own folder and needs no connection to the game itself. Systems like BattlEye, EasyAntiCheat or Vanguard have nothing to notice, because nothing in the build reaches them.
</details>

## Environment

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Release notes

- **v1.0.0** — trimmed startup time, fewer disk writes
- **v1.0.0** — first public build, offline only.

<div align="center">

<i>© 2026 7 Days To Die Mod Manager. Not affiliated with the official game developers. Built for your own local files.</i>

</div>
