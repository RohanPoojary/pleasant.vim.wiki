Welcome to the pleasant.vim wiki!

# Introduction
Pleasant is just yet another Vim scheme. It is mainly inspired by [nord](https://github.com/arcticicestudio/nord-vim). Hence it has a darkish nord touch to it.



Pleasant tries to represent the pleasant color scheme of a nightly beach. The colors have been picked from basic color theory & tweaked using [Lab](https://www.wikiwand.com/en/CIELAB_color_space) to maintain proper luminosity & color difference. May not be as meticulously tweaked as [solarized](https://github.com/altercation/vim-colors-solarized).

# Motivation
To be honest, There's no particular reason as I still love [nord](https://github.com/arcticicestudio/nord-vim) & [gruvbox](https://github.com/morhetz/gruvbox). The main reason would be that, I wanted a calm color scheme  and for me calmness is beach particularly at night. As most of my productive work happens at night, Hence wanted to create a dark scheme for the same purpose.

I believe color schemes are should be as personal as our `vimrc`. Hence, I will be writing a medium post soon on the in-depth process on how the color scheme was built.

***

# Palette
The palette just consists of 10 main colors.  The 5 background colors serve as highlights for git-diffs, errors, etc.

The main colors.

* Foreground / White: `#BCC7D8`, `Lab: 80, 0,  -10`.
* Background / Black: `#1C2633`, `Lab: 15, 0, -10`.
* Mud (Red): `#D57380`, `Lab: 60, 40, 10`.
* Sand (Yellow): `#B2885C`, `Lab: 60, 10, 30`.
* Sand Light (Orange): `#E49B4F`, `Lab: 70, 20, 50`.
* Weeds (Green): `#8BB85F`, `Lab: 70, -30, 40`.
* Ocean (deep blue): `#7196A1`, `Lab: 60, -10, -10`.
* Ocean Light (Cyan): `#7DB2CE`, `Lab: 70, 10, -20`.
* Pebble (Pink / Magenta): `#CE9EAB`, `Lab: 70, 20, 0`.

Mono chromes
* Background-Light (Deep Grey): `#323B4A`, `Lab: 25, 0, -10`.
* Background-Lighter (Grey): `#495262`, `Lab: 35, 0, -10`.

Color Backgrounds
* Red Background: `#640623`, `Lab: 20, 40, 10`.
* Orange Background: `#552200`, `Lab: 20, 20, 50`.
* Yellow Background: `#472900`, `Lab: 20, 10, 30`.
* Blue Background: `#2E2C4D`, `Lab: 20, 10, -20`.
* Green Background: `#2E2C4D`, `Lab: 20, -30, 40`.

***

# Expectations

Below are the points on which colors are assigned.

* `Black` is used as Background color. Although this is blueish black.
* `White` is used as Foreground color.
* `Mud / Red` is used for `Keywords` & `Operators`, thereby giving a sense of the code structure.
* `Sand / Deep Yellow` is used for `Strings`.
* `Sand Light / Orange` is used for `Functions`. Hence serves as logical markers in a code.
* `Weeds / Green` is used for special characters, Ex: `::` in Rust, `%s` in string placeholders, etc.
* `Ocean / Deep Blue` is used for `Function Calls` & `Types`. This constitutes the majority of a code block apart from normal text.
* `Ocean Light / Cyan` is used for builtin functions, macros, etc. Basically anything language level.
* `Pebble / Magenta` is used for `Constants`, `Numerals` & `Characters`.
* `Background Light / Deep Grey` is used for any pop-up / suggestion box. As it is closer to Background color.
* `Background Lighter / Grey` is used for `Comments` & `Line numbers`.

Below are the purposes of background colors.
* `Red Background` is used as background for `Error Highlights` & `Git Delete Section`.
* `Orange Background` is used as background for `Warning Highlights` & `Git Changed Text`.
* `Yellow Background` is used as background for `Info Highlights`.
* `Blue Background` is used as background for `Hint Highlights` & `Git Changed Section`.
* `Green Background` is used as background for `Git Add Section`.