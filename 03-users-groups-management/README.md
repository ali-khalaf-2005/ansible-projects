# 03 - Users and Groups Management

A beginner Ansible lab that creates a Linux group and users, then prepares a shared directory for the group.

## Lab environment

- Control node: Ubuntu 24.04
- Managed node: Rocky Linux 10.2
- Ansible Core: 2.16.3
- Connection: SSH
- Infrastructure: Local virtual machines

## What this project does

1. Creates the `developers` group.
2. Creates the `ahmed` and `mohamed` users.
3. Sets `developers` as each user's primary group.
4. Creates `/opt/developers` owned by `root:developers`.
5. Sets directory permissions to `2775`, enabling the setgid bit so new entries inherit the directory's group.

## Project files

- `users-management.yml` - Ansible playbook.
- `inventory.ini.example` - sample inventory; copy it to `inventory.ini` and edit the host details.

## Setup and run

```bash
cp inventory.ini.example inventory.ini
ansible -i inventory.ini rocky_servers -m ansible.builtin.ping
ansible-playbook -i inventory.ini users-management.yml
```

## Verification

On the managed Rocky Linux node:

```bash
id ahmed
id mohamed
getent group developers
ls -ld /opt/developers
```

The directory should show permissions similar to `drwxrwsr-x` and ownership `root developers`.

## Concepts practiced

- `ansible.builtin.group`
- `ansible.builtin.user`
- `ansible.builtin.file`
- Primary group assignment
- Privilege escalation with `become`
- Linux directory ownership and permissions
- SetGID and Ansible idempotency

## Notes

- The playbook uses Ansible modules instead of shell commands.
- The actual machine-specific inventory file is not committed; only the example inventory is included.
- Do not commit passwords, private SSH keys, or other secrets.
