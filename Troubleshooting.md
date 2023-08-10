### Bugs and Issues

Please report them [here](https://github.com/imawizard/MiguruWM/issues), thanks.

### How to turn on Logging

Logs (see `class Logger` in [utils.ahk](https://github.com/imawizard/MiguruWM/blob/ahk-v2/lib/miguru/utils.ahk)) can be enabled by running the script from PowerShell like so:

```ps1
$env:AHK_LOG = "trace" # info, debug, warn
autohotkey MiguruWM\mwm.ahk
```
