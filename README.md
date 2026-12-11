# Ansible Projects

A collection of practical Ansible labs built in a local virtualized environment while learning Linux system administration and infrastructure automation.

## Projects

| Project | Level | What it covers |
|---|---|---|
| [01 - Basic Server Automation](./01-basic-server-automation/) | Beginner | Inventory, connectivity checks, Ansible facts, and a first playbook |
| [02 - Automated Package Management](./02-package-management/) | Beginner | DNF cache updates, package installation, privilege escalation, and idempotency |
| [03 - Users and Groups Management](./03-users-groups-management/) | Beginner | Linux groups and users, primary group assignment, directory ownership, permissions, and SetGID |
| [04 - Files and Directories Automation](./04-files-directories-automation/) | Beginner | Directory and file creation, permissions, loops, copying files, symbolic links, and cleanup |
| [05 - Service Management](./05-service-management/) | Beginner | Managing Nginx, SSH, and Chrony service states and boot-time enablement |
| [06 - Variables and Facts](./06-variables-facts/) | Intermediate | Playbook variables, Jinja2 expressions, extra vars, and gathered system facts |

## Lab approach

- Control node: Ubuntu
- Managed node: Rocky Linux
- Connectivity: SSH
- Infrastructure: Local virtual machines

> These projects are learning labs. Inventory examples use placeholders; configure them with your own host details before running a playbook.

## Safety

Do not commit passwords, private SSH keys, vault passwords, or other secrets. Keep machine-specific inventory values in a local file that is not committed to the repository.
