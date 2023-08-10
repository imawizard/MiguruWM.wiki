### Tall

```ahk
tall := TallLayout({
    ;; Default options:
    displayName: "Tall",
    masterCountMax: -1,
})
```

![tall](https://user-images.githubusercontent.com/1701648/232513829-b797d47c-7d80-4b92-8af2-e840bd3ddeec.png)

### Wide

```ahk
wide := WideLayout({
    ;; Default options:
    displayName: "Wide",
    masterCountMax: -1,
})
```

![wide](https://user-images.githubusercontent.com/1701648/232513875-ab26de30-f597-48ee-9ae1-eaf2dbeff23e.png)


### Fullscreen

```ahk
fullscreen := FullscreenLayout({
    ;; Default options:
    displayName: "Fullscreen",
    nativeMaximize: false,
})
```

### Floating

```ahk
floating := FloatingLayout({
    ;; Default options:
    displayName: "Floating",
})
```

### Columns

```ahk
columns := WideLayout({
    displayName: "Columns",
    masterCountMax: 0,
})
```

![wide-4](https://user-images.githubusercontent.com/1701648/232513891-0972dd3f-0dd2-43a2-bbdd-c2f83f8d8626.png)

### Rows

```ahk
rows := TallLayout({
    displayName: "rows",
    masterCountMax: 0,
})
```
