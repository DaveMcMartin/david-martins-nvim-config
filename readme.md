# David Martins Neovim Config

> [!NOTE]
> I no longer use Neovim — I've switched to Vim. My current config lives in my [dotfiles](https://github.com/DaveMcMartin/dotfiles).

My neovim config.

## Installation

### Prerequisites

#### macOS

```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required tools
brew install neovim ripgrep git

# Optional
brew install lazygit fd fzf
```

#### Linux (Arch)

```bash
sudo pacman -S neovim ripgrep git

# Optional
sudo pacman -S lazygit fd fzf
```

### Setup Neovim Config

1. **Clone or link the config**:

```bash
git clone https://github.com/DaveMcMartin/david-martins-nvim-config.git ~/.config/nvim
```

2. **First Launch**:

```bash
# Start neovim - it will automatically load plugins from pack/plugins/start
nvim
```
## Architecture

This config uses **native Vim pack** for plugin management:

- Plugins are stored in `pack/plugins/start/`
- Each plugin is a git submodule or cloned repository
- Configuration is organized in `lua/david/` directory:
  - `core/` - Core settings and keymaps
  - `plugins/` - Plugin configurations organized by category

## Troubleshooting

### Plugins not loading

- Ensure all submodules are initialized: `git submodule update --init --recursive`
- Check that plugins are in `pack/plugins/start/` directory

### LSP not working

- Run `:Mason` to install language servers
- Verify language server is installed: `:MasonToolsInstall`

### Telescope not finding files

- Ensure `ripgrep` is installed
- Check $PATH includes ripgrep location

