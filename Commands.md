## Do

### Focus monitor

Focuses a specific monitor which are ordered by coordinates.
Possible string-values for `monitor` and `monitor.anchor` are:
"current", "mru", "next", "previous", "primary", "first" and "last"

```ahk
mwm.Do("focus-monitor", { monitor: 1 })
mwm.Do("focus-monitor", { monitor: "first" })
mwm.Do("focus-monitor", { monitor: { anchor: "first", offset: 0 } })
```

### Send to monitor

Moves the active window to another monitor's workspace.
If `follow` false, then the focus is kept on the currently active
monitor (default is `followWindowToMonitor`).

```ahk
mwm.Do("send-to-monitor", { monitor: "mru", follow: true })
```

### Focus window

Cycles through a workspace's windows.
Possible values for `target` are:
"next", "previous" and "master"
`hwnd` can be specified as anchor. If not set, the starting point is
the workspace's active window, the most recently active tile or the
first floating window.

```ahk
mwm.Do("focus-window", { target: "next" })
```

### Swap window

Swaps a tiled window with another one.
Possible values for `with` are:
"next", "previous", "master"
If `hwnd` is not specified, it defaults to `WinExist("A")`.

```ahk
mwm.Do("swap-window", { with: "next" })
```

### Float window

Floats or tiles a specific window or the currently active one.
Possible values for `value` are:
true, false, "toggle"

```ahk
mwm.Do("float-window", { hwnd: WinExist("A"), value: "toggle" })
```

## Set

### Layout

Sets the layout of a monitor's workspace.
Possible string-values for `workspace` and `workspace.anchor` are:
"current", "mru", "next", "previous", "first" and "last"

```ahk
mwm.Set("layout", { workspace: 1, value: "fullscreen" })
mwm.Set("layout", { workspace: "first", value: "fullscreen" })
mwm.Set("layout", { workspace: { anchor: "first", offset: 0 }, value: "fullscreen" })
```

### Master count

Put less or more windows in the master pane.

```ahk
Set("master-count", { [workspace: ...,]
[value: 2,]
[delta: 1,] })
```

### Master size

Shrinks or expands the master pane.

```ahk
Set("master-size", { [workspace: ...,]
[value: 0.6,]
[delta: 0.04,] })
```

### Padding

Changes the space to the border of the screen.

```ahk
Set("padding", { [value: { left: 3, right: 3 },]
[delta: { top: -1, bottom: -1 },] })
```

### Spacing

Changes the gaps between windows.

```ahk
Set("spacing", { [value: 3,]
[delta: -2,] })
```

## Get

### Master count

Returns the number of windows that would be put into the master pane

```ahk
Get("master-count"[, { ... }])
```

### Master size

    ;;
    ;; Returns the current size of the master pane
```ahk
Get("master-size"[, { ... }])
```

### Padding

Returns the space to the border of the screen

```ahk
Get("padding"[, { ... }])
```

### Spacing

Returns the gap between windows

```ahk
Get("spacing"[, { ... }])
```

## VD.ahk

### Count()

### CurrentDesktop()

### AllDesktops()

### CreateDesktop()

### EnsureDesktops(count)

### DesktopName(index := 0)

### DesktopGUID(index := 0)

### RenameDesktop(index := 0, name := "")

### RemoveDesktop(index := 0)

### FocusDesktop(index, ensure := true)

### SendWindowToDesktop(hwnd, index, ensure := true)

### DesktopByWindow(hwnd)

### DesktopGUIDByWindow(hwnd)

### IsWindowPinned(hwnd)
