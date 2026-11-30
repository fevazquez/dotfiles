# Dotfiles

<div align="center">
  <img src="./assets/logo.svg" alt="dotfiles logo" width="640" />
</div>

Personal shell, terminal multiplexer, and editor configurations managed with [GNU Stow](https://www.gnu.org/software/stow/).

## Contents

| Tool | Config Path | Description |
| :--- | :--- | :--- |
| **Zsh** | `.zshrc` | Shell environment, aliases, and prompt initialization |
| **Oh My Posh** | `.config/ohmyposh/zen.toml` | Custom `zen` terminal prompt theme |
| **tmux** | `.config/tmux/tmux.conf` | Terminal multiplexer keybindings and layout settings |
| **Vim** | `.config/vim/vimrc` | Editor settings and keymappings |

## Prerequisites

1. Install **Git**, **GNU Stow**, **fzf**, **zoxide**, **figlet**, **fastfetch**, and **tmux** using appropriate package manager.
2. Install catpuccin colors for `vim`. 
```
git clone https://github.com/catppuccin/vim.git ~/.config/vim/pack/themes/start/catppuccin
```

## Installation
1. Clone the repository into your `$HOME` directory:
```
git clone git@github.com:fevazquez/dotfiles.git ~/dotfiles
cd ~/dotfiles
```

2. Create symlinks in $HOME using Stow:
```
stow .
```

(Optional) Preview changes without modifying any files using a dry run:
```
stow -nvt ~ .
```

### Managing Symlinks
1. Update symlinks after pulling new changes or adding files:
```
stow -R .
```

2. Remove symlinks cleanly from `$HOME`:
```
stow -D .
```

