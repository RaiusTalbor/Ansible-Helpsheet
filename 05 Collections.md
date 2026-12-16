# Collections

- eigene Playbooks, Roles, Plugins oder Module
- Enorm viele für verschiedene Schnittstellen möglich (u.a. Aruba, Azure, Nutanix, …)
- Über Github möglich, meist aber über [Ansible Galaxy](https://galaxy.ansible.com/ui/)

- Download notwendig:
    - Ansible Doku für weitere Wege oder Befehl:
    - ``ansible-galaxy collection install <collection>``

- Muss explizit in jeder Role eingebunden werden (wird nicht vererbt)
- Aufruf über 
    - Keyword:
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

    - Oder jedes Mal davor schreiben: `nutanix.ncp.vms`

- Benutzung siehe Doku in Ansible Galaxy