# Getting Started with Ansible (Official Quick Start)

> **Source**: [Ansible Official Documentation](https://docs.ansible.com)  
> **Date Added**: November 28, 2024

## Quick Start Overview

This guide walks you through the essential steps to start using Ansible effectively.

## Prerequisites

Before starting, you need:
- A Unix/Linux control node (cannot use Windows)
- Python 3 installed
- SSH access to managed nodes
- Basic command line knowledge

## Step 1: Install Ansible

### macOS (using Homebrew)

```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python
brew install python

# Install Ansible
pip3 install ansible
```

### Linux (using pip)

```bash
# Recommended method
python3 -m pip install --user ansible

# Alternative: System package manager
# Ubuntu/Debian
sudo apt update
sudo apt install ansible

# RHEL/CentOS
sudo yum install ansible
```

### Verify Installation

```bash
ansible --version
```

You should see output showing Ansible version and Python version.

## Step 2: Create a Project Directory

```bash
# Create and enter project directory
mkdir ansible_quickstart && cd ansible_quickstart

# This structure helps with:
# - Source control
# - Reusability
# - Sharing automation
```

## Step 3: Set Up SSH Access

Ansible uses SSH to connect to managed nodes. Set up passwordless SSH:

```bash
# Generate SSH key (if you don't have one)
ssh-keygen -t rsa -b 4096

# Copy public key to managed nodes
ssh-copy-id user@managed-node-ip

# Test SSH connection
ssh user@managed-node-ip
```

### For Vagrant/Local Testing

If using Vagrant (like in your setup):
```bash
# Vagrant automatically configures SSH
vagrant ssh-config

# Or use password in inventory (not recommended for production)
```

## Step 4: Create an Inventory

### Simple INI Inventory

Create `inventory.ini`:

```ini
[myhosts]
192.0.2.50
192.0.2.51
192.0.2.52
```

### Your Vagrant Example

Create `hosts.ini`:

```ini
[vagrant]
127.0.0.1 ansible_port=2222 ansible_user=vagrant ansible_password=vagrant ansible_connection=ssh ansible_python_interpreter=/usr/bin/python3
```

### Verify Inventory

```bash
# List all hosts
ansible all --list-hosts -i inventory.ini

# Should show:
#   hosts (3):
#     192.0.2.50
#     192.0.2.51
#     192.0.2.52
```

## Step 5: Test Connectivity

### Ping All Hosts

```bash
ansible all -m ping -i inventory.ini
```

**Successful output:**
```
192.0.2.50 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

### With Different User

```bash
ansible all -m ping -i inventory.ini -u admin
```

### Your Vagrant Setup

```bash
ansible vagrant -m ping -i hosts.ini
```

## Step 6: Run Your First Ad-Hoc Command

Ad-hoc commands are one-line operations without a playbook.

### Check Uptime

```bash
ansible all -a "uptime" -i inventory.ini
```

### Get Disk Space

```bash
ansible all -m ansible.builtin.command -a "df -h" -i inventory.ini
```

### Install Package (requires sudo)

```bash
ansible webservers -m ansible.builtin.yum -a "name=httpd state=present" -i inventory.ini --become
```

### Common Ad-Hoc Commands

```bash
# Reboot servers
ansible all -m ansible.builtin.reboot -i inventory.ini --become

# Copy file
ansible all -m ansible.builtin.copy -a "src=/local/file dest=/remote/file" -i inventory.ini

# Create user
ansible all -m ansible.builtin.user -a "name=testuser state=present" -i inventory.ini --become

# Check service status
ansible all -m ansible.builtin.service -a "name=nginx" -i inventory.ini
```

## Step 7: Create Your First Playbook

Create `playbook.yaml`:

```yaml
---
- name: My first play
  hosts: myhosts
  tasks:
    - name: Ping my hosts
      ansible.builtin.ping:
    
    - name: Print message
      ansible.builtin.debug:
        msg: Hello world
```

### Run the Playbook

```bash
ansible-playbook playbook.yaml -i inventory.ini
```

## Step 8: Configuration File (Optional)

Create `ansible.cfg` in your project directory:

```ini
[defaults]
inventory = inventory.ini
remote_user = admin
host_key_checking = False
retry_files_enabled = False

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

**Benefits:**
- Don't need to specify `-i inventory.ini` every time
- Set default connection options
- Configure privilege escalation

### With Config File

```bash
# Now you can just run:
ansible all -m ping

# Instead of:
ansible all -m ping -i inventory.ini
```

## Step 9: Organizing Your Project

### Recommended Directory Structure

```
ansible_quickstart/
├── ansible.cfg           # Ansible configuration
├── inventory.ini         # Inventory file
├── playbook.yml          # Main playbook
├── group_vars/           # Variables for groups
│   ├── all.yml
│   └── webservers.yml
├── host_vars/            # Variables for specific hosts
│   └── web1.yml
├── roles/                # Reusable roles
│   └── common/
│       ├── tasks/
│       ├── handlers/
│       └── templates/
└── files/                # Static files
```

## Common Workflows

### Development Workflow

```bash
# 1. Test connectivity
ansible all -m ping

# 2. Check syntax of playbook
ansible-playbook playbook.yml --syntax-check

# 3. Dry run (don't make changes)
ansible-playbook playbook.yml --check

# 4. Run for real
ansible-playbook playbook.yml

# 5. Run with verbose output
ansible-playbook playbook.yml -v
```

### Production Workflow

```bash
# 1. Test on staging first
ansible-playbook site.yml -i staging --check

# 2. Run on staging
ansible-playbook site.yml -i staging

# 3. Limit to specific hosts in production
ansible-playbook site.yml -i production --limit web1,web2

# 4. Rolling update (few hosts at a time)
ansible-playbook site.yml -i production --limit webservers --serial 2
```

## Practical Examples

### Example 1: Install and Configure Web Server

Create `webserver.yml`:

```yaml
---
- name: Configure web servers
  hosts: webservers
  become: yes
  
  tasks:
    - name: Install nginx
      ansible.builtin.yum:
        name: nginx
        state: present
    
    - name: Start nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes
    
    - name: Copy index.html
      ansible.builtin.copy:
        content: "<h1>Hello from Ansible!</h1>"
        dest: /usr/share/nginx/html/index.html
```

Run it:
```bash
ansible-playbook webserver.yml
```

### Example 2: System Updates

Create `update.yml`:

```yaml
---
- name: Update systems
  hosts: all
  become: yes
  
  tasks:
    - name: Update all packages (RHEL)
      ansible.builtin.yum:
        name: '*'
        state: latest
      when: ansible_os_family == "RedHat"
    
    - name: Update all packages (Debian)
      ansible.builtin.apt:
        upgrade: dist
        update_cache: yes
      when: ansible_os_family == "Debian"
```

### Example 3: User Management

Create `users.yml`:

```yaml
---
- name: Manage users
  hosts: all
  become: yes
  
  vars:
    users:
      - alice
      - bob
      - charlie
  
  tasks:
    - name: Create users
      ansible.builtin.user:
        name: "{{ item }}"
        state: present
        groups: developers
        shell: /bin/bash
      loop: "{{ users }}"
    
    - name: Set up SSH keys
      ansible.builtin.authorized_key:
        user: "{{ item }}"
        state: present
        key: "{{ lookup('file', 'keys/' + item + '.pub') }}"
      loop: "{{ users }}"
```

## Troubleshooting Common Issues

### Issue: "Permission denied (publickey)"

```bash
# Solution 1: Use password authentication
ansible all -m ping -k

# Solution 2: Copy SSH key
ssh-copy-id user@host

# Solution 3: Specify SSH key
ansible all -m ping --private-key ~/.ssh/id_rsa
```

### Issue: "Unable to parse inventory"

```bash
# Check inventory syntax
ansible-inventory -i inventory.ini --list

# Verify file format (INI vs YAML)
# Make sure groups are in [brackets]
# Check for syntax errors
```

### Issue: "Host unreachable"

```bash
# Test SSH manually
ssh user@host

# Check ansible_host is correct
ansible-inventory -i inventory.ini --host hostname

# Verify network connectivity
ping hostname
```

### Issue: "Permission denied" when running tasks

```bash
# Add --become flag
ansible-playbook playbook.yml --become

# Ask for sudo password
ansible-playbook playbook.yml --become -K

# Specify sudo user
ansible-playbook playbook.yml --become --become-user=root
```

## Essential Commands Reference

### Inventory Commands

```bash
# List all hosts
ansible all --list-hosts

# List hosts in a group
ansible webservers --list-hosts

# View inventory structure
ansible-inventory --graph

# View inventory with variables
ansible-inventory --list

# View specific host
ansible-inventory --host web1
```

### Ad-Hoc Commands

```bash
# Ping all hosts
ansible all -m ping

# Run command
ansible all -a "command"

# Copy file
ansible all -m copy -a "src=file dest=/path"

# Install package
ansible all -m yum -a "name=package state=present" --become
```

### Playbook Commands

```bash
# Run playbook
ansible-playbook playbook.yml

# Check syntax
ansible-playbook playbook.yml --syntax-check

# Dry run
ansible-playbook playbook.yml --check

# Show differences
ansible-playbook playbook.yml --check --diff

# Limit to hosts
ansible-playbook playbook.yml --limit webservers

# Run specific tags
ansible-playbook playbook.yml --tags configuration

# List tasks
ansible-playbook playbook.yml --list-tasks

# List tags
ansible-playbook playbook.yml --list-tags

# Verbose output
ansible-playbook playbook.yml -v    # or -vv, -vvv
```

## Next Steps

Now that you have the basics:

1. **Learn more about inventories** → [[Inventories-Official]]
2. **Master playbooks** → [[Playbooks-Official]]
3. **Understand core concepts** → [[Core-Concepts-Official]]
4. **Create reusable roles** → [[Roles-Official]]
5. **Secure sensitive data** → [[Ansible-Vault-Official]]

## Real-World Learning Path

### Week 1: Foundation
- Install Ansible ✅
- Create inventory ✅
- Run ad-hoc commands ✅
- Write simple playbooks ✅

### Week 2: Intermediate
- Use variables and facts
- Work with templates (Jinja2)
- Understand handlers
- Use conditionals and loops

### Week 3: Advanced
- Create roles
- Use Ansible Vault
- Dynamic inventory
- Error handling

### Week 4: Best Practices
- Project organization
- Testing playbooks
- CI/CD integration
- Documentation

## Your Current Setup

Based on your files:

```
~/ansible-book/
├── hosts.ini          ✅ Created
├── playbook.yml       (next: create this)
└── ansible.cfg        (optional: create this)
```

**Your next action:**
```bash
cd ~/ansible-book

# Test your vagrant connection
ansible vagrant -m ping -i hosts.ini

# Create your first playbook
nano playbook.yml
```

## Resources

- **Official Docs**: https://docs.ansible.com
- **Ansible Galaxy**: https://galaxy.ansible.com (pre-built roles)
- **GitHub Examples**: https://github.com/ansible/ansible-examples
- **Community Forum**: https://forum.ansible.com

## Related Topics

- [[Setup/00-Setup-macOS]] - macOS-specific setup
- [[Troubleshooting-ansible-inventory-grapher]] - Your recent work
- [[Core-Concepts-Official]] - Understanding the fundamentals

## Tags
#ansible #getting-started #quickstart #official-docs #tutorial #setup
