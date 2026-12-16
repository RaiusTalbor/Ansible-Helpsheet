# Async Tasks

- long running tasks --> block playbook --> :c

```yaml
- name: Run a long task asynchronously
  shell: sleep 15 && echo "done"
  async: 60
  poll: 0
  register: async_task

- name: Do other work while waiting
  debug:
    msg: "Doing other work while async task runs..."

- name: Check async task status
  async_status:
    jid: "{{ async_task.ansible_job_id }}"
  register: job_result
  until: job_result.finished
  retries: 10
  delay: 5
```

`async` ... sets the maximum runtime in seconds   
`poll: 0` ... command that second task will begin immediatly    
`async_status` ... polls the job ID until it completes    

execution output showing the retry loop:

```text
TASK [Run a long task asynchronously] ****************************************
changed: [managed-rocky]
changed: [managed-ubuntu]

TASK [Do other work while waiting] *******************************************
ok: [managed-rocky] => { "msg": "Doing other work while async task runs..." }

TASK [Check async task status] ***********************************************
FAILED - RETRYING: [managed-rocky]: Check async task status (10 retries left).
FAILED - RETRYING: [managed-ubuntu]: Check async task status (10 retries left).
changed: [managed-ubuntu]
changed: [managed-rocky]

TASK [Show async result] *****************************************************
ok: [managed-rocky] => { "msg": "Task complete on managed-rocky" }
```