# Ansible.cfg

## Changing default paths

- change default behavior of Ansible (more information in [Ansible Docs](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html))
  
- save directory of playbook:
    - root directory of playbook (default, for every playbook specific)
    - global on controller:
        - path in environment variable
        - in ``~/.ansible.cfg``
        - in ``/etc/ansible/ansible.cfg``

- in general for inventory list
  - no verification neded anymore
  - testing if other controller can find managed nodes
    ```YAML
    [defaults]
    inventory = ./inventory
    ```
- or for collections (default installation and so on --> see section collections)

## Advanced Configuration
- default settings are configured for every host in every case --> not needed in every case
  - in general reconfiguration when more performance is needed

| Setting | Default | Recommended | Impact |
| -- | -- | -- | -- |
| ``forks`` | 5 | 20-50 | Parallel host execution; more forks --> more hosts at once |
| ``serial`` | all hosts | 25 % or batch count | rolling deploys, limits blast radius |
| ``gather_facts`` | true | false (when not needed) | saves 2-5 seconds per host on every play |
| ``pipelining`` | false | true | reduce SSH operations per task |
| ``fact_caching`` | memory | jsonfile | persist fact across runs, skip re-gathering |
| ``strategy`` | linear | free | fast hosts don't wait for slow ones |

example:
```YAML
[defaults]
forks = 25
gathering = smart
fact_caching = sonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 3600

[ssh_connection]
pipelining = True
```