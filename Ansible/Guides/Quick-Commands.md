# ⚡ Quick Command Reference

**Your go-to cheat sheet for Ansible commands**

---

## 🚀 Most Used Commands

### Ansible Basics
```bash
# Check version
ansible --version

# Test connectivity to all hosts
ansible -i inventory.ini all -m ping

# Test connectivity to specific group
ansible -i inventory.ini webservers -m ping

# Run ad-hoc command
ansible -i inventory.ini all -a "uptime"
ansible -i inventory.ini all -a "df -h"

# Run playbook
ansible-playbook -i inventory.ini playbook.yml

# Run playbook with verbose output
ansible-playbook -i inventory.ini playbook.yml -v    # verbose
ansible-playbook -i inventory.ini playbook.yml -vv   # more verbose
ansible-playbook -i inventory.ini playbook.yml -vvv  # debug level
ansible-playbook -i inventory.ini playbook.yml -vvvv # connection debug

# Dry run (check mode) - shows what WOULD change
ansible-playbook -i inventory.ini playbook.yml --check

# Show file differences
ansible-playbook -i inventory.ini playbook.yml --diff

# Dry run + diff (best for safety!)
ansible-playbook -i inventory.ini playbook.yml --check --diff

# Run with extra variables
ansible-playbook -i inventory.ini playbook.yml -e "var_name=value"
ansible-playbook -i inventory.ini playbook.yml -e "env=production"

# Limit to specific hosts
ansible-playbook -i inventory.ini playbook.yml --limit webserver1
ansible-playbook -i inventory.ini playbook.yml --limit "webservers"

# Run specific tags only
ansible-playbook -i inventory.ini playbook.yml --tags "install,config"

# Skip specific tags
ansible-playbook -i inventory.ini playbook.yml --skip-tags "slow_tasks"

# Start at specific task
ansible-playbook -i inventory.ini playbook.yml --start-at-task="Install nginx"
```

---

## 📦 Module Usage

### Ad-Hoc with Modules
```bash
# Using ping module
ansible -i inventory.ini all -m ping

# Using setup module (gather facts)
ansible -i inventory.ini all -m setup

# Using setup with filter
ansible -i inventory.ini all -m setup -a "filter=ansible_os_family"

# Using command module
ansible -i inventory.ini all -m command -a "uptime"

# Using shell module (allows pipes, redirects)
ansible -i inventory.ini all -m shell -a "ps aux | grep nginx"

# Using copy module
ansible -i inventory.ini all -m copy -a "src=/local/file dest=/remote/path"

# Using file module
ansible -i inventory.ini all -m file -a "path=/tmp/test state=directory"

# Using service module
ansible -i inventory.ini all -m service -a "name=nginx state=restarted" --become

# Using apt module (requires sudo)
ansible -i inventory.ini all -m apt -a "name=htop state=present" --become
```

---

## 🔐 Ansible Vault

```bash
# Create encrypted file
ansible-vault create secrets.yml

# Edit encrypted file
ansible-vault edit secrets.yml

# View encrypted file (read-only)
ansible-vault view secrets.yml

# Encrypt existing file
ansible-vault encrypt vars/passwords.yml

# Decrypt file
ansible-vault decrypt vars/passwords.yml

# Change vault password
ansible-vault rekey secrets.yml

# Run playbook with vault password prompt
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass

# Run playbook with vault password file
ansible-playbook -i inventory.ini playbook.yml --vault-password-file=~/.vault_pass

# Encrypt string for inline use
ansible-vault encrypt_string 'my_secret_password' --name 'db_password'
```

---

## 🌟 Ansible Galaxy

```bash
# Search for roles
ansible-galaxy search nginx
ansible-galaxy search mysql

# Install role
ansible-galaxy install geerlingguy.docker

# Install role to specific directory
ansible-galaxy install geerlingguy.docker -p ./roles

# Install from requirements file
ansible-galaxy install -r requirements.yml

# List installed roles
ansible-galaxy list

# Remove role
ansible-galaxy remove geerlingguy.docker

# Initialize new role structure
ansible-galaxy init roles/my_role

# Show role info
ansible-galaxy info geerlingguy.docker
```

### requirements.yml example:
```yaml
---
roles:
  - name: geerlingguy.docker
    version: "6.1.0"
  
  - name: geerlingguy.nginx
    version: "3.1.4"

  - src: https://github.com/username/custom-role.git
    name: custom_role
    version: main
```

---

## 📚 Documentation & Help

```bash
# View module documentation
ansible-doc apt
ansible-doc copy
ansible-doc template

# List all available modules
ansible-doc -l

# Search for modules
ansible-doc -l | grep docker

# View plugin documentation
ansible-doc -t connection ssh

# View available plugins
ansible-doc -t lookup -l
```

---

## 🐳 Vagrant Commands (Your Lab)

