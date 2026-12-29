# My Neovim config

Neovim config based on [MiniMax]

## Install

> Requirements: Neovim latest version or nightly. See [MiniMax requirements]
>
> Always review the code before trying a configuration.

Clone the repository:

```sh
git clone https://github.com/abeldekat/nvim ~/.config/nvim-ak
```

Open Neovim and install the plugins:

```sh
NVIM_APPNAME=nvim-ak nvim
```

Remove the config:

```sh
rm -rf ~/.local/share/nvim-ak ~/.local/state/nvim-ak ~/.cache/nvim-ak
rm -rf ~/.config/nvim-ak
```

## Structure

See [MiniMax]. However, in case the `setup` of a plugin is customized,
the corresponding code will be written in a dedicated lua module.

## Workflow

- Leader: `space`
- Main plugins: [mini.visits], [mini.files], [mini.pick], [mini.jump2d]
- Menu: [mini.clue]

### FilesClued

MiniClue shows bookmarks from MiniFiles using internal module [akextra.files_clued]

### FilesLayout

Layouts and a full-screen toggle for [mini.files] using internal module [akextra.files_layout]

### PickHinted

Pickers from [mini.pick] can display hints using internal module [akextra.pick_hinted]

### Kitty

- Custom [kitty-sessionizer]
- Kitty sessions at the top of the screen
- Most mappings use tmux bindings: `ctrl space`
- navigation:
  - `kitty-sessionizer`: leader h
  - existing sessions: leader k
  - alternate session: leader j
  - alternate tab: leader l
  - switch window: leader o

## UI

- `mini.statusline`, no colors, except on:
  - mode other than normal
  - macro recording
  - tab-page is not the first

Change color:

- on each startup, see [scripts], `vim_menu_owns`
- mini.pick, `leader f T`
- change the variant of the current theme using [leader o c]

Script `vim_menu_owns` writes to `lua.ak.colors`.
Ignore the changes to that file:

```sh
git update-index --assume-unchanged lua/ak/colors.lua
```

## Mini

Relevant discussions:

- [MiniClue: Show bookmarks and `g` clues from MiniFiles](https://github.com/nvim-mini/mini.nvim/discussions/2531)
- [Traverse styles in MiniFiles](https://github.com/nvim-mini/mini.nvim/discussions/2448)
- [MiniNotify replacing fidget](https://github.com/nvim-mini/mini.nvim/discussions/1602).
- [Augment pickers with labels and hotkeys](https://github.com/nvim-mini/mini.nvim/discussions/1109).

## Environment

[arch linux](https://archlinux.org/)
[awesome](https://github.com/abeldekat/awesome)
[kitty](https://github.com/abeldekat/kitty)
[zsh](https://github.com/abeldekat/zsh)
[scripts](https://github.com/abeldekat/scripts)

## Acknowledgements

This config is based on [MiniMax].
Additionally, code and ideas have been used from the following sources:

- [nvim](https://github.com/echasnovski/nvim) `@echasnovski`
- [nvim](https://github.com/pkazmier/nvim) `@pkazmier`
- [mini.nvim discussions](https://github.com/nvim-mini/mini.nvim/discussions)

[scripts]: https://github.com/abeldekat/scripts
[kitty-sessionizer]: https://github.com/abeldekat/scripts/blob/main/kitty_sessionizer_owns
[leader o c]: plugin/29_colors.lua
[MiniMax]: https://github.com/nvim-mini/MiniMax
[MiniMax requirements]: https://github.com/nvim-mini/MiniMax?tab=readme-ov-file#software
[mini.files]: https://github.com/nvim-mini/mini.files
[mini.jump2d]: https://github.com/nvim-mini/mini.jump2d
[mini.pick]: https://github.com/nvim-mini/mini.pick
[mini.visits]: https://github.com/nvim-mini/mini.visits
[mini.clue]: https://github.com/nvim-mini/mini.clue
[akextra.files_clued]: lua/akextra/files_clued.lua
[akextra.files_layout]: lua/akextra/files_layout.lua
[akextra.pick_hinted]: lua/akextra/pick_hinted.lua
