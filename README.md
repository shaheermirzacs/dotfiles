# Dotfiles

Zsh and development tools for macOS, Arch Linux, and glibc-based amd64 or
arm64 Linux hosts with apt or dnf. Start with Git and SSH access to this repo.

## Install

With [chezmoi](https://www.chezmoi.io/) installed, run the following.
On Arch, install it first with `sudo pacman -S --needed chezmoi`.

```sh
chezmoi init --apply git@github.com:shaheermirzacs/dotfiles.git
```

On other hosts you can install chezmoi and apply in one step.

```sh
sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply git@github.com:shaheermirzacs/dotfiles.git
```

Test `zsh -l` before closing your current session. If needed, run
`chsh -s "$(command -v zsh)"` and log back in. Ghostty, Zed, and new tmux
servers inherit the login shell. Existing Bash files and history stay intact.

## Update

Run `chezmoi update` to pull and apply changes. For local edits, preview with
`chezmoi diff` and run `chezmoi apply`. Chezmoi is configured to commit and
push changes made through commands like `chezmoi add` and `chezmoi edit`.
Commit and push direct edits to the source directory yourself.

Edit `.chezmoidata/packages.yaml` to change the package lists.

- **macOS** uses Homebrew Bundle with `--no-upgrade`.
- **Arch** uses pacman and downloads fzf-tab. If another command owns
  `task`, use `go-task` for Taskfiles.
- **Other Linux hosts** use apt or dnf plus pinned downloads from
  `.chezmoiexternal.yaml.tmpl`. Update each version and both architecture
  checksums together.

## Troubleshooting

- If Linux needs system packages, run `chezmoi apply` with sudo available
  to your account, or have an administrator install the packages and retry.
  Run chezmoi as your own user.
- The first Arch migration backs up an existing `~/.zshrc` under
  `~/.before-chezmoi.*`. It moves standalone Astral binaries and their
  receipt there after verifying pacman's `uv` and `uvx`.
- Git signs commits with 1Password on macOS. On Linux, make sure your SSH
  agent has the configured signing key.