```bash
# Start container
vagrant up

# Stop container
vagrant halt

# Restart container
vagrant reload

# Check status
vagrant status

# SSH into container
vagrant ssh

# Destroy container
vagrant destroy

# Destroy and rebuild
vagrant destroy -f && vagrant up

# Show SSH config
vagrant ssh-config
```

---

## 🧪 Linting & Testing

```bash
# Install ansible-lint
pip3 install ansible-lint --break-system-packages
# or
brew install ansible-lint

# Lint a playbook
ansible-lint playbook.yml

# Lint all playbooks in directory
ansible-lint .

# Lint with specific rules
ansible-lint -r ~/custom-rules/ playbook.yml

# Check YAML syntax
yamllint playbook.yml

# Syntax check only (no lint)
ansible-playbook playbook.yml --syntax-check
```

---

## 📊 Inventory Commands

```bash
# List all hosts in inventory
ansible -i inventory.ini all --list-hosts

# List hosts in specific group
ansible -i inventory.ini webservers --list-hosts

# Show inventory structure
ansible-inventory -i inventory.ini --list

# Show inventory as graph
ansible-inventory -i inventory.ini --graph

# Show variables for host
ansible -i inventory.ini hostname -m debug -a "var=hostvars[inventory_hostname]"
```

---

## 🎯 Useful One-Liners

```bash
# Check if package is installed on all hosts
ansible -i inventory.ini all -m command -a "dpkg -l | grep nginx"

# Restart service on all hosts
ansible -i inventory.ini all -m service -a "name=nginx state=restarted" --become

# Copy file to all hosts
ansible -i inventory.ini all -m copy -a "src=./config.conf dest=/etc/app/config.conf backup=yes" --become

# Create directory on all hosts
ansible -i inventory.ini all -m file -a "path=/opt/myapp state=directory mode=0755" --become

# Download file to control node from remote hosts
ansible -i inventory.ini all -m fetch -a "src=/var/log/app.log dest=./logs/"

# Check disk space on all hosts
ansible -i inventory.ini all -a "df -h"

# Check memory on all hosts
ansible -i inventory.ini all -a "free -m"

# Update apt cache on all Ubuntu/Debian hosts
ansible -i inventory.ini all -m apt -a "update_cache=yes" --become

# Gather facts about specific host
ansible -i inventory.ini hostname -m setup

# Run command as specific user
ansible -i inventory.ini all -a "whoami" --become --become-user=www-data
```

---

## 🔍 Debugging

```bash
# Gather facts and save to file
ansible -i inventory.ini hostname -m setup > facts.json

# Test variable substitution
ansible -i inventory.ini all -m debug -a "msg='{{ ansible_hostname }}'"

# Show all variables for host
ansible -i inventory.ini hostname -m debug -a "var=vars"

# Check which Python Ansible is using
ansible -i inventory.ini all -m shell -a "which python3"

# Test SSH connection manually
ssh -p 2200 vagrant@127.0.0.1

# Show Ansible configuration
ansible-config dump

# List Ansible configuration search paths
ansible-config view

# Show specific config value
ansible-config dump | grep inventory
```

---

## 💡 Pro Tips

### Use ansible.cfg for convenience
Create `ansible.cfg` in your project directory:
```ini
[defaults]
inventory = ./inventory.ini
host_key_checking = False
retry_files_enabled = False
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 3600

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

### Alias suggestions for ~/.bashrc or ~/.zshrc:
```bash
# Ansible shortcuts
alias ap='ansible-playbook'
alias apc='ansible-playbook --check --diff'
alias apv='ansible-playbook -vvv'
alias av='ansible-vault'
alias ag='ansible-galaxy'
alias ad='ansible-doc'

# Vagrant shortcuts
alias vu='vagrant up'
alias vh='vagrant halt'
alias vr='vagrant reload'
alias vs='vagrant ssh'
alias vd='vagrant destroy -f'
alias vst='vagrant status'
```

---

## 📋 Common Patterns

### Run playbook against localhost
```bash
ansible-playbook -i localhost, -c local playbook.yml
```

### Run playbook with sudo password prompt
```bash
ansible-playbook -i inventory.ini playbook.yml --ask-become-pass
# or
ansible-playbook -i inventory.ini playbook.yml -K
```

### Run playbook with SSH password prompt
```bash
ansible-playbook -i inventory.ini playbook.yml --ask-pass
# or
ansible-playbook -i inventory.ini playbook.yml -k
```

### Run only on hosts matching pattern
```bash
ansible-playbook -i inventory.ini playbook.yml --limit "web*.example.com"
ansible-playbook -i inventory.ini playbook.yml --limit "webservers:&production"
```

---

## 🔗 Related Notes

- [[01-What-is-Ansible|What is Ansible?]]
- [[Quick-YAML|YAML Syntax Quick Reference]]
- [[Module-Reference|Common Modules Reference]]
- [[00-Troubleshooting|Troubleshooting Guide]]

---

**Back to:** [[HOME|🏠 Home]]

**Last Updated:** {{date}}
