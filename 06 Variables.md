# Variables

## Variables in Plays

```YAML
---
- name: Start Nutanix Foundation
  hosts: localhost
  gather_facts: false
  vars:
    sourcepath: /nutanix/configuration/project1
```

- variables under ``vars`` like example above
- Aufruf: ``{{ <var> }}`` 
> [!WARNING]
> Spaces are important

## Var-files
- for versioncontrol like Github (gitignore will exclude sensible data)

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

- saved under "``vars``" file "``vars``"
- file:
    ```YAML
    ---
    sourcepath: /nutanix/configuration/project1
    sourcepath2: /nutanix/configuration/project2
    ```
- starts with 3 minus, after that variables like in example above
- usage like normal vars

## Host-/Groupvariables
- vars only for specific hosts or groups
    - e.g.: var "``path``" is defined for every group of hosts in a different way
    - var has to be defined whereever the var is called
        - e.g.: for groups "office" and "remoteservers" var "``path``" has to be defined
        - if one var is undefined for a host --> error
    - Ansible can decide by itself which correct var file is needed --> no other usage for vars
- both are almost the same, host only for specific Managed Nodes, Group für group of hosts
- in a dedicated directory, subdirectories represents the host / group
  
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
    ```

## Lists
```YAML
---
sourcepath:
  - /nutanix/configuration/project1
  - /nutanix/configuration/project2
```
- usage: ``{{ <Variablenname>[<Nummer des Wertes>] }}``
- iterable via loops
    
## Dictionaries
- assigns keyword to n data values
- example: 
    ```YAML
    ---
    sourcepath:
    source1: /nutanix/configuration/project1
    source2: /nutanix/configuration/project2
    ```
    - Source1 und source2 zu sourcepath
- usage: 
    -  ``{{ sourcepath.source1 }} ``
    - recommended because of specific Python modules: ``{{sourcepath[’source1’] }}``
- nestable at any lenght (german: beliebig verschachtelbar)
- for grouping vars, better readability
- easier scalable
- iterable via loops
