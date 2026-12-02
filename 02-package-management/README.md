# 02 - Automated Package Management

A beginner Ansible lab that updates the DNF package cache and ensures that Nginx, Git, and Curl are installed on a Rocky Linux managed node.

## Lab environment

- Control node: Ubuntu 24.04
- Managed node: Rocky Linux 10.2
- Ansible Core: 2.16.3
- Connection: SSH

## What this project does

1. Targets the `rocky_servers` inventory group.
2. Gathers system facts.
3. Uses privilege escalation with `become: true`.
4. Updates the DNF package cache.
5. Ensures that Nginx, Git, and Curl are installed.

## Project files

- `install-packages.yml` - Ansible playbook for package management.
- `inventory.ini.example` - sample inventory; copy it to `inventory.ini` and edit the host details.

## Setup

From this project directory on the control node:

```bash
cp inventory.ini.example inventory.ini
```

Edit `inventory.ini` and replace the placeholders with your managed node IP address and SSH username.

Check connectivity:

```bash
ansible -i inventory.ini rocky_servers -m ansible.builtin.ping
```

Run the playbook:

```bash
ansible-playbook -i inventory.ini install-packages.yml
```

## Verification

On the Rocky Linux managed node, run:

```bash
rpm -q nginx git curl
```

## Concepts practiced

- Ansible Playbooks
- Inventory groups and host variables
- DNF module
- Package module
- Privilege escalation (`become`)
- Idempotency with `state: present`

## Notes

- The playbook uses Ansible modules rather than shell commands for package installation.
- The actual machine-specific inventory file is not committed. It is excluded by the repository's `.gitignore`.
- Re-running the playbook should leave already-installed packages unchanged.
