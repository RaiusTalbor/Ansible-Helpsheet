# Ansible Commands

## Sources

https://computingforgeeks.com/ansible-cheat-sheet/

## General

![alt text](<Images/AnsibleCommands.png>)

- Quick version check to confirm your install: ``ansible --version``
- List every installed collection and its version: ``ansible-galaxy collection list``

## Ad-hoc
- Schnelle Commands, die sofort ausgeführt werden auf Managed Nodes
- ``ansible <pattern> -m <module> -a <args>``

![alt text](<Images/AnsibleAdHoc.png>)

- Check uptime across all managed hosts: ``ansible all -m shell -a "uptime"``
- Gather memory facts from a specific host group: ``ansible rocky_nodes -m setup -a "filter=ansible_memory_mb"``
- Push a file to all hosts, then clean it up: ``ansible all -m copy -a "content='hello from ansible\n' dest=/tmp/ansible-test.txt mode=0644"``
- Confirm the file landed: ``managed-rocky | CHANGED => { "changed": true, "dest": "/tmp/ansible-test.txt", "mode": "0644" }``
- Remove it when you’re done: ``ansible all -m file -a "path=/tmp/ansible-test.txt state=absent"``

## Inventory

- Visualize the group hierarchy with --graph: ``ansible-inventory -i inventory.ini --graph``

## Playbook Execution flags

![alt text](<Images/ExecutionFlag.png>)

## Verbose Flags

![alt text](<Images/Verbose.png>)

## Lookup Plugins
- zieht sich Daten von externen Quellen und verarbeitet sie ggf. weiter

![alt text](<Images/LookupPlugins1.png>)

![alt text](<Images/LookupPlugins2.png>)