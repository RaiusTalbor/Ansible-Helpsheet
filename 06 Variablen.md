# Variablen

## Variablen in Plays

![alt text](Images/var.png)

- Variablen unter vars wie oben
- Aufruf: ``{{ <Variablenname> }}`` 
    - Leerzeichen wichtig!

## Variablendateien
- Für Versionsverwaltung wie Github (gitignore sensible Daten ausgeklammert)

![alt text](Images/Ordnersystem.png)

- Unter Ordner "vars" Datei "vars
- Datei:
    - ![alt text](Images/varsfiles.png)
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
    - ![alt text](Images/groupvars.png)

## Listen
- ![alt text](Images/list.png)
- Aufruf: ``{{ <Variablenname>[<Nummer des Wertes>] }}``
- Über Schleifen iterierbar
    
## Dictionaries
- Zuordnung Stichwort zu n Datenpaaren
- Beispiel: 
    - ![alt text](Images/dictionaries.png)
    - Source1 und source2 zu sourcepath
- Aufruf: 
    -  ``{{ sourcepath.source1 }} ``
    - Empfohlen wegen möglicher Konflikte mit Python-Modulen: ``{{sourcepath[’source1’] }}``
- Beliebig weit verschachtelbar
- Zum Gruppieren von vars, leserlicher
- Leicht erweiterbar
- Über Schleifen iterierbar
