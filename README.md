# IBM1970 Desktop Theme

[![Test](https://github.com/andornaut/ibm1970-desktop-theme/actions/workflows/test.yml/badge.svg)](https://github.com/andornaut/ibm1970-desktop-theme/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/license/MIT)

An IBM and 1970s inspired desktop theme.

![screenshot](./screenshot-2022-04-09.png)

This theme is implemented as several distinct yet coordinated customizations of Linux and macOS applications.

Example usage: [andornaut/dotfiles#5c99724](https://github.com/andornaut/dotfiles/tree/5c99724568121499b0be5b51fde9f9bc26e1cdfd)

## Wallpaper

[A photograph of an IBM Data Center](https://ibm-1401.info/IBM1401_ArchivePics.html) by George Dunbar who was a photographer for IBM Canada from 1957 to 1989.

- [Original](https://ibm-1401.info/Toronto-KingSt-Datacenter-1.jpg)
- [16x10](./wallpaper/ibm1970-16x10.png)
- [21x9](./wallpaper/ibm1970-21x9.png)

## Alacritty

[Alacritty](https://github.com/alacritty/alacritty) is a cross-platform terminal emulator.

- [alacritty.yml](https://github.com/andornaut/dotfiles/blob/5c99724568121499b0be5b51fde9f9bc26e1cdfd/%24HOME/.config/alacritty/alacritty.yml#L63)

## bspwm

[bspwm](https://github.com/baskerville/bspwm) is a tiling window manager.

- [bspwmrc](https://github.com/andornaut/dotfiles/blob/5c99724568121499b0be5b51fde9f9bc26e1cdfd/%24HOME/.config/bspwm/bspwmrc#L27)

## Dunst

[Dunst](https://github.com/dunst-project/dunst) is a notification daemon.

- [dunstrc](https://github.com/andornaut/dotfiles/blob/5c99724568121499b0be5b51fde9f9bc26e1cdfd/%24HOME/.config/dunst/dunstrc#L248)

## ElKowars wacky widgets (EWW)

[Eww](https://github.com/elkowar/eww) is a desktop bar

- [~/.config/eww/](https://github.com/andornaut/dotfiles/tree/5c99724568121499b0be5b51fde9f9bc26e1cdfd/$HOME/.config/eww)

## Home Assistant

[Home Assistant](https://www.home-assistant.io/) is an automation platform.

- [homeassistant-ibm1970-theme](https://github.com/andornaut/homeassistant-ibm1970-theme)

## iterm2

[iTerm2](https://iterm2.com/) is a terminal emulator for macOS.

- [ibm1970.itermcolors](./iterm2/ibm1970.itermcolors)

## macOS menubar

1. Install [ChangeMenuBarColor](https://github.com/igorkulman/ChangeMenuBarColor)
1. `ChangeMenuBarColor SolidColor 9c9977 --all-displays`

## Rofi

[Rofi](https://github.com/davatorium/rofi) is an application launcher and window switcher.

- [themes/ibm1970.rasi](https://github.com/andornaut/dotfiles/blob/5c99724568121499b0be5b51fde9f9bc26e1cdfd/%24HOME/.config/rofi/themes/ibm1970.rasi)

## tmux

[tmux](https://github.com/tmux/tmux/wiki) is a terminal multiplexer.

- [.tmux.conf](https://github.com/andornaut/dotfiles/blob/5c99724568121499b0be5b51fde9f9bc26e1cdfd/%24HOME/.tmux.conf#L91)

## vim

[vim](https://www.vim.org/) is a text editor.

- [.vimrc](https://github.com/andornaut/dotfiles/blob/5c99724568121499b0be5b51fde9f9bc26e1cdfd/%24HOME/.vimrc#L14)

## Visual Studio Code

[Visual Studio Code](https://code.visualstudio.com/) is a code editor.

- [vscode-ibm1970-theme](https://github.com/andornaut/vscode-ibm1970-theme)

## Development

Checks require Make and Docker. Project-owned stock image phases live in
`tests/container/`. Native checks use the declared runtime; Markdown and
ShellCheck use separate pinned images. Each phase uses project source and disposable scratch storage.

```bash
make check
```

The full gate runs the declared lint checks and a Prettier format check. No test suite or build is declared.
