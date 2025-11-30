# macOS Setup Guide - Complete Walkthrough

**Your Environment:** M1 Pro MacBook Pro • macOS • Homebrew • Vagrant + Docker

---

## ✅ What You've Already Completed

You have the following installed:
- [x] Homebrew
- [x] Ansible (via Homebrew)
- [x] Vagrant
- [x] Docker Desktop (for M1 Mac)
- [x] Dockerfile created (Ubuntu 20.04 with SSH)
- [x] Vagrantfile configured (Docker provider)
- [x] hosts.ini inventory file

---

## 🏗️ The Big Picture: What You're Building

```
YOUR MAC 
   ↓ runs
VAGRANT 
   ↓ creates
DOCKER CONTAINER 
   ↓ managed by
ANSIBLE
```

### File Structure
```
your-ansible-project/
├── Dockerfile          # Recipe for target server
├── Vagrantfile         # Vagrant configuration
├── hosts.ini           # Ansible inventory
└── playbook.yml        # Ansible instructions
```

---

## 📁 File-by-File Breakdown

### 1. Dockerfile

**Purpose:** Creates your 'managed node' - the server Ansible will control

**What it does:**
```dockerfile
FROM ubuntu:20.04  # Start with Ubuntu 20.04

ENV DEBIAN_FRONTEND=noninteractive  # Don't ask questions during install

# Install SSH server so Ansible can connect
RUN apt-get update && \
    apt-get install -y openssh-server sudo && \
    mkdir -p /var/run/sshd

# Create 'vagrant' user with password 'vagrant'
# Give it sudo access without password prompt
RUN useradd -m -s /bin/bash vagrant && \
    echo 'vagrant:vagrant' | chpasswd && \
    echo 'vagrant ALL=(ALL) NOPASSWD:ALL' > /etc/sudoers.d/99-vagrant

# Allow password login via SSH
RUN sed -ri 's/^#?PasswordAuthentication .*/PasswordAuthentication yes/' /etc/ssh/sshd_config

EXPOSE 22  # Open SSH port

CMD ["/usr/sbin/sshd", "-D"]  # Start SSH server
```

**❌ PROBLEM:** Python is NOT installed! Ansible requires Python on the managed node.

**✅ FIX:** Update the apt-get line to include python3:
```dockerfile
RUN apt-get update && \
    apt-get install -y openssh-server sudo python3 && \
    mkdir -p /var/run/sshd
```

---

### 2. Vagrantfile

**Purpose:** Tells Vagrant how to create and manage your Docker container

**Your configuration:**
```ruby
Vagrant.configure("2") do |config|
  config.vm.provider "docker" do |d|
    d.build_dir = "."              # Build from Dockerfile in current folder
    d.has_ssh = true               # Enable SSH access
    d.remains_running = true       # Keep container running
    d.name = "ansible-book"        # Name the container
  end

  # SSH with username/password (not keys)
  config.ssh.username = "vagrant"
  config.ssh.password = "vagrant"
end
```

**✅ This file looks good!** No changes needed.

---

### 3. hosts.ini (Inventory)

**Purpose:** Tells Ansible which servers to manage and how to connect

**Current configuration:**
```ini
[vagrant]                                          # Group name
127.0.0.1                                          # IP address (localhost)
ansible_port=2200                                  # SSH port
ansible_user=vagrant                               # Username
ansible_password=vagrant                           # Password
ansible_connection=ssh                             # Connection type
ansible_python_interpreter=/usr/bin/python3.10    # ⚠️ WRONG PATH
```

**❌ PROBLEM:** Points to Python 3.10, but Ubuntu 20.04 has Python 3.8

**✅ FIX:** Change last line to:
```ini
[vagrant]
127.0.0.1 ansible_port=2200 ansible_user=vagrant ansible_password=vagrant ansible_connection=ssh ansible_python_interpreter=/usr/bin/python3
```

**💡 TIP:** Using `/usr/bin/python3` (without version) works across Ubuntu versions.

---

### 4. playbook.yml

**Purpose:** Tells Ansible WHAT to do (your automation script)

**Current (broken) version:**
```yaml
---
- name: Test Ansible on Vagrant Container
  hosts: vagrant
  tasks:
    - name: Print message
      debug:        # ← INCOMPLETE! Missing message parameter
```

**❌ PROBLEM:** The debug module needs a 'msg' parameter but it's missing!

**✅ FIX:**
```yaml
---
- name: Test Ansible on Vagrant Container
  hosts: vagrant
  tasks:
    - name: Print message
      debug:
        msg: "Hello from Ansible inside Vagrant!"
```

**⚠️ YAML is whitespace-sensitive!** Use exactly 2 spaces for each indent. Never tabs.

---

## 🔧 Complete Fix Procedure

