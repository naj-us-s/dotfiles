## Installation

```bash
# Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
echo >> ~/.zprofile
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"

# Taps
brew tap FelixKratz/formulae
brew tap nikitabobko/tap

# Apps
brew install --cask nikitabobko/tap/aerospace
brew install --cask nikitabobko/tap/aerospace@0.12.0

# CLI Tools
brew install stow zoxide nvim wezterm borders sketchybar \
  zsh-syntax-highlighting zsh-autosuggestions starship \
  yazi tmux sf-symbols eza

# Search / Preview Tools
brew install fzf ripgrep fd bat exiftool ffmpeg mediainfo chafa \
  marksman rlwrap delta

# Tmux Plugin Manager
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm

# Task Manager
brew install taskwarrior-tui

# posting
curl -LsSf https://astral.sh/uv/install.sh | sh
# install Posting (will also quickly install Python 3.13 if needed)
uv tool install --python 3.13 posting
```

