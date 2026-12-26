# vagrant-claude-wrapper

A Vagrant config that runs a coding agent in an isolated VM ("paranoid
mode"): it spins up an Ubuntu 24.04 VM, configures it with the agent
tooling, and gives the VM access to the current host directory only —
nothing else on the machine. It also copies in the current user's SSH keys
and git config. Based on an idea by Emil Burzo.

## Key facts
- Only three files matter: `Vagrantfile`, `README.md`, and this
  `AGENTS.md`. Edit the `Vagrantfile` to change what the VM gets.
- Host needs VirtualBox and Vagrant (`brew install virtualbox vagrant --cask`
  on macOS, `apt install virtualbox vagrant` on Ubuntu/Debian).
- The first `vagrant up` takes a few minutes: image download, provisioning,
  Ubuntu updates.
- An Anthropic subscription requires a one-time login inside the VM.

## Commands
```bash
vagrant up        # start and provision the VM
vagrant ssh       # enter; the agent starts from the working directory
vagrant halt      # stop the VM
```
