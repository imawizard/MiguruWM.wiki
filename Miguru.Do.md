### Focus workspace

Switches to a specific workspace.  
Possible values for `workspace` and `workspace.anchor` (besides indices) are:
- `"current"`
- `"mru"`
- `"next"`
- `"previous"`
- `"first"`
- `"last"`

```ahk
mwm.Do("focus-workspace", { workspace: 1 })
mwm.Do("focus-workspace", { workspace: "first" })
mwm.Do("focus-workspace", { workspace: { anchor: "first", offset: 0 } })
```

### Send to workspace

Moves the active window to another workspace. Uses `VD.SendWindowToDesktop` and thus works on managed and unmanaged windows.
If `follow` is false, then workspace is not switched (`opts.followWindowToWorkspace` is used if omitted).

```ahk
mwm.Do("send-to-workspace", { workspace: "mru", follow: true })
```

### Focus monitor

Focuses a specific monitor which are ordered by coordinates.  
Possible values for `monitor` and `monitor.anchor` (besides indices) are:
- `"current"`
- `"mru"`
- `"next"`
- `"previous"`
- `"primary"`
- `"first"`
- `"last"`

```ahk
mwm.Do("focus-monitor", { monitor: 1 })
mwm.Do("focus-monitor", { monitor: "first" })
mwm.Do("focus-monitor", { monitor: { anchor: "first", offset: 0 } })
```

### Send to monitor

Moves the active window to another monitor's workspace. Only works if the window is tiled or floating, not if it's unmanaged.
If `follow` is false, then the focus is kept on the currently active monitor (`opts.followWindowToMonitor` is used if omitted).

```ahk
mwm.Do("send-to-monitor", { monitor: "mru", follow: true })
```

### Focus window

Cycles through a workspace's windows.  
Possible values for `target` are:
- `"next"`
- `"previous"`
- `"master"`
- `"master-or-mru"`

```ahk
mwm.Do("focus-window", { target: "next" })
```

### Swap window

Swaps a tiled window with another one.  
Possible values for `with` are:
- `"next"`
- `"previous"`
- `"master"`
- `"master-or-mru"`

If `hwnd` is not specified, it defaults to `WinExist("A")`.

```ahk
mwm.Do("swap-window", { with: "next" })
```

### Float window

Floats or tiles a specific window.  
Possible values for `value` are:
- `true`
- `false`
- `"toggle"`

If `hwnd` is not specified, it defaults to `WinExist("A")`.

```ahk
mwm.Do("float-window", { value: "toggle" })
```

### Center window

Centers a specific window if it's floating. Works on managed or unmanaged windows.

If `hwnd` is not specified, it defaults to `WinExist("A")`.

```ahk
mwm.Do("center-window")
```

### Resize window

Resizes a specific window if it's floating. Works on managed or unmanaged windows.  
Possible values for `value` are:
- `"maximize"`
- `"fullscreen"`
- numeric delta

If `hwnd` is not specified, it defaults to `WinExist("A")`.

```ahk
mwm.Do("resize-window", { value: -10 })
```

### Cycle layout

Cycles between a list of layouts.

```ahk
mwm.Do("cycle-layout", { value: [tall, wide, fullscreen, floating] })
```
