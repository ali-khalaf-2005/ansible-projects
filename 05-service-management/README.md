# Project 05 - Service Management

A beginner Ansible lab for managing Linux services on a Rocky Linux managed node.

## What it does

- Ensures Nginx is running and enabled at boot.
- Ensures the SSH daemon (`sshd`) is running and enabled at boot.
- Ensures Chrony (`chronyd`) is running and enabled at boot.
- Practices service state management and Ansible idempotency.

## Requirements

- Ansible installed on the control node.
- SSH connectivity to a Rocky Linux managed node.
- The `nginx`, `openssh-server`, and `chrony` packages installed on the managed node.
- A user with privilege escalation access.

> Note: The playbook was checked for syntax and its service-management logic. Runtime execution could not be fully verified because Nginx was not installed on the managed node at the time of testing. Install the required packages before running the playbook.

## Files

- `service-management.yml` - playbook.
- `inventory.ini.example` - example inventory with placeholder connection details.

## Configure and run

Copy the example inventory and replace its placeholder values with your managed node details:

```bash
cp inventory.ini.example inventory.ini
```

Run the playbook:

```bash
ansible-playbook -i inventory.ini service-management.yml
```

Run it a second time to observe idempotency. If all services are already running and enabled, the second run should report no changes.

## Verify on the managed node

```bash
systemctl is-active nginx sshd chronyd
systemctl is-enabled nginx sshd chronyd
```

Expected states are `active` and `enabled` for all three services.
