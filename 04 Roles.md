# Roles

- Ausgelagerte Tasks (in etwa wie Funktionen)
- Aufruf aus Main:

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

- Beinhalten nur Tasks, keine Plays (keine Verknüpfung zu Managed Nodes)
- In einer Role mehrere Tasks möglich
- Müssen an bestimmter Stelle abgespeichert werden wegen Einstiegspunkt:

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

12 directories, 9 files
```

- Einstiegspunkt in Rolesordner in tasks sind immer "main.yml"