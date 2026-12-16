# Facts & Fact Gathering

- information of Managed Node
- e.g.:
    - OS-type and version
    - Hardware specification, e.g. disks, CPU, RAM, …
    - network configuration, e.g. IP, Interfaces, …
    - installed Software and package versions
    - system architecture and kernel information
- collected before task
- always collected, if not needed:
    ```YAML
    ---
    - name: Start Nutanix Foundation
      hosts: localhost
      gather_facts: false
      vars:
        sourcepath: /nutanix/configuration/project1
    ```

- more information and examples: [Spacelift.io Anible Facts](https://spacelift.io/blog/ansible-facts)