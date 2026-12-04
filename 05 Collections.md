# Collections

- eigene Playbooks, Roles, Plugins oder Module
- Enorm viele für verschiedene Schnittstellen möglich (u.a. Aruba, Azure, Nutanix, …)
- Über Github möglich, meist aber über Ansible Galaxy: https://galaxy.ansible.com/ui/

- Download notwendig:
    - Ansible Doku für weitere Wege oder Befehl:
    - ``ansible-galaxy collection install <collection>``

- Muss explizit in jeder Role eingebunden werden (wird nicht vererbt)
- Aufruf über 
    - Keyword: ![alt text](Images/roles.png)
    - Oder jedes Mal davor schreiben: nutanix.ncp.vms

- Benutzung siehe Doku in Ansible Galaxy