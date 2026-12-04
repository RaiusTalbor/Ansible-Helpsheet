# Weitere YAML-Syntax

## Register Output
- Schon mal bei Projekt verwendet

```
- name: Check disk space
    command: df -h /
    register: disk_output

- name: Show disk info
    debug:
    msg: "{{ disk_output.stdout_lines[0] }}"
```
	
## Loop
- Über eine Liste iterieren:

```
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

```
- name: Create numbered config files
    copy:
    content: "server_id={{ idx }}"
    dest: "/etc/app/node-{{ idx }}.conf"
    loop: "{{ groups['all'] }}"
    loop_control:
    index_var: idx
```
	
## Verzweigung

```
- name: Install EPEL on RHEL family
  dnf:
    name: epel-release
    state: present
  when: ansible_os_family == "RedHat"
```

```
- name: Enable UFW on Ubuntu
  ufw:
    state: enabled
  when: ansible_distribution == "Ubuntu"
```