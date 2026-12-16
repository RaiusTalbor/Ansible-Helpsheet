# Roles

- outsourced tasks (like functions in programming languages)
- call from main file:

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

- includes only tasks, no plays (no link to managed nodes)
- in one role multiple tasks possible
- has to be saved on specific place in directory because of entry point:
- example with multiple roles:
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

- entry point in directory of roles, in tasks the files are named "main.yml" with no exclusion