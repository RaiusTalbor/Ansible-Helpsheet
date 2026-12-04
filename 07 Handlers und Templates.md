# Handlers und Templates

![alt text](Images/Ordnersystem.png)

## Handler:
- Zustandsänderung und Handlung erforderlich (meist Neustart Service)
- Über notify aufgerufen (ähnlich Collections)
- Nicht unter tasks, sondern unter "handlers" bei aufrufender Role

## Templates:
- Zur Dateiübertragung zu Managed Nodes, aber angepasst auf Node
- Je nach Infos, Schleifen, Verzweigungen, … richtige Datei
- Als Jinja2-Datei (s. Bild)
- Nicht unter taks, sondern unter "templates" bei aufrufender Role