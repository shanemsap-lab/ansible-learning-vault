# Week 1: Environment Setup & First Playbook

**Phase:** Foundation (Week 1 of 4)
**Status:** 🔵 In Progress
**Started:** [DATE] | **Target Completion:** [DATE]

---

## 🎯 Week Goals

By the end of this week, you will:
- ✅ Have a working Ansible lab on your Mac
- ✅ Understand what Ansible does and why
- ✅ Run your first successful playbook
- ✅ Know basic command syntax

---

## 📋 Daily Breakdown

### Day 1: Verify Your Setup ✅

**Goal:** Confirm everything works before moving forward

**Tasks:**
- [x] Open Terminal on Mac
- [x] Run `ansible --version` (should show version info)
- [x] Navigate to project folder with Vagrantfile
- [x] Run `vagrant up` (starts container)
- [x] Run `vagrant status` (should show 'running')
- [x] Run `vagrant ssh` (connect to container)
- [x] Type 'exit' to leave container

**Verification Commands:**
```bash
ansible --version
# Expected: ansible [core 2.x.x]

vagrant up
vagrant status
# Expected: Current machine states: default running (docker)

vagrant ssh
# Should connect to Ubuntu container
exit
```

**💡 TIP:** If `vagrant up` fails, make sure Docker Desktop is running first.

**Notes:**
```
Issues encountered:


Solutions:


```

---

### Day 2: Fix Your Playbook & First Run 🔧

**Goal:** Run your first successful playbook

**Current Issue:** Your `playbook.yml` has incomplete debug task

**Tasks:**
- [x] Open `playbook.yml` in VS Code
- [x] Replace contents with corrected version
- [x] Save file
- [x] Run the playbook
- [x] Verify green 'ok' output with message

**Fixed playbook.yml:**
```yaml
---
- name: Test Ansible on Vagrant Container
  hosts: vagrant
  tasks:
    - name: Print message
      debug:
        msg: "Hello from Ansible inside Vagrant!"
```

**Run Command:**
```bash
ansible-playbook -i hosts.ini playbook.yml
```

**Expected Output:**
```
PLAY [Test Ansible on Vagrant Container] ****

TASK [Gathering Facts] ****
ok: [127.0.0.1]

TASK [Print message] ****
ok: [127.0.0.1] => {
    "msg": "Hello from Ansible inside Vagrant!"
}

PLAY RECAP ****
127.0.0.1 : ok=2 changed=0
```

**⚠️ IMPORTANT:** YAML is whitespace-sensitive. Use exactly 2 spaces for each indent level. Never use tabs.

**Output Log:**
```
[Paste your actual output here]


```

---

### Day 3: Understanding the Inventory 📝

**Goal:** Understand how Ansible knows which servers to manage

**Tasks:**
- [x] Open `hosts.ini` and study each part
- [x] Test connectivity with ping module
- [x] Run command on remote host
- [x] Understand what each line does

**Your hosts.ini explained:**
```ini
[vagrant]                    # Group name
127.0.0.1                    # IP address (localhost)
ansible_port=2200            # SSH port (Vagrant's forwarded port)
ansible_user=vagrant         # Username to login as
ansible_password=vagrant     # Password
ansible_connection=ssh       # Connection type (SSH)
ansible_python_interpreter=/usr/bin/python3  # Python path on remote
```

**Test Commands:**
```bash
# Test connectivity
ansible -i hosts.ini vagrant -m ping
# Expected: SUCCESS with 'pong'

# Run command on remote host
ansible -i hosts.ini vagrant -a "hostname"
# Expected: Shows hostname of container

# Check disk space
ansible -i hosts.ini vagrant -a "df -h"
```

**💡 TIP:** The `-m` flag specifies a module. The `-a` flag passes arguments.

**Inventory Breakdown in My Own Words:**
```




```

---

### Day 4: Ad-Hoc Commands 🚀

**Goal:** Run quick commands without playbooks

**Tasks:**
- [x] Try each ad-hoc command below
- [x] Review 'setup' output
- [ ] Identify 5 useful facts

