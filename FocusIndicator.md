### FocusIndicator

```ahk
mwm := MiguruWM({
    focusIndicator: FocusIndicator({
        ;; Default options:
        color: "0xff0000",
        thickness: 2,
        inlay: "alwaysOnTop",
    }),
})
```

If `inlay` is false, the border is placed around the focused window, otherwise it's placed above it. "alwaysOnTop" places it above it as well, but also makes the border to stay on top.  

![FocusIndicator](https://github.com/imawizard/MiguruWM/assets/1701648/1cfd0bbe-44b2-4bad-abf7-8ca6217b87e6)

### HazeOver

```ahk
mwm := MiguruWM({
    focusIndicator: HazeOver({
        ;; Default options:
        color: "0x080808",
        transparency: 55,
    }),
})
```

![HazeOver](https://github.com/imawizard/MiguruWM/assets/1701648/4399631d-5284-424d-b022-192b27df163d)
