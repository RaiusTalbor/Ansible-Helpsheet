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

- in general "``hosts``" or "``inventory``" as INI-file
    - YAML possible too
- IP-addresses or DNS-resolvable FQDNs
- groups (inside []) for better management (not every server at once, you can connect to group)
    - metagroups (more subgroups) possible
    - group "``all``": refers to all reachable hosts
    - group "``ungrouped``": refers to all ungrouped hosts
  
> [!NOTE]
> no special characters allowed
> 
- verification of inventory list: ```ansible-inventory -i <inventory-list> –list```
- test, if host is reachable: ```ansible <Gruppe/Host> -m ping -i <inventory-list>```