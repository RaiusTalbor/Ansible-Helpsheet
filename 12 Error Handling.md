# Error Handling

## Syntax

``block`` (``try``)

``rescue``(``catch``)

``always`` (``finally``)
 
- risky tasks in a ``block``
- handle failures in ``rescue``
- run cleanup in ``always``


`ignore_errors: true` ... continue even if task fails for non-critical cleanup tasks    
`failed_when` ... custom failure condition; e.g. `failed_when: "'ERROR' in result.stderr"`    
`changed_when` ... custom change condition; e.g. `changed_when: "'created' in result.stdout"`    
`any_errors_fatal: true` ... stop all hosts if one fails    

## Example

```YAML
- name: Error handling demo
  hosts: rocky_nodes
  tasks:
    - block:
        - name: Try to start a non-existent service
          service:
            name: nonexistent-service
            state: started
      rescue:
        - name: Handle the failure
          debug:
            msg: "Service failed to start. Running recovery steps."
        - name: Log the failure
          shell: echo "Service failure at $(date)" >> /tmp/ansible-errors.log
      always:
        - name: This always runs regardless of success or failure
          debug:
            msg: "Cleanup complete. Block finished."
```
Output:
```bash
TASK [Try to start a non-existent service] ***********************************
fatal: [managed-rocky]: FAILED! => {"changed": false, "msg": "Could not find the requested service nonexistent-service: host"}

TASK [Handle the failure] ****************************************************
ok: [managed-rocky] => {
    "msg": "Service failed to start. Running recovery steps."
}

TASK [Log the failure] *******************************************************
changed: [managed-rocky]

TASK [This always runs regardless of success or failure] *********************
ok: [managed-rocky] => {
    "msg": "Cleanup complete. Block finished."
}

PLAY RECAP *******************************************************************
managed-rocky              : ok=4    changed=1    unreachable=0    failed=0    skiped=0    rescued=1    ignored=0
```