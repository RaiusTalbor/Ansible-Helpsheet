# Playbook, Plays, Tasks

![alt text](Images/Playbook.png)

![alt text](Images/PlaybookCode.png)

- Start mit drei Minus ---
- Playbook aus n Plays
    - Orchestriert Modul-Ausführung (wie und in welcher Reihenfolge, zu welcher Zeit und wo, welche Module)
    - Diese Datei muss ausgeführt werden: ``ansible-playbook main.yml``
- Plays
    - Verbinden Tasks mit Managed Nodes (manchmal welcher User)
- Task = Befehl
    - Reihenfolge Tasks: Reihenfolge Ausführung
    - Exakt ein Modul ausgeführt
    - Mit Argumenten spezifiziert
- Modul
    - Code/Binärdateien zur Ausführung Befehl
    - Für exakt einen Zweck
- Main-YAML in Root-Verzeichnis ist Playbook, welches aufgerufen werden muss

![alt text](Images/roles.png)