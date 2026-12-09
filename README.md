# dotfiles-ansible

Ansible playbooks for setting up my machines. Not really dotfiles anymore, more like setting up a bunch of machines the way I like to use them, but anyway🤷

## Playbooks

| Playbook | Run on | Purpose |
|---|---|---|
| `cachyos.yml` | CachyOS host | Post-install configuration |
| `kali-vm.yml` | VirtualBox host | Prepare an imported Kali VM and copy the guest playbook |
| `kali.yml` | Kali guest | Configure Kali (copied to the VM as `kali.yml`) |

## CachyOS manual configurations

- [hyprland docs monitor](https://wiki.hypr.land/configuring/core/monitors/)

Adjust monitor configuration to current setup in `~/.config/hypr/config/monitors.lua` according to docs.

Set variable `PRIMARY_MONITOR` in `~/.config/hypr/config/variables.lua` if necessary.

## Setting up Kali VM

### 1. Manual: download and import the image

- [Download](https://www.kali.org/get-kali/#kali-virtual-machines)
- Extract and **Open** ".vbox"-file in virtualbox

### 2. Host: configure VirtualBox

This will configure the VM to my default preferences with resources and shared folders etc.

```sh
ansible-playbook kali-vm.yml
```

Defaults can be overridden, for example:

```sh
ansible-playbook kali-vm.yml -e kali_vm_cpus=2 -e kali_vm_memory=4096
```

Adapter 2 is attached to the first available host-only interface; one is
created if none exists. To use a different interface:

```sh
vboxmanage list hostonlyifs
ansible-playbook kali-vm.yml -e kali_hostonly_iface=vboxnet1
```

The selected interface must exist, otherwise the VM fails to start with
`Nonexistent host networking interface`.

### 3. Guest: run the Kali playbook

- Start VM
- Default credentials: `kali:kali`

```sh
sudo apt update && sudo apt install -y ansible
ansible-playbook -c local ~/shared/kali.yml --ask-become-pass
```

Run the playbook again for updating.
