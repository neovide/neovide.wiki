Neovide supports settings via global variables with a neovide prefix. They enable configuring many parts of the editor and support dynamically changing them at runtime.

## Refresh Rate

```
let g:neovide_refresh_rate=140
```

Setting `g:neovide_refresh_rate to a positive integer will set the refresh rate of the app. This is limited by the refresh rate of your physical hardware, but can be lowered to increase battery life.

## Transparency

```
let g:neovide_transparency=0.8
```

[[https://github.com/kethku/neovide/repository/blob/master/assets/Transparency.png]]

Setting `g:neovide_transparency` to a value between 0.0 and 1.0 will set the opacity of the window to that value.

## No Idle

```
let g:neovide_no_idle=v:true
```

Setting `g:neovide_no_idle` to a boolean value will force neovide to redraw all the time. This can be a quick hack if animations appear to stop too early.

## Fullscreen

```
let g:neovide_fullscreen=v:true
```

Setting `g:neovide_fullscreen` to a boolean value will set whether the app should take up the entire screen. This uses the so called "windowed fullscreen" mode that is sometimes used in games which want quick window switching.