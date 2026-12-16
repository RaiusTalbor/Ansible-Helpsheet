# Ansible Commands

## Sources

[Computing for Geeks Ansible Cheat Sheet](https://computingforgeeks.com/ansible-cheat-sheet/)

## General
    
``ansible-galaxy`` ... install roles and collections    
``install``    
``init``    
``list``    
``search``    
    
``ansible-vault`` ... encrypt / decrypt sensitive data    
``encrypt ``   
``decrypt ``   
``view ``   
``edit ``   
``rekey``     
    
``ansible-doc`` ... offline module documentation    
``-l`` ... list all    
``-t`` ... type; module, lookup, callback    
    
``ansible-config`` ... view / dump configuration    
``list``    
``dump ``   
``view``    
    
- quick version check to confirm your install: ``ansible --version``
- list every installed collection and its version: ``ansible-galaxy collection list``

## Ad-hoc
- commands that will be executed now
    
``ansible <host> -m <module> -a "<args>"`` ... run ad-hoc commands against host    
``-m`` ... module    
``-a`` ... arguments    
``-i`` ... specify inventory (e.g. ``-i inventory.ini``)    
``-b`` ... become, for root permissions    

``ping`` ... connectivity check (SSH + Python)    

``shell`` ... run shell commands    
--> e.g. ``ansible all -m shell "uptime"``  

``command`` ... run command (without shell features, which is safer)    
--> e.g. ``ansible all -m command -a "df -h"``    

``copy`` ... push file to remote hosts    
--> e.g. ``ansible all -m copy -a "src=./f.txt dest =/tmp/f.txt" ``   

``file`` ... create, delete or set permissions on files    

``service`` ... start stop, restart services    
--> e.g. ``ansible all -m service -a "name=nginx state=started" -b``    

``package`` ... install packages    
--> e.g. ``ansible all -m packages -a "name=htop state=present" -b``    

``setup`` ... gather system facts    

``user`` ... manage user accounts    
--> e.g. ``ansible all -m user -a "name=deploy state=present" -b``    

### Examples
- check uptime across all managed hosts: ``ansible all -m shell -a "uptime"``
- gather memory facts from a specific host group: ``ansible rocky_nodes -m setup -a "filter=ansible_memory_mb"``
- push a file to all hosts, then clean it up: ``ansible all -m copy -a "content='hello from ansible\n' dest=/tmp/ansible-test.txt mode=0644"``
- confirm the file landed: ``managed-rocky | CHANGED => { "changed": true, "dest": "/tmp/ansible-test.txt", "mode": "0644" }``
- remove it when you’re done: ``ansible all -m file -a "path=/tmp/ansible-test.txt state=absent"``

## Inventory

``ansible-inventory <host>`` ... inspect and validate inventory   
``-i`` ... specify inventory (e.g. ``-i inventory.ini``)     
``--graph `` ... visualize the group hierarchy    
``--list``    
``--host``   

## Playbook Execution flags

``ansible-playbook`` ... execute playbooks      
``--check `` ... dry run, no changes applied    
``--syntax-check``   
``--diff `` ... show file change diffs (combine with ``--check``)   
``--list-tasks`` ... which tasks will be executed, without execution    
``--list-hosts`` ... show targeted hosts without execution    
``--limit`` ... restrict execution to specific hosts / groups    
``--tags`` ... only tasks with matching tasks will be executed, without execution
``--skip-tasks`` ... tasks with matching tags will be skipped
``--start-at-task`` ... begins at specified task    
``-f`` / ``--forks`` ... forks; number of parallel processes  
``-e`` / ``--extra-vars`` ... extra-vars; pass variables at runtime    
``--step`` ... interactive; confirm each task before running

## Verbose Flags

``-v`` ... verbose level 1; task results and changed status   
``-vv`` ... verbose level 2; input parameters for each task   
``-vvv`` ... verbose level 3; ssh connection detail, file transfers, command execution  
``-vvvv`` ... verbose level 4; connection plugin internals (useful for SSH debugging)   