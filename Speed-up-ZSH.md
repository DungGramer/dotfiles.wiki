1. Add the following to your `~/.zshenv`
```bash
skip_global_compinit=1
```

2. add git config
```bash
git config oh-my-zsh.hide-status 1
```

3. Lazy load NVM
Add to `~/.zshrc`
```bash
export NVM_LAZY_LOAD=true
export NVM_COMPLETION=true
```