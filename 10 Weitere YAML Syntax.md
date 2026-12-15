# Weitere YAML-Syntax

## Messages in output

```YAML
- name: Hello World
    msg: "Hello World"
```
... prints message in output

## Register Output
- Schon mal bei Projekt verwendet

```YAML
- name: Check disk space
    command: df -h /
    register: disk_output

- name: Show disk info
    debug:
    msg: "{{ disk_output.stdout_lines[0] }}"
```
	
## Loop
- Über eine Liste iterieren:

```YAML
- name: Install monitoring tools
    package:
    name: "{{ item }}"
    state: present
    loop:
    - htop
    - iotop
    - strace
    - tcpdump
```
	
- Mit Index iterieren:

```YAML
- name: Create numbered config files
    copy:
    content: "server_id={{ idx }}"
    dest: "/etc/app/node-{{ idx }}.conf"
    loop: "{{ groups['all'] }}"
    loop_control:
    index_var: idx
```
	
## Verzweigung

```YAML
- name: Install EPEL on RHEL family
  dnf:
    name: epel-release
    state: present
  when: ansible_os_family == "RedHat"
```

```YAML
- name: Enable UFW on Ubuntu
  ufw:
    state: enabled
  when: ansible_distribution == "Ubuntu"
```

## Lookup Plugins

### Commands
zieht sich Daten von externen Quellen und verarbeitet sie ggf. weiter

``{{ lookup('<lookup>', '<arg>') }}`` ... data from external source and forward it as message in output

``file`` ... read local file content    
``env`` ... read environment variables    
``sequence`` ... generate number sequences    
``dict`` ... iterate over dictionaries    
``pipe`` ... run a command and return output    
``password`` ... generate or retrieve password    
``template`` ... render a Jinja2 template   

### Examples
``{{ lookup('file', '/etc/hostname') }}``   
``{{ lookup('env', 'HOME') }}``   
``{{ query('sequence', 'start=8080 end=8085') }}``
``{{ lookup('dict', 'port_map') }}``    
``{{ lookup('pipe', 'date + %Y%m%d') }}``    
``{{ lookup('password', '/tmp/pw length=16') }}``    
``{{ lookup('file', 'my.conf.j2') }}``    

```bash
TASK [file lookup] ***********************************************************
ok: [managed-rocky] => { "msg": "ansible.cfg contents (first line): [defaults]" }

TASK [env lookup] ************************************************************
ok: [managed-rocky] => { "msg": "Home directory: /home/rocky" }

TASK [sequence lookup] *******************************************************
ok: [managed-rocky] => { "msg": "Ports: 8080, 8081, 8082, 8083, 8084, 8085" }

TASK [dict lookup] ***********************************************************
ok: [managed-rocky] => (item=http) => { "msg": "http=80" }
ok: [managed-rocky] => (item=https) => { "msg": "https=443" }
ok: [managed-rocky] => (item=ssh) => { "msg": "ssh=22" }
```

Der `dict`-Lookup ist besonders praktisch, um über Port-Maps, Service-Konfigurationen oder beliebige Key/Value-Strukturen zu iterieren, ohne sie vorher in eine Liste umzuwandeln.