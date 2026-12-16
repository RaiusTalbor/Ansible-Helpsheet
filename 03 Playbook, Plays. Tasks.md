# Playbook, Plays, Tasks

![Playbook Structure](Images/Playbook.png)

![Playbook Structure in Code](Images/PlaybookCode.png)

- starts with 3 Minus ``---``
- playbook made of n plays
    - orchestrates modul execution (how and in which order, when, which modules)
    - this file has to be executed: ``ansible-playbook main.yml``
- plays
    - connects tasks with managed nodes (sometimes which user)
- task = command
    - order of tasks: order of execution
    - exactly one modul will be executed
    - specify with arguments
- modul
    - code / binaries for execution of command
    - for only one purpose
- main-YAML in root directory of project is playbook, which has to be executed

- example for playbook:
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