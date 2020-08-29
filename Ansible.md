# Ansible

## Install

Ubuntu

```sh
sudo apt update && sudo apt install -y software-properties-common
sudo apt-add-repository -y --update ppa:ansible/ansible
sudo apt-get install -y ansible
```

CentOS

```sh
sudo yum install -y epel-release
sudo yum install -y ansible
```

Python

```sh
sudo apt install python3-pip sshpass
python3 -m pip install --user --upgrade ansible
export PATH="${PATH}:~/.local/bin"
```

## Provision Ansible on node

```sh
# become root
# become root
ansible-playbook -u ubuntu --ask-pass --ask-become-pass site.yml --limit mynode
ansible-playbook -u ubuntu --ask-pass --ask-become-pass playbooks/ansible.yml --limit mynode
# with ssh library
ansible-playbook -c paramiko -u vlad --ask-pass --ask-become-pass playbooks/ansible.yml --limit mynode
# with private key
ansible-playbook -u myuser --private-key key_rsa playbooks/ansible.yml --limit mynode
```

## Install / Update Galaxy Roles

```sh
ansible-galaxy install --force --role-file requirements.yml
```

## Run Ansible with default settings

```sh
ansible-playbook site.yml
```

## Use Ansible's Vault

<https://docs.ansible.com/ansible/latest/user_guide/vault.html>

```sh
# Add `vault_password_file = ./vault_pwd` to ansible.cfg and create the `vault_pwd` file which contains the password
ansible-vault create group_vars/all/vault.yml
ansible-vault edit group_vars/all/vault.yml
# Use VSCode
EDITOR='code --wait' ansible-vault create group_vars/all/vault.yml
EDITOR='code --wait' ansible-vault edit group_vars/all/vault.yml
```

## Use Hashicorp's Vault

<https://docs.ansible.com/ansible/latest/plugins/lookup/hashi_vault.html>

```sh
pip install upgrade hvac

export VAULT_ADDR=https://vault.ghn.me:8200
export VAULT_TOKEN=xxxxx
```

```yml
# For V2, it needs `data` after storage name, and `:data` at the end
- debug:
    msg: "{{ lookup('hashi_vault', 'secret=vgh/data/ansible/logzio:data')['token']}}"
```

## Misc

```sh
# Ping hosts
ansible all -m ping

# Gather facts
ansible all -m setup
ansible all -m setup -a 'filter=ansible_*_mb' --limit vbs

# Run ad-hoc commands on hosts
# Where `all` is the group,`-b` is become sudo, `uptime` is the command)
ansible all -b -a uptime

# Run locally
ansible-playbook --connection=local site.yml
ansible-playbook --connection=local --inventory localhost, site.yml
```

## Testing

```sh
# Create role skeleton
molecule init role myrole

# Test and destroy at the end
molecule test

# Test individual steps
molecule converge  # Just stop after executing the playbook
molecule login  # Login into the running test instance
molecule destroy  # Destroy everything at the end
```
