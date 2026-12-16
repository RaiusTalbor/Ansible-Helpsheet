# Inventory-List
```YAML
[production]
10.10.150.11
10.10.150.12

[office]
10.10.151.21
10.10.151.22

[server]
server.example.com
```

- Meist "``hosts``" oder "``inventory``" als INI-Datei
    - YAML möglich
- IP-Adressen oder DNS-auflösbare FQDNs
- Gruppierungen (in Bild grün) für bessere Ansprache
    - Metagroups (weitere Untergruppen) möglich
    - Group "``all``": spricht alle Hosts an
    - Group "``ungrouped``": spricht alle nicht gruppierten Hosts an
- Benennung: möglichst keine Sonderzeichen
- Verifizierung der Inventory-List: ```ansible-inventory -i <inventory-list> –list```
- Erreichbarkeit der Managed Nodes prüfen: ```ansible <Gruppe/Host> -m ping -i <inventory-list>```