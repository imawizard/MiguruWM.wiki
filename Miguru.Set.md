### Layout

Sets the layout of a monitor's workspace.  
Possible values for `workspace` and `workspace.anchor` (besides indices) are:
- `"current"`
- `"mru"`
- `"next"`
- `"previous"`
- `"first"`
- `"last"`

```ahk
mwm.Set("layout", { workspace: 1, value: "fullscreen" })
mwm.Set("layout", { workspace: "first", value: "fullscreen" })
mwm.Set("layout", { workspace: { anchor: "first", offset: 0 }, value: "fullscreen" })
```

### Master count

Puts less or more windows in the master pane.

```ahk
mwm.Set("master-count", { workspace: 1, value: 2 })
mwm.Set("master-count", { workspace: 1, delta: -1 })
```

### Master size

Shrinks or expands the master pane.

```ahk
mwm.Set("master-size", { workspace: 1, value: 0.6 })
mwm.Set("master-size", { workspace: 1, delta: 0.04 })
```

### Padding

Changes the space to the border of the screen.

```ahk
mwm.Set("padding", { value: { left: 3, right: 3 } })
mwm.Set("padding", { delta: { top: -1, bottom: -1 } })
```

### Spacing

Changes the gaps between windows.

```ahk
mwm.Set("spacing", { value: 3 })
mwm.Set("spacing", { delta: -2 })
```
