# Collections

- own playbooks, roles, plugins or modules
- many many many for different connections / APIs / providers (u.a. Aruba, Azure, Nutanix, ...)
- via Github possible, in general [Ansible Galaxy](https://galaxy.ansible.com/ui/)

- download required:
    - Ansible Documentation for other ways or commands:
    - ``ansible-galaxy collection install <collection>``

- must be explicit embedded in every role (won't be inherited)
- call with 
    - keyword:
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

    - or write in front of command: `nutanix.ncp.vms`

- Usage described in documentation of collection found in Ansible Galaxy