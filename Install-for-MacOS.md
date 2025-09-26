## Install Plugins & Tools

```sh
# Oh My Zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# Zsh plugins
brew install zsh-autosuggestions
brew install zsh-syntax-highlighting
brew install zsh-completions

# Node version manager
brew install nvm

# Prompt
brew install starship

# Navigation & search
brew install zoxide
brew install fzf
brew install ripgrep
brew install fd

# File utils
brew install eza
brew install bat

# History manager
curl --proto '=https' --tlsv1.2 -LsSf https://setup.atuin.sh | sh
```

### Update `.zshrc`

```sh
# --- Oh My Zsh ---
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="robbyrussell"

plugins=(
  git
)

source $ZSH/oh-my-zsh.sh

# --- Zsh Plugins (brew) ---
source $(brew --prefix)/share/zsh-autosuggestions/zsh-autosuggestions.zsh
source $(brew --prefix)/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh

# --- zsh-completions with cache ---
if type brew &>/dev/null; then
  FPATH=$(brew --prefix)/share/zsh-completions:$FPATH
  autoload -Uz compinit
  zstyle ':completion:*' use-cache on
  zstyle ':completion:*' cache-path ~/.zsh/cache
  compinit
fi

# --- NVM (lazy load for performance) ---
export NVM_DIR="$HOME/.nvm"
lazy_nvm() {
  unset -f node npm npx nvm
  [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
}
node() { lazy_nvm; node "$@"; }
npm()  { lazy_nvm; npm "$@"; }
npx()  { lazy_nvm; npx "$@"; }
nvm()  { lazy_nvm; nvm "$@"; }

# --- fzf ---
[ -f ~/.fzf.zsh ] && source ~/.fzf.zsh

# --- zoxide ---
eval "$(zoxide init zsh)"

# --- Atuin (better history) ---
if command -v atuin &> /dev/null; then
  eval "$(atuin init zsh)"
fi

# --- Starship Prompt ---
eval "$(starship init zsh)"
```

## Install Themes
Using iterm2  
Download theme [catppuccin](https://github.com/catppuccin/iterm/tree/main/colors): [Download](https://raw.githubusercontent.com/catppuccin/iterm/main/colors/catppuccin-frappe.itermcolors)  
Font [Monaspace Mono](https://github.com/githubnext/monaspace): [Download](https://github.com/githubnext/monaspace/releases/download/v1.301/monaspace-nerdfonts-v1.301.zip)

Goto Settings -> Profiles -> Window -> Style: No Title Bar


