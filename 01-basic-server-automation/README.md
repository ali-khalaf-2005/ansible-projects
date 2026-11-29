# 01 - Basic Server Automation

A beginner Ansible project that connects to a Rocky Linux managed node from an Ubuntu control node, verifies Ansible connectivity, and gathers basic system information.

## Lab environment

- Control node: Ubuntu
- Managed node: Rocky Linux
- Connection: SSH
- Ansible: ansible-core

The IP address and SSH username are intentionally represented by placeholders in the example inventory.

## What this project does

1. Defines a managed host in an Ansible inventory.
2. Checks connectivity with the Ansible ping module.
3. Runs a playbook against the managed host.
4. Collects system facts and displays:
   - Hostname
   - Linux distribution and version
   - Default IPv4 address
   - Number of virtual CPUs
   - Total memory

## Project files

- `inventory.ini.example` - sample inventory; copy it to `inventory.ini` and edit the values locally.
- `first-playbook.yml` - playbook that displays basic server information.

## Setup

From this project directory on the control node:

```bash
cp inventory.ini.example inventory.ini
```

Edit `inventory.ini` and replace the placeholders with your managed node IP and SSH username.

Check connectivity:

```bash
ansible -i inventory.ini rocky_servers -m ansible.builtin.ping
```

Run the playbook:

```bash
ansible-playbook -i inventory.ini first-playbook.yml
```

If your SSH user needs privilege escalation for a future task, configure Ansible become settings as appropriate. This information-only playbook does not require root privileges.

## Example inventory

```ini
[rocky_servers]
rocky1 ansible_host=YOUR_MANAGED_NODE_IP ansible_user=YOUR_SSH_USER
```

## Notes

- The Ansible ping module checks that Ansible can connect to the host and execute its module. It is not the same as an ICMP network ping.
- Facts are gathered automatically because `gather_facts: true` is enabled.
- The inventory file containing your actual machine details is intentionally not included.
