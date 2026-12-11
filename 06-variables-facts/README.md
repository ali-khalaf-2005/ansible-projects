# Project 06 - Variables and Facts

## Objective

Use Ansible variables and gathered system facts to create an application directory and configuration file, then display application and server information.

## Tasks

- Define application variables in the playbook.
- Create `/opt/webapp` with the required ownership and permissions.
- Generate `app.conf` using Jinja2 variable expressions.
- Display application variables with the debug module.
- Gather and display hostname, distribution, OS version, CPU count, and total memory.

## Requirements

- Ansible installed on the control node.
- SSH access to the managed Rocky Linux host.
- A configured inventory matching the `rocky_servers` group.

## Run

```bash
ansible-playbook -i inventory.ini variables-facts.yml
```

Override the application version using an extra variable:

```bash
ansible-playbook -i inventory.ini variables-facts.yml -e "app_version=2.0"
```

## Verify

On the managed host, check the generated configuration:

```bash
cat /opt/webapp/app.conf
```

The playbook is a local learning lab. Update the inventory with your own host details before running it.
