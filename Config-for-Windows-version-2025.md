## Using Nushell for default terminal
```sh
scoop install nu
```

Have 2 file config in Nushell:
- `# ${UserConfigDir}/nushell/config.nu`
- `# ${UserConfigDir}/nushell/env.nu`

### Add Nushell to terminal
Add profile to `settings.json`:
```json
{
    "colorScheme": "One Half Dark",
    "commandline": "%UserProfile%\\scoop\\apps\\nu\\current\\nu.exe",
    "guid": "{ab22e547-e71b-5ac8-b09c-8e9821e3d627}",
    "icon": "https://www.nushell.sh/icon.png",
    "name": "Nushell"
},
```

## Starship
```
winget install starship
```
Add this line to end of file `config.nu` [(source)](https://starship.rs/guide/#:~:text=mkdir%20(%24nu.data%2Ddir%20%7C%20path%20join%20%22vendor/autoload%22)%0Astarship%20init%20nu%20%7C%20save%20%2Df%20(%24nu.data%2Ddir%20%7C%20path%20join%20%22vendor/autoload/starship.nu%22)):
```shell
mkdir ($nu.data-dir | path join "vendor/autoload")
starship init nu | save -f ($nu.data-dir | path join "vendor/autoload/starship.nu")
```

### Turn off the right prompt

Unless `starship.toml` defines a `right_format`, `starship prompt --right` returns an empty
string. The generated `starship.nu` still spawns `starship.exe` once per prompt to ask for it
(plus a `job list` call, since starship 1.26), and that closure is the one that prints:

```
Error: nu::shell::error

  x Operation interrupted
    ,-[.../vendor/autoload/starship.nu:29:27]
```

It shows up when Ctrl+C arrives while the prompt is still rendering: the interrupt kills the
closure, nushell reports it, then falls back to its built-in date/time right prompt (that stray
timestamp on the right is the fallback, not starship).

Do not fix this by editing `vendor/autoload/starship.nu`, because the `starship init nu | save -f`
line above rewrites that file on every startup. Nushell loads **user autoload after vendor
autoload**, so put the override there instead:

`# ${UserConfigDir}/nushell/autoload/10-starship-prompt-overrides.nu`
```shell
$env.PROMPT_COMMAND_RIGHT = ""
```

Assign a plain `""`. If the variable is unset instead, nushell falls back to that same default
date/time right prompt.

## Zoxide (smart cd)
```
winget install ajeetdsouza.zoxide
```
Add config to `env.nu`:
```
zoxide init nushell | save -f ~/.zoxide.nu
```
Then add to `config.nu`:
```
source ~/.zoxide.nu
```

## Carapace (auto-completion)
[Installation](https://carapace-sh.github.io/carapace-bin/install.html#winget):
```
winget install -e --id rsteube.Carapace
```

[Config](https://carapace-sh.github.io/carapace-bin/setup.html#nushell)  
Add config to `env.nu`:
```bash
$env.CARAPACE_BRIDGES = 'zsh,fish,bash,inshellisense' # optional
mkdir $"($nu.cache-dir)"
carapace _carapace nushell | save --force $"($nu.cache-dir)/carapace.nu"
```

Then add to `config.nu`:
```
source $"($nu.cache-dir)/carapace.nu"
```

## Fzf - Fuzzy Finder
```
winget install fzf
```