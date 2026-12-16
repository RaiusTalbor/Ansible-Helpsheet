# Encryption

[Computing for Geeks Ansible Reference Guide](https://computingforgeeks.com/ansible-vault-cheat-sheet-reference-guide/)

`ansible-vault encrypt secrets.yml` ... encrypt a file    

`ansible-vault decrypt secrets.yml` ... decrypt a file    

`ansible-vault view secrets.yml` ... view encrypted file     

`ansible-vault edit secrets.yml` ... edit in-place     

`ansible-vault rekey secrets.yml` ... change password     

`ansible-vault encrypt_string 'secret' --name 'db_pass'` ... encrypt a single string     

`ansible-playbook site.yml --ask-vault-pass` ... run playbook with vault     

`ansible-playbook site.yml --vault-password-file .vault_pass` ... use password file     
