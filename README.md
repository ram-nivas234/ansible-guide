# Ansible Guide for macOS and UTM

Use your Mac as the Ansible control node for six Ubuntu VMs in UTM. Run Ansible from macOS. It connects to the VMs over SSH and uses Python 3 to run modules on them.

## 1. Configuration files

| File | What it controls |
| --- | --- |
| [`ansible.cfg`](ansible.cfg) | Loads `inventory.yml` from this project, enables SSH host key checking, and sets a five-second connection timeout. |
| [`inventory.yml`](inventory.yml) | Defines the six VMs, their groups, and the login settings for the K3s workers. |
| [`playbooks/upgrade.yml`](playbooks/upgrade.yml) | Updates Ubuntu packages one VM at a time, avoids package removal, and reports pending reboots. |
| `~/.ansible.cfg` | Optional Mac-wide default that lets you run inventory commands from `~`. See the example below. |
| `~/.ssh/config` | Defines the four SSH aliases used in the inventory. See the lab entries below. |

### VM inventory

| Inventory name | Login | Address | Group |
| --- | --- | --- | --- |
| `ubuntu` | `ubuntu` | `192.168.64.21` | `standalone` |
| `agent` | `ubuntu` | `192.168.64.23` | `standalone` |
| `monitoring` | `ubuntu` | `192.168.64.24` | `standalone` |
| `k8s` | `k8s` | `192.168.64.16` | `k3s_control_plane` |
| `node1` | `k8s` | `192.168.64.17` | `k3s_workers` |
| `node2` | `k8s` | `192.168.64.18` | `k3s_workers` |

`vms` selects all six VMs. `k3s` selects `k8s`, `node1`, and `node2`. `standalone` selects `ubuntu`, `agent`, and `monitoring`. If UTM changes an IP, update the corresponding `HostName` in your SSH config or `ansible_host` in the inventory for a worker.

## 2. Set up the Mac

### Install Ansible and get the guide

