# Facts & Fact Gathering

- [Spacelift.io Anible Facts](https://spacelift.io/blog/ansible-facts)
- Informationen über Managed Node
- z.B.:
    - OS-Typ und Version
    - Hardware-Spezifikationen, wie Laufwerke, CPU, RAM, …
    - Netzwerkkonfig, wie IP, Interfaces, …
    - Installierte Software und Paketversionen
    - Systemarchitektur und Kernelversionen
- Bevor task
- Immer, es sei denn, es wurde explizit abgeschalten wie hier
    ```YAML
    ---
    - name: Start Nutanix Foundation
      hosts: localhost
      gather_facts: false
      vars:
        sourcepath: /nutanix/configuration/project1
    ```

- Wie: s. Link für Beispiele