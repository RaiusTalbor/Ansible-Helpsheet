# Ansible.cfg

- Standardverhalten von Ansible ändern (s. Doku https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html)
- Abspeicherort:
    - Root-Ordner des Playbooks (Standard, für jedes Playbook spezifisch)
    - Global auf Controller:
        - In Umgebungsvar
        - Unter ``~/.ansible.cfg``
        - Unter ``/etc/ansible/ansible.cfg``

- Meist für Festlegung Inventory-List, um nicht verifizieren zu müssen und auch auf anderen Controllern erkannt wird
    - ![alt text](Images/ansiblecfg.png)
    - Oder Umgang mit Collections (Standardmäßig installieren oder so), …

- Weitere Beispiele:
    - Standardeinstellungen sind sehr vorsichtig, bei wenigen Hosts vielleicht interessant, doch Einstellungen vornehmen, wenn Performance eine Rolle spielt
    
![alt text](<Images/ansible-cfg.png>)