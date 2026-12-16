The hidden `completions` command generates a shell-specific script locally. It works before login. Run `shortcut completions --help` to list supported shells.

Pick the instructions for your shell. The redirects below replace the generated file each time. Keep hand-written configuration in your shell startup file.

## Bash

For a session with Bash completion support, try the script immediately.

```bash
source <(shortcut completions bash)
```

For future sessions using `bash-completion`, generate the per-user file.

```sh
mkdir -p ~/.local/share/bash-completion/completions
shortcut completions bash > ~/.local/share/bash-completion/completions/shortcut
```

## Zsh

```sh
mkdir -p ~/.zfunc
shortcut completions zsh > ~/.zfunc/_shortcut
```

In `~/.zshrc`, put the first line before the code that runs `compinit`. If a framework already starts completions, use just that first line.

```zsh
fpath=(~/.zfunc $fpath)
autoload -Uz compinit
compinit
```

## Fish

```fish
mkdir -p ~/.config/fish/completions
shortcut completions fish > ~/.config/fish/completions/shortcut.fish
```

## PowerShell and Elvish

Generate the script for your shell. Review it before loading it from your profile.

```powershell
shortcut completions powershell | Set-Content -Encoding utf8 ./shortcut-completions.ps1
. ./shortcut-completions.ps1
```

```elvish
shortcut completions elvish > shortcut-completions.elv
```

## Check the result

Open a new terminal, type `shortcut story ` with the trailing space, then press Tab. You should see choices such as `list`, `create`, and `update`. If an option is missing, check `shortcut story update --help` and regenerate the script with the version you use.

[Getting started](https://github.com/MrFrydae/Shortcut-CLI/wiki/Getting-Started) · [Command reference](https://github.com/MrFrydae/Shortcut-CLI/wiki/Command-Reference)
