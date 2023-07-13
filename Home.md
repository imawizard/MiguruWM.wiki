Welcome to the MiguruWM wiki!

## Installation

**Miguru** is more of an AutoHotkey library (which lies in **lib/*** or is embedded in **mwm.exe**) and a default hotkey handler **mwm.ahk**.

### Standalone version (embedded with Ahk2Exe)

1. Download the artifact from the latest [workflow-run](https://github.com/imawizard/MiguruWM/actions/workflows/bundle-exe.yml)
2. Extract the zip and run `mwm.exe`

When updating, download the newest artifact and replace **mwm.exe**, but keep your **mwm.ahk** if you have modified it.

### Cloning the repository

1. Download and install AutoHotkey v2
    - Either from their [Github Releases-page](https://github.com/AutoHotkey/AutoHotkey/tags)
    - Or through [Scoop](https://scoop.sh) with `scoop install autohotkey`
2. Clone this repository with `git clone https://github.com/imawizard/MiguruWM.git`
3. Run `autohotkey MiguruWM\mwm.ahk`


## Bugs and Logging

If you encounter incorrect behaviour, you can try turning on [logs](lib/miguru/utils.ahk#L541-L556) to get further information on what's happening by running the script from PowerShell like so:

```ps1
$env:AHK_LOG = "trace"
autohotkey MiguruWM\mwm.ahk
```
