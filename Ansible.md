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
python3 -m pip install --user --upgrade ansible
```