### Step 1: Fix Dockerfile
```bash
# Open Dockerfile in your editor
code Dockerfile  # or vim, nano, etc.

# Change line 5-7 to:
RUN apt-get update && \
    apt-get install -y openssh-server sudo python3 && \
    mkdir -p /var/run/sshd
```

### Step 2: Fix hosts.ini
```bash
# Replace entire file with:
[vagrant]
127.0.0.1 ansible_port=2200 ansible_user=vagrant ansible_password=vagrant ansible_connection=ssh ansible_python_interpreter=/usr/bin/python3
```

### Step 3: Fix playbook.yml
```bash
# Replace entire file with:
---
- name: Test Ansible on Vagrant Container
  hosts: vagrant
  tasks:
    - name: Print message
      debug:
        msg: "Hello from Ansible inside Vagrant!"
```

### Step 4: Rebuild Container
```bash
# Stop and remove old container
vagrant destroy -f

# Rebuild and start fresh
vagrant up
```

### Step 5: Test SSH
```bash
# Test connection
vagrant ssh

# You should see: vagrant@xxxxxxx:~$
# Type 'exit' to leave
```

### Step 6: Test Ansible
```bash
# Test connectivity
ansible -i hosts.ini vagrant -m ping

# Expected output:
# 127.0.0.1 | SUCCESS => {
#     "changed": false,
#     "ping": "pong"
# }
```

### Step 7: Run Your Playbook! 🎉
```bash
ansible-playbook -i hosts.ini playbook.yml

# Expected output:
# PLAY [Test Ansible on Vagrant Container] ****
# 
# TASK [Gathering Facts] ****
# ok: [127.0.0.1]
# 
# TASK [Print message] ****
# ok: [127.0.0.1] => {
#     "msg": "Hello from Ansible inside Vagrant!"
# }
# 
# PLAY RECAP ****
# 127.0.0.1 : ok=2 changed=0
```

**✅ Success!** If you see `ok=2 changed=0` - your Ansible setup is working!

---

## 🚨 Troubleshooting Common Errors

### "Connection refused" or "port 22: Connection refused"

**Cause:** Docker Desktop not running or container not started

**Solution:**
```bash
# Make sure Docker Desktop is running (check menu bar)

# Check vagrant status
vagrant status

# Should show: default running (docker)

# If not running:
vagrant up
```

---

### "Permission denied" or "Authentication failed"

**Cause:** Wrong credentials in hosts.ini

**Solution:**
```bash
# Verify hosts.ini has:
ansible_user=vagrant
ansible_password=vagrant

# Also check Vagrantfile has:
config.ssh.username = "vagrant"
config.ssh.password = "vagrant"
```

---

### "Python interpreter not found"

**Cause:** Python not installed in container OR wrong path

**Solution:**
```bash
# 1. Make sure Dockerfile has python3 installed
# 2. Rebuild container:
vagrant destroy -f
vagrant up

# 3. Verify Python exists:
vagrant ssh
which python3  # Should show: /usr/bin/python3
python3 --version  # Should show: Python 3.8.x
exit
```

---

### "host_key_checking" warnings

**Cause:** SSH trying to verify host key (normal for first connection)

**Solution (optional):**
Create `ansible.cfg` in your project directory:
```ini
[defaults]
host_key_checking = False
```

---

## 📋 Quick Reference: Key Commands

| Command | What It Does |
|---------|-------------|
| `vagrant up` | Start the container |
| `vagrant halt` | Stop the container |
| `vagrant status` | Check container status |
| `vagrant ssh` | SSH into container |
| `vagrant destroy -f` | Delete container |
| `vagrant destroy -f && vagrant up` | Rebuild from scratch |
| `ansible -i hosts.ini vagrant -m ping` | Test Ansible connection |
| `ansible-playbook -i hosts.ini playbook.yml` | Run a playbook |

---

## 🎯 Verification Checklist

Before moving to Week 2, verify:
- [ ] Docker Desktop is running
- [ ] `vagrant up` completes successfully
- [ ] `vagrant ssh` connects
- [ ] Python is installed in container (`python3 --version`)
- [ ] `ansible -i hosts.ini vagrant -m ping` returns SUCCESS
- [ ] `ansible-playbook -i hosts.ini playbook.yml` runs without errors
- [ ] You see "ok=2 changed=0" in playbook output

---

## 🔗 Related Notes

- [[Week-01-Environment-Setup|Week 1 Daily Guide]]
- [[00-Troubleshooting|Troubleshooting Guide]]
- [[Quick-Commands|Command Reference]]

---

## 📝 My Setup Notes

**Date Completed:** [FILL IN]

**Issues I Encountered:**
```



```

**How I Solved Them:**
```



```

**Environment Details:**
- macOS Version:
- Docker Desktop Version:
- Vagrant Version:
- Ansible Version:

---

**Back to:** [[HOME|🏠 Home]]