**Ad-Hoc Commands to Practice:**
```bash
# Check disk space
ansible -i hosts.ini vagrant -a "df -h"

# Check memory
ansible -i hosts.ini vagrant -a "free -m"

# Check uptime
ansible -i hosts.ini vagrant -m command -a "uptime"

# Gather all facts about the host (lots of output!)
ansible -i hosts.ini vagrant -m setup
```

**Most Useful Facts I Discovered:**
1. 
2. 
3. 
4. 
5. 

**Fact Examples to Look For:**
- `ansible_hostname`
- `ansible_os_family`
- `ansible_distribution`
- `ansible_default_ipv4.address`
- `ansible_memtotal_mb`
- `ansible_processor_cores`

---

### Day 5: Your First Real Playbook 💪

**Goal:** Write a playbook that actually does something

**Tasks:**
- [x] Create `install_packages.yml`
- [x] Run the playbook
- [x] SSH into vagrant and verify packages
- [x] Run playbook again (notice idempotency!)

**Create install_packages.yml:**
```yaml
---
- name: Install basic packages
  hosts: vagrant
  become: yes  # Run as root (sudo)

  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes

    - name: Install htop
      apt:
        name: htop
        state: present

    - name: Install tree
      apt:
        name: tree
        state: present
```

**Run It:**
```bash
ansible-playbook -i hosts.ini install_packages.yml
```

**Verify Installation:**
```bash
vagrant ssh
htop  # Press q to quit
tree --version
exit
```

**Run Again - Notice Idempotency:**
```bash
ansible-playbook -i hosts.ini install_packages.yml
# Notice it says 'ok' not 'changed' - it's idempotent!
```

**💡 TIP:** `become: yes` is like running sudo. Required for installing packages.

**Observations:**
```
First run results:


Second run results:


What changed?:


```

---

## 🎓 Week 1 Key Learnings

### Concepts Mastered
- [ ] Control Node vs Managed Node
- [ ] Inventory files
- [ ] Basic playbook structure
- [ ] Ad-hoc commands
- [ ] Idempotency concept

### Commands I Now Know
```bash
ansible --version
ansible -i INVENTORY HOST -m MODULE
ansible -i INVENTORY HOST -a "COMMAND"
ansible-playbook -i INVENTORY PLAYBOOK.yml
vagrant up/halt/ssh/status
```

### Modules Used This Week
- `ping` - Test connectivity
- `command` - Run shell commands
- `setup` - Gather facts
- `apt` - Manage packages (Ubuntu/Debian)
- `debug` - Print messages

### My Notes & Insights
```




```

---

## ✅ Week 1 Checklist

**Environment:**
- [x] Ansible installed and verified
- [x] Vagrant container running
- [x] Can SSH into container
- [x] Docker Desktop working

**Skills:**
- [x] Fixed and ran first playbook
- [ ] Understand inventory file
- [x] Used ad-hoc commands
- [x] Created playbook that installs packages
- [ ] Understand idempotency

**Files Created:**
- [x] Fixed `playbook.yml`
- [x] `install_packages.yml`

**Documentation:**
- [ ] Completed all daily sections
- [ ] Noted troubleshooting steps
- [ ] Documented learnings

---

## 🔄 Next Steps

**Ready for Week 2?**
- [ ] All Week 1 tasks completed
- [ ] Comfortable with basic commands
- [ ] Environment stable and working

**Week 2 Preview:** [[Week-02-YAML-Modules|YAML Deep Dive & Essential Modules →]]

---

## 📚 Reference Links

- [[00-Setup-macOS|macOS Installation Guide]]
- [[00-Environment-Setup|Environment Configuration]]
- [[00-Troubleshooting|Troubleshooting Common Issues]]
- [[Quick-Commands|Command Reference]]
- [[01-What-is-Ansible|What is Ansible?]]

---

**Back to:** [[90-Day-Learning-Plan|📅 Learning Plan]] | [[HOME|🏠 Home]]
