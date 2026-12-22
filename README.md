# Provisioning
```sh
ansible-galaxy collection install --upgrade --requirements-file ~/.dotfiles/provisioning/requirements.yml
ansible-playbook ~/.dotfiles/provisioning/main.yml
```

## Ollama on macOS

Provisioning starts Ollama through Homebrew as the current user and registers
it to start at login. Models load on demand. To stop the service and disable
autostart, set `macbook_ollama_autostart_enabled: false` in
`provisioning/host_vars/localhost/macos.local.yml` and rerun provisioning.
The formula and downloaded models stay installed.

# Dotfiles
## Requirements
* Antidote (zsh plugin manager)
## Description
 * Atuin is used for command history and synchronization alongside standard ZSH
 shell history

## Zsh configuration

Zsh reads `~/.zshenv` first. This file exports
`ZDOTDIR="$HOME/.config/zsh"`, so the remaining startup files are installed
under `~/.config/zsh`:

| Startup file | Location |
|--------------|----------|
| `.zshenv` | `~/.zshenv` |
| `.zprofile` | `~/.config/zsh/.zprofile` |
| `.zshrc` | `~/.config/zsh/.zshrc` |

Machine-specific environment variables can be placed in `~/.zshenv.local`.
This local file is sourced by `.zshenv` and is not managed by this repository.

## Usage
[dotbot](https://github.com/anishathalye/dotbot)

# OS X
https://holmberg.io/moving-word-by-word-in-iterm/
https://stackoverflow.com/a/71337138
https://github.com/junegunn/fzf/issues/164
