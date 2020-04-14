## 1.1. Projects

### 1.1.1. AMIs

```sh
# Clean
AWS_PROFILE=orion amicleaner --mapping-key name --mapping-values Prometheus --force-delete --full-report --keep-previous 1 --check-orphans
```

Windows

```powershell
docker run --rm -it -v ${PWD}/Dropbox/Projects/amis:/amis -v ${PWD}/Dropbox/Projects/.secrets/.aws:/root/.aws -w /amis hashicorp/packer build packer/vault.json
```

### 1.1.2. Ansible

```sh
# Encrypt sensitive files
tar cz ansible_rsa ansible_vault_pwd | gpg --symmetric --passphrase "$(echo "$ENCRYPT_KEY" | base64 --decode)" --batch --yes --cipher-algo AES256 --s2k-digest-algo SHA512 --output encrypted.tgz.gpg

# Build temporary docker image
docker build -t ansible-ubuntu-bionic -f ../dockerfiles/Dockerfile.ansible-ubuntu-bionic .

# Install docker roles
docker run --rm -it -v $(pwd):/ansible -w /ansible ansible-ubuntu-bionic ansible-galaxy install --force --role-file requirements.yml

# Run playbook
docker run --rm -it -v $(pwd):/ansible -w /ansible ansible-ubuntu-bionic ansible-playbook --connection=local --inventory 127.0.0.1, site.yml
```

### 1.1.3. Docker Base images

```sh
# Replicate hooks
for dir in */ ; do if [[ -d "$dir" && "$dir" != 'hooks/' ]]; then cp -fr hooks "$dir"; fi ; done
```

### 1.1.4. Stack

```sh
# Encrypt sensitive files
gpg --symmetric --passphrase "$(echo "$ENCRYPT_KEY" | base64 --decode)" --batch --yes --cipher-algo AES256 --s2k-digest-algo SHA512 --output .env.gpg .env
```

```sh
# Update Config
ssh prometheus docker config create prometheus.yml_v15 - < swarm/monitor-configs/prometheus.yml
```

### 1.1.5. Terraform

```sh
# Encrypt sensitive files
gpg --symmetric --passphrase "$(echo "$ENCRYPT_KEY" | base64 --decode)" --batch --yes --cipher-algo AES256 --s2k-digest-algo SHA512 --output .aws.gpg .aws
```

```powershell
docker run --rm -it -v $env:userprofile/Dropbox/Projects/terraform:/terraform -v $env:userprofile/.aws:/root/.aws -w /terraform hashicorp/terraform plan
```

```powershell
docker run --rm -it -v $env:userprofile/Dropbox/Projects/homelab/ovpn:/terraform -v $env:userprofile/.aws:/root/.aws -v $env:userprofile/.ssh:/root/.ssh -w /terraform hashicorp/terraform plan
```

## Dependencies

```sh
NVCHECKER_GITHUB_TOKEN=$GITHUB_TOKEN nvchecker source.ini && NVCHECKER_GITHUB_TOKEN=$GITHUB_TOKEN nvcmp source.ini
```

## 1.6. Git

GitHub Labels:

```sh
npm install -g github-label-sync
github-label-sync --dry-run --access-token "$GITHUB_TOKEN" --labels github-label-sync.json vladgh/docker_rsyslog
```

```sh
# Delete merged branches (MUST BE IN PRODUCTION BRANCH!!!)
for branch in $(git-show-merged-branches); do git delete-branch ${branch}; done
```

## 1.7. Vagrant

```sh
# Show all vagrant VMs
vagrant global-status

# List outdated vagrant images
vagrant box outdated --global

# Update single box
vagrant box update --box ubuntu/trusty64
vagrant box update --box ubuntu/xenial64
vagrant box update --box ubuntu/bionic64

# Prune outdated
vagrant box prune
```

## 1.9. Samba

```sh
sudo groupadd sambashare
sudo usermod -aG sambashare cosmin
sudo useradd --system --shell /bin/false --groups sambashare USERNAME
sudo passwd USERNAME
sudo smbpasswd -a USERNAME
sudo chown -R cosmin:sambashare /data/{docs,clients,pictures,tshirts,videos}
sudo find /data/{docs,clients,pictures,tshirts,videos} -type d -exec chmod 0775 {} \;
sudo find /data/{docs,clients,pictures,tshirts,videos} -type f -exec chmod 0664 {} \;
sudo systemctl restart smbd.service nmbd.service
```

Change samba password with: `sudo smbpasswd -U myUser`

## 1.11. Encryption

