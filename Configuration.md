Neovide supports settings via global variables with a neovide prefix. They enable configuring many parts of the editor and support dynamically changing them at runtime.

# Functionality

## Refresh Rate

```
let g:neovide_refresh_rate=140
```

Setting `g:neovide_refresh_rate to a positive integer will set the refresh rate of the app. This is limited by the refresh rate of your physical hardware, but can be lowered to increase battery life.

## Transparency

```
let g:neovide_transparency=0.8
```

[[https://github.com/Kethku/neovide/blob/master/assets/Transparency.png]]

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

# Cursor Settings

## Animation Length

[[https://github.com/Kethku/neovide/blob/master/assets/ShortCursorAnimationLength.gif]]
[[https://github.com/Kethku/neovide/blob/master/assets/LongCursorAnimationLength.gif]]

```
let g:neovide_cursor_animation_length=0.13
```

Setting `g:neovide_cursor_animation_length` determines the time it takes for the cursor to complete it's animation in seconds.

## Animation Trail Length

[[https://github.com/Kethku/neovide/blob/master/assets/ShortCursorTrailLength.gif]]
[[https://github.com/Kethku/neovide/blob/master/assets/LongCursorTrailLength.gif]]

```
let g:neovide_cursor_trail_length=0.8
```

Setting `g:neovide_cursor_trail_length` determines how much the trail of the cursor lags behind the front edge.

# Cursor Particles

There are a number of vfx modes you can enable which produce particles behind the cursor. These are enabled by setting `g:neovide_cursor_vfx_mode` to one of the following constants.

## Railgun

[[https://github.com/Kethku/neovide/blob/master/assets/Railgun.gif]]

```
let g:neovide_cursor_vfx_mode = "railgun"
```

## Torpedo

[[https://github.com/Kethku/neovide/blob/master/assets/Torpedo.gif]]

```
let g:neovide_cursor_vfx_mode = "torpedo"
```

## Pixiedust

[[https://github.com/Kethku/neovide/blob/master/assets/Pixiedust.gif]]

```
let g:neovide_cursor_vfx_mode = "pixiedust"
```

## Sonic Boom

[[https://github.com/Kethku/neovide/blob/master/assets/Sonicboom.gif]]

```
let g:neovide_cursor_vfx_mode = "sonicboom"
```

## Ripple

[[https://github.com/Kethku/neovide/blob/master/assets/Ripple.gif]]

```
let g:neovide_cursor_vfx_mode = "ripple"
```

## Wireframe

[[https://github.com/Kethku/neovide/blob/master/assets/Wireframe.gif]]

```
let g:neovide_cursor_vfx_mode = "wireframe"
```
