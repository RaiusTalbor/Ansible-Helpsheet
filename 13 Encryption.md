# Encryption

[Computing for Geeks Ansible Reference Guide](https://computingforgeeks.com/ansible-vault-cheat-sheet-reference-guide/)

`ansible-vault encrypt secrets.yml` ... Encrypt a file    

`ansible-vault decrypt secrets.yml` ... Decrypt a file    

`ansible-vault view secrets.yml` ... View encrypted file     

`ansible-vault edit secrets.yml` ... Edit in-place     

`ansible-vault rekey secrets.yml` ... Change password     

`ansible-vault encrypt_string 'secret' --name 'db_pass'` ... Encrypt a single string     

`ansible-playbook site.yml --ask-vault-pass` ... Run playbook with vault     

`ansible-playbook site.yml --vault-password-file .vault_pass` ... Use password file     