```sh
# Encrypt file with passphrase
gpg --symmetric --passphrase "$PASSPHRASE" --quiet --batch --yes --cipher-algo AES256 --s2k-digest-algo SHA512 --output .env.gpg .env

# Decrypt file with passphrase
gpg --decrypt --passphrase "$PASSPHRASE" --quiet --batch --yes --output .env .env.gpg

# Create base64 encoded string of the passphrase
echo "MyVeryStrongPassphrase" | base64

# Use it in your environment as a BASE64 encoded variable
export ENCRYPT_KEY64='MyVeryStrongPassphraseBASE64encoded'

# Or in a private environment variable on the CI
travis env set ENCRYPT_KEY64 "$ENCRYPT_KEY64" --private --com

# Encrypt
gpg --symmetric --passphrase "$(echo "$ENCRYPT_KEY64" | base64 --decode)" --batch --yes --cipher-algo AES256 --s2k-digest-algo SHA512 --output .env.gpg .env

# Encrypt with AWS secret key
gpg --symmetric --passphrase "$AWS_SECRET_ACCESS_KEY" --batch --yes --cipher-algo AES256 --s2k-digest-algo SHA512 --output terraform.tfvars.gpg terraform.tfvars

# Encrypt with data from Vault
vault kv get -field=credentials vgh/terraform/aws | gpg --symmetric --passphrase "$(vault kv get -field=key vgh/encrypt | base64 --decode)" --batch --yes --cipher-algo AES256 --s2k-digest-algo SHA512 --output .aws.gpg

# Decrypt (pipe to source directly)
. <( gpg --decrypt --passphrase "$(echo "$ENCRYPT_KEY64" | base64 --decode)" --batch --yes .env.gpg ) 2>/dev/null || true

# Decrypt (saving to disk)
gpg --decrypt --passphrase "$(echo "$ENCRYPT_KEY64" | base64 --decode)" --batch --yes --output .env .env.gpg

# SSH Keys

# Create
ssh-keygen -t rsa -b 4096 -C 'TravisCI' -f ~/.ssh/deploy_rsa

# Use it in your global .env as a BASE64 encoded variable
DEPLOY_RSA=$(base64 --wrap=0 ~/.ssh/deploy_rsa)

# Or in a private BASE64 encoded environment variable on the CI
travis env set DEPLOY_RSA "$(base64 --wrap=0 ~/.ssh/deploy_rsa)" --private --com

# Add to host's authorized keys
ssh-copy-id -i ~/.ssh/deploy_rsa.pub user@ssh.example.com

# Decode to file
echo "$DEPLOY_RSA" | base64 --decode --ignore-garbage > ~/.ssh/deploy_rsa
```

## 1.12. CI - Running a Container Based Docker Image Locally

Select an image from Quay.io. If you're not using a language-specific image pick travis-ruby. Open a terminal and start an interactive Docker session using the image URL:
`docker run -it quay.io/travisci/travis-ruby /bin/bash`
Switch to the travis user:
`su - travis`
Clone your git repository into the / folder of the image.
Manually install any dependencies.
Manually run your Travis CI build command.

## 1.13. SSHFS

```sh
sudo mkdir -p /Volumes/VNuc
sudo chown vlad:staff /Volumes/VNuc
sshfs -o volname=VNuc vnuc: /Volumes/VNuc
```

## 1.14. Slack

Notify Slack Hook: `./notify.sh 'la gara'`

```sh
#!/usr/bin/env sh
/usr/bin/curl -X POST -H 'Content-type: application/json' --data "{\"text\":\"${1:-}\"}" 'https://hooks.slack.com/services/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'
```

## 1.15. Misc

- Install dotfiles: `SECRETS_DIR='/Users/vlad/Dropbox/Projects/.secrets' dotfiles/install.sh`
- Release: `WRITE_CHANGELOG=true BUG_LABELS='Type: Bug' ENHANCEMENT_LABELS='Type: Enhancement' ../vgs/scripts/release.sh unreleased`
- Kill frozen ssh connection: [Enter] ~ .
- known_hosts host key has changed `ssh-keygen -R <hostname>/<ip>` or `sed -i 18d .ssh/known_hosts`
- Generate SSH Key `ssh-keygen -t rsa -b 4096 -C 'Duplicacy'`
- Add public key to remote: `ssh-copy-id user@remote_server`
- Start ssh-agent and load key: `eval "$(ssh-agent -s)"; ssh-add - <<<"$(vault kv get -field=key secrets/ansible/rsa)"`
- Certificate info `openssl x509 -text -in cert.pem`
- Certificate request info `openssl req -text -in req.pem`
- Run local script remotely thorugh ssh: `ssh pi@vpi 'bash -s' < ansible/bootstrap.sh`
- UMask directory: `sudo chmod g+s /opt/vega && sudo setfacl -R -m default:u::rwx -m default:g::rwx -m u::rwx -m g::rwx -m o::rx /opt/vega`
- Extend partition `sudo fdisk -l; sudo growpart /dev/sda 1; sudo resize2fs /dev/sda1`
- Extend LVM partition `sudo fdisk -l; sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv; sudo resize2fs /dev/ubuntu-vg/ubuntu-lv`
