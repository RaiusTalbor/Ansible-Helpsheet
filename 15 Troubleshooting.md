# Troubleshooting

| Symptom | Check | Fix |
|---|---|---|
| SSH connection timeout | `ansible all -m ping -vvvv` | Verify SSH key, check firewall, confirm `ansible_user` |
| "No module named" error | `ansible_python_interpreter` in inventory | Set to `/usr/bin/python3` explicitly |
| Become password required | Prompt appears mid-run | Add `--ask-become-pass` or configure passwordless sudo |
| Stale facts | Facts from a previous run | Delete `fact_caching_connection` directory |
| Variable undefined | `-vvv` to see variable resolution | Check variable precedence (extra vars > inventory > defaults) |
| "Vault password required" | Encrypted vars without vault pass | Add `--ask-vault-pass` or `--vault-password-file` |
| SELinux denials on RHEL | `ausearch -m avc -ts recent` | Add `seboolean` or `semanage` tasks to playbook |

When all else fails, run with `-vvvv` and read the SSH negotiation output line by line. The answer is almost always there.