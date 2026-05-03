# 1. Install Ansible on the master PC

- For example, on an instance.
- Check the version:

```bash
ansible --version
```

# 2. Copy the private key from the local machine to the master PC

- Create a keys directory on the master PC:

```bash
cd /home/ubuntu
mkdir keys
```

- If the master PC is in AWS, try this from the local machine:

```bash
scp -i "<private-key-filename.pem>" <private-key-filename.pem> ubuntu@ec2....com:/home/ubuntu/keys/
```

# 3. Set up hosts and config

- After installation, there are no `hosts` and `ansible.cfg` files, so create them manually.

## Edit hosts

```ini
[servers]
server1 ansible_host=<public-ip-of-node1/pc1>
server2 ansible_host=<public-ip-of-node2/pc2>

[servers:vars]
ansible_user=ubuntu
ansible_python_interpreter=/usr/bin/python3.14
ansible_ssh_private_key_file=/home/ubuntu/keys/<private-key-filename.pem>
```

## Edit ansible.cfg

```ini
[defaults]
host_key_checking=False
```

# 4. Check the connection

```bash
ansible -m ping servers
ansible -a "sudo apt update" servers
ansible -a "sudo apt install nginx -y" servers
```
