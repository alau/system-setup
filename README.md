# System Setup

Ansible to set up my systems.

## Installation

Set up github ssh key access

```zsh
sudo dnf install ansible
ansible-playbook --ask-become-pass setup.yaml
chezmoi init --source ~/repos/dotfiles/main --apply
```

The playbook clones the dotfiles as a bare repo at `~/repos/dotfiles/.git`
with a `main` worktree, which chezmoi applies. `chezmoi init` asks
questions, so it is run by hand. To move a machine set up with the old
`~/.local/share/chezmoi` source directory, follow the migration steps in the
[dotfiles README](https://github.com/alau/dotfiles#migrating-an-existing-machine).
