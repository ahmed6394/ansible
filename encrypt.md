# Protect Secret Files Using Password Vault Encryption

- Create `password_vault.txt` with a password (for example, "ahmed1234"):

```bash
echo "ahmed1234" > password_vault.txt
```

- Protect the `password_vault.txt` file:

```bash
chmod 600 password_vault.txt
```

- Encrypt the secret file using `password_vault.txt`:

```bash
ansible-vault encrypt <secret-filename.yaml> --vault-password-file password_vault.txt
```

- Check the encryption by running the playbook with the vault password:

```bash
ansible-playbook show-secret.yaml --vault-password-file password_vault.txt
```
