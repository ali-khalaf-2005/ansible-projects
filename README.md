# Ansible Projects

A collection of practical Ansible labs built in a local virtualized environment while learning Linux system administration and infrastructure automation.

## Projects

| Project | Level | What it covers |
|---|---|---|
| [01 - Basic Server Automation](./01-basic-server-automation/) | Beginner | Inventory, connectivity checks, Ansible facts, and a first playbook |
| [02 - Automated Package Management](./02-package-management/) | Beginner | DNF cache updates, package installation, privilege escalation, and idempotency |
| [03 - Users and Groups Management](./03-users-groups-management/) | Beginner | Linux groups and users, primary group assignment, directory ownership, permissions, and SetGID |
| [05 - Service Management](./05-service-management/) | Beginner | Managing Nginx, SSH, and Chrony service states and boot-time enablement |

## Lab approach

- Control node: Ubuntu
- Managed node: Rocky Linux
- Connectivity: SSH
- Infrastructure: Local virtual machines

> These projects are learning labs. Inventory examples use placeholders; configure them with your own host details before running a playbook.

## Safety

Do not commit passwords, private SSH keys, vault passwords, or other secrets. Keep machine-specific inventory values in a local file that is not committed to the repository.
