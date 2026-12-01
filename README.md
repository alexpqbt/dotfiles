# dotfiles

Personal configuration files for a Linux desktop (X11) plus Neovim.

## Contents

| Directory    | Program                                                      | Install path              |
| ------------ | ------------------------------------------------------------ | ------------------------- |
| `alacritty/` | [Alacritty](https://alacritty.org) terminal                  | `~/.config/alacritty/`    |
| `gtk-3.0/`   | GTK 3 (VTE terminal padding)                                 | `~/.config/gtk-3.0/`      |
| `nvim/`      | [Neovim](https://neovim.io)                                  | `~/.config/nvim/`         |
| `polybar/`   | [Polybar](https://github.com/polybar/polybar) status bar     | `~/.config/polybar/`      |
| `rofi/`      | [Rofi](https://github.com/davatorium/rofi) launcher + themes | `~/.config/rofi/`         |

## Install

Clone the repo and symlink each directory into `~/.config`:

```sh
git clone https://github.com/alexpqbt/dotfiles.git ~/dotfiles
cd ~/dotfiles
for d in alacritty gtk-3.0 nvim polybar rofi; do
    ln -sfn "$PWD/$d" "$HOME/.config/$d"
done
```

Back up any existing directories in `~/.config` first; `ln -sfn` does not replace a real directory.

## Details

### Alacritty

- Font: Geist Mono, size 11
- 42px padding (dynamic), 95% opacity
- Custom dark color scheme with pink/purple/blue accents

### GTK 3

Adds 32px inner padding to VTE-based terminals (GNOME Terminal, etc.).

### Neovim

Single-file config in `nvim/init.lua`. Requires **Neovim 0.12+** (uses the built-in `vim.pack` plugin manager and `vim.lsp.enable`).

Plugins:

- [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)
- [mason.nvim](https://github.com/mason-org/mason.nvim) — LSP server installer
- [oil.nvim](https://github.com/stevearc/oil.nvim) — file explorer (replaces netrw)
- [vague.nvim](https://github.com/vague-theme/vague.nvim) — colorscheme, transparent background
- [mini.align](https://github.com/nvim-mini/mini.align) — text alignment

LSP servers enabled: `emmylua_ls` (Lua), `clangd` (C/C++). Install them via `:Mason` or system packages. Completion uses built-in `vim.lsp.completion` with autotrigger.

Leader is `<Space>`.

| Key                 | Mode   | Action                                 |
| ------------------- | ------ | -------------------------------------- |
| `-`                 | n      | Open Oil in current window             |
| `<Leader>e`         | n      | Open Oil in a split                    |
| `<Leader>w` / `q`   | n      | Write / quit                           |
| `<Leader>r`         | n      | Start a `:!` shell command             |
| `<Leader>p`         | x      | Paste without overwriting the register |
| `<Leader>d`         | n, v   | Delete to the black-hole register      |
| `<Leader>bn` / `bp` | n      | Next / previous buffer                 |
| `<C-h/j/k/l>`       | n      | Move between windows                   |
| `<A-j>` / `<A-k>`   | n, v   | Move line(s) down / up                 |
| `J`                 | n      | Join lines, keep cursor position       |
| `<F5>`              | n      | `:make run` and open quickfix          |
| ``<Leader>` ``      | n      | Terminal in a bottom split             |
| `<Leader><Esc>`     | t      | Exit terminal mode                     |
| `<C-Space>`         | i      | Trigger LSP completion                 |

Commands:

- `:CloseHiddenBuffers` — delete all loaded buffers not shown in a window (skips buffers with unsaved changes).

Notable options: 4-wide hard tabs, relative line numbers, system clipboard (`unnamedplus`), soft wrap with `linebreak`/`breakindent`, `scrolloff=10`, `_` removed from `iskeyword`.

### Polybar

Bar named `pinkcore`, font Geist Mono 9, IPC enabled.

- Left: workspaces, window title
- Right: filesystem (`/`), volume (PulseAudio), RAM, CPU, Wi-Fi, Ethernet, clock

Start with:

```sh
~/.config/polybar/launch.sh
```

The script quits running bars via `polybar-msg` and logs to `/tmp/pinkcore.log`.

`config.ini.bak` is an older version of the config, kept for reference.

### Rofi

`config.rasi` uses `combi` mode (window, drun, run) with the `squared-material-pink` theme.

Themes (`squared-material-pink`, `squared-material-red`) are by [Newman Sanchez](https://github.com/newmanls) and live in `rofi/themes/`. Only `squared-material-pink` is referenced by `config.rasi`.

Power menu scripts in `rofi/bin/` are from [rofi-power-menu](https://github.com/jluttine/rofi-power-menu):

```sh
rofi -show power-menu -modi power-menu:~/.config/rofi/bin/rofi-power-menu
```

`dmenu-power-menu` requires `rofi-script-to-dmenu`.

## Dependencies

- Fonts: Geist Mono; a Nerd Font for the power-menu icons
- Neovim 0.12+, git (for `vim.pack`)
- Alacritty, Polybar, Rofi
