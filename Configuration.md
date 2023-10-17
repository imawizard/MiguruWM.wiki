```ahk
;; Default configuration
opts := {
    layout: "",
    masterSize: 0.5,
    masterCount: 1,
    padding: {
        left: 0,
        top: 0,
        right: 0,
        bottom: 0,
    },
    spacing: 0,

    tilingMinWidth: 500,
    tilingMinHeight: 500,
    tilingInsertion: "last",

    floatingAlwaysOnTop: false,

    focusFollowsMouse: false,
    mouseFollowsFocus: false,

    followWindowToWorkspace: false,
    followWindowToMonitor: false,

    focusWorkspaceByWindow: true,

    delays: {
        retryManage: 100,
        retile2ndTime: 200,
        windowHidden: 200,
        sendMonitorRetile: 100,
        pinnedWindowFocused: 100,
        onDisplayChange: 1000,
    },

    showPopup: (text, opts) =>,
    focusIndicator: "",
}
mwm := MiguruWM(opts)

;; Use all default values.
mwm := MiguruWM()

;; Overwrite only one option.
mwm := MiguruWM({ layout: "floating" })
```

### tilingMinWidth / tilingMinHeight

New windows are automatically tiled, except when their width or height is smaller than the respective option or they fall into one of the groups mentioned below, in which case they are floating.

### tilingInsertion

Specify where new tiled windows are inserted. Possible values are:

|value|behavior|
|-----|--------|
`first`|a new window will become the new master window|
`last`|it will become the last window in the secondary pane|
`before-mru`|it will become the previous window of the most recently|
`after-mru`|it will become the next window of the most recently used one, means `mwm.Do("focus-window", { target: "next" })` would focus the most recently used one|
`after-mru`|it will become the next window of the most recently used one|

### floatingAlwaysOnTop

If true, floating windows are set to be always on top.

### focusFollowsMouse

If true, uses `SPI_SETACTIVEWINDOWTRACKING` to activate focusing windows through moving the mouse.

### mouseFollowsFocus

If true, move the mouse to the center of a window when calling `mwm.Do("focus-window", ...)`.

### followWindowToWorkspace

If true, calling `mwm.Do("send-to-workspace", ...)` switches to the workspace the window was send to.

### followWindowToMonitor

If true, calling `mwm.Do("send-to-monitor", ...)` focuses the monitor the window was send to.

### focusWorkspaceByWindow

`mwm.Do("focus-workspace")` works differently depending on its value:
- If false, VD.FocusDesktop() is used. This will focus the taskbar (to prevent the taskbar icons from flashing) and press Alt-Escape (built-in to Windows for focussing the last active window), so Windows decides which window will receive focus after switching (this is still different to using the trackpad, though), based on the z-order and respecting the virtual desktop's active monitor.
- If true, something like `WinActivate(target-workspace.ActiveWindow)` is used. This will focus the workspace's last active window for the workspace's last active monitor that Miguru tracked, fixing both problems mentioned in #10. However, this might still be buggy: e.g. nothing happens if Miguru tracked incorrecly and uses a window for switching that is already active (also see #19).

### Delays

Adjust the delay to wait for certain actions. Higher values give more precise window handling, but less nice user experience.

|field|meaning|
|-----|-------|
|`retryManage`|Specify the delay to try picking up new windows again if the some apparently racy winapi/com functions failed the first time.|
|`retile2ndTime`|When adding new windows or changing the layout, the specific workspace is retiled twice to cope with positions that are still off after the first retile. This is the delay before doing it a second time.|
|`windowHidden`|Specify the delay to wait before handling a window's hide-event as a close. Smaller values make retiling snappier when a window disappears. However, it increases the possibility of falsely recognizing the hide-event when switching virtual desktops as a close which would result in windows being seen as new when switching back to that virtual desktop, repositioning the windows again and possibly differently.|
|`sendMonitorRetile`|Specify the delay to wait before retiling a window's new monitor a second time. Because when sending a window to another monitor, the first shown-event is apparently that early that other winapi functions for sizing and positioning don't yet work correctly when dpi changes are involved.|
|`pinnedWindowFocused`|....|
|`onDisplayChange`|Specify the delay to wait before windows are retiled when dis-/ connecting monitors. Again, a smaller values result in snappier behaviour, but since it takes some time for message propagation and windows to react to the display-change it could result in incorrect window sizing and positioning.|

### showPopup

Callback that gets called to show popup messages. `opts.activeMonitor` is the index of the current monitor (from left to right).

### focusIndicator

See [FocusIndicator](FocusIndicator).

## AHK Groups

There are three ahk window-groups:

```ahk
GroupAdd("MIGURU_DECOLESS", criteria)
GroupAdd("MIGURU_IGNORE", criteria)
GroupAdd("MIGURU_AUTOFLOAT", criteria)
```

1. Explicitly handle and tile windows that have no title bar like e.g. alacritty or qutebrowser and would get ignored otherwise.
2. New windows that match an entry won't be picked up but ignored. So they are neither moved/resized nor focused with `mwm.Do("focus-window", ...)`.
1. Float all new windows that match an entry. Floating windows won't get positioned or resized automatically like tiled windows. However, they can be set to be always on top with `floatingAlwaysOnTop` and they come after the tiled ones when iterating through the windows with `mwm.Do("focus-window", ...)`.
