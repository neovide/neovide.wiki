Commonly asked questions, or just explanations/elaborations on stuff.

## How do I set the font/scale the UI size?

This is handled through the `guifont` option, settable through Neovim. It's technically documented in `:h guifont` (type this in Neovim), though some things are misleading there, so here we do what's discouraged and try to document it ourselves:

- The basic format is `Font_name,Another_font,Oh_look_a_font:option1:option2`. You can use arbitrarily many "font fallbacks" (`Another_font` and `Oh_look_a_font` "help out" if `Font_name` doesn't define a character), and arbitrarily many options. Though please note that _first_ all fonts are defined, _then_ all options, the options apply "globally".
- Use `:set guifont=*` to open up a window showing what fonts are accessible by Neovide, hit `Enter` on one to apply it **temporarily**.
- Spaces (` `) in the font name are a bit difficult to write, either use underscores (`_`) or escape them (`\ `).
- The font options Neovide supports at the moment are:
		- `hXX` — Set the font size to `XX`, can be any (even non-two-digit) number or even a floating point number.
		- `b` — Sets the font **bold**.
		- `i` — Sets the font _italic_.

By the way, the default font used is Fira Code at size 14.
