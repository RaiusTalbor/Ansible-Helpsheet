# Handlers und Templates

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

## Handler:
- Zustandsänderung und Handlung erforderlich (meist Neustart Service)
- Über notify aufgerufen (ähnlich Collections)
- Nicht unter tasks, sondern unter "handlers" bei aufrufender Role

## Templates:
- Zur Dateiübertragung zu Managed Nodes, aber angepasst auf Node
- Je nach Infos, Schleifen, Verzweigungen, … richtige Datei
- Als Jinja2-Datei (s. Bild)
- Nicht unter taks, sondern unter "templates" bei aufrufender Role