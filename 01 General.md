# General

- via CLI
- declaritive via YAML-file
- push-based (Controller to host and message them to update their states as in ansible files configured)
  - pull-based possible (hosts look up for new files)
- connection to Managed Nodes via SSH
    - with Collections via API possible
- general directory of a playbook:

   ```log
    .
    ├── ansible.cfg
    ├── inventory
    ├── main.yml
    ├── roles
    │   ├── change_settings
    │   │   └── tasks
    │   │       └── main.yml
    │   ├── image_nodes
    │   │   └── tasks
    │   │       └── main.yml
    │   ├── change_upload
    │   │   └── tasks
    │   │       └── main.yml
    │   └── ipmi_config
    │       └── tasks
    │           └── main.yml
    └── vars
        └── vars
    ```

- documentation: [Ansible Docs](https://docs.ansible.com/projects/ansible/latest/getting_started/index.html)
- more Guides: [Computing for Geeks Ansible Guide](https://computingforgeeks.com/ansible-automation-guide/)