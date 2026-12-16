# Handlers and Templates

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
│   │   ├── tasks
│   │   │   └── main.yml
│   │   └── templates
│   │       └── image.default.yml.j2
│   ├── change_upload
│   │   └── tasks
│   │       └── main.yml
│   └── ipmi_config
│       └── tasks
│           └── main.yml
└── vars
    └── vars
```

## Handler
- when correction of state and action required (in general restart of service)
- call via notify (similar collections)
- not in ``tasks``, via ``handlers`` in calling Role

## Templates
- for file transfer to managed nodes, but customized for node
- depending on informations, loops, if-statements, ... right file
- as Jinja2-file (like in picture above)
- not in `tasks`, in `templates` in directory of calling role