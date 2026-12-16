# Variablen

## Variablen in Plays

```YAML
---
- name: Start Nutanix Foundation
  hosts: localhost
  gather_facts: false
  vars:
    sourcepath: /nutanix/configuration/project1
```

- Variablen unter vars wie oben
- Aufruf: ``{{ <Variablenname> }}`` 
    - Leerzeichen wichtig!

## Variablendateien
- Für Versionsverwaltung wie Github (gitignore sensible Daten ausgeklammert)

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

- Unter Ordner "vars" Datei "vars
- Datei:
    ```YAML
    ---
    sourcepath: /nutanix/configuration/project1
    sourcepath2: /nutanix/configuration/project2
    ```
- Drei Minus Start, dann Variablen
- Aufruf wie normale Variablen

## Host-/Groupvariables
- Für einzelne Hosts oder Groups gültig
    - Bsp: Variable "pfad" ist für jede Gruppe anders definiert
    - Var muss überall definiert sein, wo aufgerufen wird
        - Bsp: für Gruppen "office" und "remoteservers" Variable "pfad" muss definiert
        - Wenn für eins nicht definiert --> Fehler
    - Kann selbst unterscheiden, wo richtige Variable steht --> kein anderer Aufruf nötig
- Beide sehr ähnlich, Host nur für einzelne Managed Nodes, Group für Gruppen
- In extra Ordner, Unterordner stellen dann die entsprechenden Gruppen dar
  
    ```log
    .
    ├── ansible.cfg
    ├── group_vars
    │   ├── office
    │   │   └── vars
    │   ├── production
    │   │   └── vars
    │   └── servers
    │       └── vars
    ├── host_vars
    ├── inventory
    ├── main.yml
    └── roles
        ├── change_settings
        │   └── tasks
        │       └── main.yml
        ├── image_nodes
        │   └── tasks
        │       └── main.yml
        ├── change_upload
        │   └── tasks
        │       └── main.yml
        └── ipmi_config
            └── tasks
                └── main.yml


    16 directories, 11 files
    ```

## Listen
```YAML
---
sourcepath:
  - /nutanix/configuration/project1
  - /nutanix/configuration/project2
```
- Aufruf: ``{{ <Variablenname>[<Nummer des Wertes>] }}``
- Über Schleifen iterierbar
    
## Dictionaries
- Zuordnung Stichwort zu n Datenpaaren
- Beispiel: 
    ```YAML
    ---
    sourcepath:
    source1: /nutanix/configuration/project1
    source2: /nutanix/configuration/project2
    ```
    - Source1 und source2 zu sourcepath
- Aufruf: 
    -  ``{{ sourcepath.source1 }} ``
    - Empfohlen wegen möglicher Konflikte mit Python-Modulen: ``{{sourcepath[’source1’] }}``
- Beliebig weit verschachtelbar
- Zum Gruppieren von vars, leserlicher
- Leicht erweiterbar
- Über Schleifen iterierbar
