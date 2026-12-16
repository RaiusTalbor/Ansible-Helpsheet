# Playbook, Plays, Tasks

![Playbook Structure](Images/Playbook.png)

![Playbook Structure in Code](Images/PlaybookCode.png)

- starts with 3 Minus ``---``
- Playbook made of n Plays
    - orchestrates Modul-execution (how and in which order, when, which modules)
    - this file has to be executed: ``ansible-playbook main.yml``
- Plays
    - connects tasks with Managed Nodes (sometimes which user)
- Task = command
    - order of Tasks: order of execution
    - exactly one modul will be executed
    - specify with arguments
- Modul
    - Code/Binaries for execution of command
    - for only one purpose
- Main-YAML in Root-directory of project is Playbook, which has to be executed

- example for Playbook:
```YAML
---
- name: Start Nutanix Foundation
  hosts: localhost
  gather_facts: false
  collections:
    - nutanix.ncp
  roles:
    - ipmi_config
    - image_upload
    - image_nodes
    - change_settings
```