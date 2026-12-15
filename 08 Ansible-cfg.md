# Ansible.cfg

- Standardverhalten von Ansible ändern (s. Doku [Ansible Docs](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html))
- Abspeicherort:
    - Root-Ordner des Playbooks (Standard, für jedes Playbook spezifisch)
    - Global auf Controller:
        - In Umgebungsvar
        - Unter ``~/.ansible.cfg``
        - Unter ``/etc/ansible/ansible.cfg``

- Meist für Festlegung Inventory-List, um nicht verifizieren zu müssen und auch auf anderen Controllern erkannt wird
    ```YAML
    [defaults]
    inventory = ./inventory
    ```
    - Oder Umgang mit Collections (Standardmäßig installieren oder so), …

- Weitere Beispiele:
    - Standardeinstellungen sind sehr vorsichtig, bei wenigen Hosts vielleicht interessant, doch Einstellungen vornehmen, wenn Performance eine Rolle spielt

    | Setting | Default | Recommended | Impact |
    | -- | -- | -- | -- |
    | ``forks`` | 5 | 20-50 | Parallel host execution; more forks --> more hosts at once |
    | ``serial`` | all hosts | 25 % or batch count | rolling deploys, limits blast radius |
    | ``gather_facts`` | true | false (when not needed) | saves 2-5 seconds per host on every play |
    | ``pipelining`` | false | true | reduce SSH operations per task |
    | ``fact_caching`` | memory | jsonfile | persist fact across runs, skip re-gathering |
    | ``strategy`` | linear | free | fast hosts don't wait for slow ones |

    example:
    ```YAML
    [defaults]
    forks = 25
    gathering = smart
    fact_caching = sonfile
    fact_caching_connection = /tmp/ansible_facts
    fact_caching_timeout = 3600

    [ssh_connection]
    pipelining = True
    ```