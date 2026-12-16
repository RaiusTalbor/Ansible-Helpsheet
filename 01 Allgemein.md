# Allgemein

- via CLI
- deklarativ über YAML-Datei
- push-based (Controller stößt Hosts an und lässt sie aktualisieren), aber auch pull-based möglich
- Verbindung über SSH mit Managed Nodes
    - durch Collections auch über API möglich
- Ordnersystem:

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

- Doku: [Ansible Docs](https://docs.ansible.com/projects/ansible/latest/getting_started/index.html)
- Weitere Guides: [Computing for Geeks Ansible Guide](https://computingforgeeks.com/ansible-automation-guide/)