With Homebrew installed, run the following on a new Mac. The repository is private, so GitHub access is required to clone it. Use the existing `~/ansible-vms` folder if you already have this setup. [Homebrew Ansible formula](https://formulae.brew.sh/formula/ansible)

```sh
brew install ansible
ansible --version
git clone https://github.com/ram-nivas234/ansible-guide.git ~/ansible-vms
cd ~/ansible-vms
```

Boot the VMs you want to manage in UTM. Each VM needs a reachable SSH server and `/usr/bin/python3`. The upgrade playbook also uses `python3-apt`, which you can install from the Ubuntu console with `sudo apt-get install python3-apt` if needed.

### Configure SSH aliases and keys

Add these entries to `~/.ssh/config` if they are missing. `IdentityFile` points to a private key on your Mac. Keep private keys and passwords out of Git.

```sshconfig
Host ubuntu
    HostName 192.168.64.21
    User ubuntu
    IdentityFile ~/.ssh/ubuntu_ed25519
    IdentitiesOnly yes

Host agent
    HostName 192.168.64.23
    User ubuntu
    IdentityFile ~/.ssh/agent_ed25519
    IdentitiesOnly yes

Host monitoring
    HostName 192.168.64.24
    User ubuntu
    IdentityFile ~/.ssh/monitoring_ed25519
    IdentitiesOnly yes

Host k8s
    HostName 192.168.64.16
    User k8s
    IdentityFile ~/.ssh/k8s_ed25519
    IdentitiesOnly yes
```

Use your existing keys. If you are starting fresh and a named key is missing, generate it with `ssh-keygen` and copy its `.pub` file to the VM. For a first connection, check the SSH host fingerprint against the VM console before accepting it. The examples show one standalone VM and both workers, which share the K3s key in this lab.

```sh
# Generate this key only if it is missing.
ssh-keygen -t ed25519 -f ~/.ssh/ubuntu_ed25519
ssh-copy-id -i ~/.ssh/ubuntu_ed25519.pub ubuntu

# The workers share the existing K3s public key.
ssh-copy-id -i ~/.ssh/k8s_ed25519.pub k8s@192.168.64.17
ssh-copy-id -i ~/.ssh/k8s_ed25519.pub k8s@192.168.64.18
```

### Use the inventory from your home directory

The project config works when your terminal is in `~/ansible-vms`. To use the same inventory from `~`, add these settings to `~/.ansible.cfg`. Replace the home-directory prefix if your Mac account uses a different path. Ansible uses the first configuration file it finds. A project config in your current directory takes precedence over the home config. [Ansible configuration precedence](https://docs.ansible.com/projects/ansible/latest/reference_appendices/general_precedence.html#configuration-settings)

```ini
[defaults]
inventory = /Users/ramnivas/ansible-vms/inventory.yml
host_key_checking = True
timeout = 5
```

### Verify the setup

```sh
ssh ubuntu 'hostname; command -v python3'
ansible-inventory --graph
ansible vms --list-hosts
ansible ubuntu -m ping
```

The host list should contain six VMs, even when some are powered off. `pong` means Ansible logged in over SSH and ran a Python module on the selected VM.

## 3. Everyday commands

The form to remember is `ansible <target> -a '<command>'`. Use `-bKa` when the remote command needs sudo. Use `-m` to pick a module. [Ansible ad hoc commands](https://docs.ansible.com/projects/ansible/latest/command_guide/intro_adhoc.html)

| Flag | Meaning |
| --- | --- |
| `-m` | Run a module such as `ping`, `apt`, or `shell`. |
| `-a` | Pass a command or module arguments. Put `a` last when combining flags. |
| `-b` | Use privilege escalation, which is sudo in this setup. |
| `-K` | Prompt for the remote sudo password. |
| `-k` | Prompt for the SSH login password. |
| `-i` | Choose an inventory explicitly. |
| `-l`, `--limit` | Narrow the selected hosts. |
| `-C`, `--check` | Preview changes for modules that support check mode. |
| `--diff` | Show before-and-after details for modules that support diff mode. |

### Pick hosts and check connectivity

```sh
ansible vms --list-hosts                # List all six inventory hosts
ansible-inventory --graph               # Show groups and their members
ansible ubuntu -m ping                  # Test one VM
ansible k3s -m ping                     # Test the control plane and both workers
ansible 'ubuntu:monitoring' -m ping     # Test two named VMs
ansible -i ~/ansible-vms/inventory.yml ubuntu -m ping
```

### Inspect a VM

```sh
ansible ubuntu -a 'hostname'
ansible ubuntu -a 'uptime'
ansible ubuntu -a 'df -h /'
ansible ubuntu -a 'free -h'
ansible ubuntu -a 'ip -br addr'
ansible ubuntu -a 'systemctl status ssh --no-pager'
ansible ubuntu -bKa 'journalctl -u ssh -n 30 --no-pager'
ansible ubuntu -m setup -a 'filter=ansible_distribution*'
```

The default `command` module passes arguments directly to the program. Use `shell` for pipes, redirects, or `&&`. `rc=0` indicates a successful exit. The `command` module can report `CHANGED` for a successful read-only command. For module options, run `ansible-doc ansible.builtin.command` or `ansible-doc ansible.builtin.shell`.

```sh
ansible ubuntu -m shell -a 'df -h | head -n 5'
```

### Manage packages, services, and files

```sh
# Refresh APT metadata. Applying upgrades is a separate operation.
ansible ubuntu -bK -m ansible.builtin.apt -a 'update_cache=true'

# Ensure the SSH service is running.
ansible ubuntu -bK -m ansible.builtin.systemd_service -a 'name=ssh state=started'

# Preview writing a sample file on the VM.
ansible ubuntu -m ansible.builtin.copy -a 'content=hello dest=/tmp/ansible-demo.txt mode=0644' --check --diff

# Retrieve a file from the VM into the current directory on your Mac.
ansible ubuntu -m ansible.builtin.fetch -a 'src=/etc/os-release dest=./ubuntu-os-release flat=true'
```

`ansible ubuntu -bKa 'apt update'` also refreshes APT metadata. Use the APT module for automation so Ansible can handle the package operation directly. Start with one VM when changing packages, services, or files. [Ansible APT module](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/apt_module.html)

## 4. Run the upgrade playbook

Run the playbook from `~/ansible-vms`. The first three commands validate the YAML, show the target, and simulate upgrades. Run the final command when you are ready to install them. [Ansible check and diff modes](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html)

```sh
cd ~/ansible-vms
ansible-playbook playbooks/upgrade.yml --syntax-check
ansible-playbook playbooks/upgrade.yml --limit ubuntu --list-hosts
ansible-playbook playbooks/upgrade.yml --limit ubuntu --check -K
ansible-playbook playbooks/upgrade.yml --limit ubuntu -K
```

Check mode uses the VM's current APT metadata for its preview. The playbook processes one VM at a time and reports when Ubuntu requests a reboot. Run separate commands for hosts with different sudo passwords. Schedule K3s node changes in a maintenance window.

## 5. Troubleshooting

| Symptom | Check |
| --- | --- |
| `No inventory was parsed` or `hosts (0)` | Run `ansible --version` to see the current config path and `ansible-inventory --graph` to check parsing. Check that `~/.ansible.cfg` points to `~/ansible-vms/inventory.yml` by absolute path. |
| `UNREACHABLE` or connection timeout | Check the VM is running in UTM. Try `ssh ubuntu` for an alias or `ssh -i ~/.ssh/k8s_ed25519 k8s@192.168.64.17` for a worker. Verify the IP if the VM was rebuilt. |
| `Permission denied (publickey,password)` | Check the login user and key. Use `-k` if the host allows SSH password authentication. |
| `Missing sudo password` | Add `-K` and enter the VM's sudo password. |
| Host key verification fails | Verify the fingerprint at the UTM console before updating the corresponding entry in `~/.ssh/known_hosts`. |

For more detail from a failing connection, run `ansible ubuntu -m ping -vvv`. For options on any built-in module, use `ansible-doc`, for example `ansible-doc ansible.builtin.apt`.
