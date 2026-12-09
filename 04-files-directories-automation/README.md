# Project 04 - Files and Directories Automation

A beginner Ansible lab for managing files, directories, permissions, and symbolic links on a Rocky Linux managed node.

## What it does

- Creates the application directory structure under `/opt/webapp`.
- Creates configuration and information files with specified content and permissions.
- Creates an empty application log file.
- Copies `files/welcome.txt` from the control node to the managed node.
- Creates a symbolic link named `current` pointing to the configuration directory.
- Removes the old configuration file if it exists.

## Requirements

- Ansible installed on the control node.
- SSH connectivity to a Rocky Linux managed node.
- A user with privilege escalation access.

## Files

- `files-automation.yml` - main playbook.
- `files/welcome.txt` - source file copied from the control node.
- `inventory.ini.example` - example inventory with placeholder connection details.

## Configure and run

Copy the example inventory and replace its placeholder values with your managed node details:

```bash
cp inventory.ini.example inventory.ini
```

Run the playbook from this project directory:

```bash
ansible-playbook -i inventory.ini files-automation.yml
```

## Verify on the managed node

```bash
ls -lR /opt/webapp
cat /opt/webapp/config/app.conf
cat /opt/webapp/data/info.txt
cat /opt/webapp/welcome.txt
ls -l /opt/webapp/current
```

The `old.conf` file should not exist after the playbook runs.

## Concepts practiced

- `ansible.builtin.file` for directories, permissions, empty files, symbolic links, and removal.
- `ansible.builtin.copy` for creating files from inline content and copying a local file to a managed node.
- Loops for creating multiple directories with one task.
