# Ansible Playbooks (Official Guide)

> **Source**: [Ansible Official Documentation](https://docs.ansible.com)  
> **Date Added**: November 28, 2024

## What is a Playbook?

Playbooks are automation blueprints in YAML format that Ansible uses to deploy and configure managed nodes. They provide:

- **Repeatable** - Run the same configuration multiple times
- **Reusable** - Share and version control your automation
- **Simple** - Easy to read and understand
- **Powerful** - Can orchestrate complex multi-machine deployments

## Playbook Structure

### Basic Anatomy

```yaml
---
# A playbook contains one or more plays
- name: My first play          # Play 1
  hosts: webservers            # Which hosts to target
  become: yes                  # Run with sudo
  vars:                        # Variables for this play
    http_port: 80
  tasks:                       # List of tasks
    - name: Install Apache
      ansible.builtin.yum:
        name: httpd
        state: present
    
    - name: Start Apache
      ansible.builtin.service:
        name: httpd
        state: started

- name: My second play         # Play 2
  hosts: databases
  tasks:
    - name: Install MySQL
      ansible.builtin.yum:
        name: mysql-server
        state: present
```

### Key Components

1. **Play** - Maps a group of hosts to tasks
2. **Hosts** - Which machines to target (from inventory)
3. **Tasks** - Ordered list of actions to perform
4. **Modules** - The actual code that executes on hosts
5. **Handlers** - Tasks that run when notified
6. **Variables** - Values used throughout the playbook

## Creating Your First Playbook

### Hello World Example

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

### Running a Playbook

```bash
ansible-playbook playbook.yaml
```

### Understanding the Output

```
PLAY [My first play] **************************************************

TASK [Gathering Facts] ************************************************
ok: [192.0.2.50]

TASK [Ping my hosts] **************************************************
ok: [192.0.2.50]

TASK [Print message] **************************************************
ok: [192.0.2.50] => {
    "msg": "Hello world"
}

PLAY RECAP ************************************************************
192.0.2.50                 : ok=3    changed=0    unreachable=0    failed=0
```

**What this shows:**
- Play name and which hosts are targeted
- "Gathering Facts" runs implicitly (collects system info)
- Each task and its status (ok, changed, failed)
- Play recap summarizing results per host

## Task Structure

### Basic Task Format

```yaml
tasks:
  - name: Task description (always include!)
    module_name:
      parameter1: value1
      parameter2: value2
```

### Using FQCN (Fully Qualified Collection Name)

✅ **Recommended (Ansible 2.10+):**
```yaml
- name: Copy file
  ansible.builtin.copy:
    src: /source/file
    dest: /dest/file
```

⚠️ **Old style (can cause conflicts):**
```yaml
- name: Copy file
  copy:
    src: /source/file
    dest: /dest/file
```

### Common Task Examples

**Install package:**
```yaml
- name: Install nginx
  ansible.builtin.yum:
    name: nginx
    state: present
```

**Start service:**
```yaml
- name: Start nginx
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: yes
```

**Copy file:**
```yaml
- name: Copy config file
  ansible.builtin.copy:
    src: nginx.conf
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: '0644'
```

**Run command:**
```yaml
- name: Check disk space
  ansible.builtin.command: df -h
  register: disk_space
```

**Use template:**
```yaml
- name: Configure application
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/app/app.conf
```

## Handlers

Handlers are special tasks that only run when notified by other tasks that made changes.

### Defining Handlers

```yaml
---
- name: Configure web server
  hosts: webservers
  tasks:
    - name: Update nginx config
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: Restart nginx
    
    - name: Update SSL cert
      ansible.builtin.copy:
        src: cert.pem
        dest: /etc/nginx/cert.pem
      notify: Restart nginx
  
  handlers:
    - name: Restart nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

### Handler Behavior

- Only run if notified by a task that resulted in "changed" status
- Run once at the end of the play, even if notified multiple times
- Always run in the order they are defined
- Don't run if play fails (unless forced)

### Handler Patterns

**Multiple handlers for one notification:**
```yaml
tasks:
  - name: Update config
    ansible.builtin.template:
      src: app.conf.j2
      dest: /etc/app/app.conf
    notify:
      - Restart app
      - Clear cache
      - Send notification

handlers:
  - name: Restart app
    ansible.builtin.service:
      name: myapp
      state: restarted
  
  - name: Clear cache
    ansible.builtin.file:
      path: /var/cache/myapp
      state: absent
  
  - name: Send notification
    ansible.builtin.debug:
      msg: "App restarted on {{ inventory_hostname }}"
```

**Handlers with listen topics:**
```yaml
tasks:
  - name: Update web config
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify: "restart web services"

handlers:
  - name: Restart nginx
    ansible.builtin.service:
      name: nginx
      state: restarted
    listen: "restart web services"
  
  - name: Restart php-fpm
    ansible.builtin.service:
      name: php-fpm
      state: restarted
    listen: "restart web services"
```

**Flush handlers mid-play:**
```yaml
tasks:
  - name: Update config
    ansible.builtin.template:
      src: app.conf.j2
      dest: /etc/app/app.conf
    notify: Restart app
  
  - name: Flush handlers
    meta: flush_handlers
  
  - name: Verify app is running
    ansible.builtin.uri:
      url: http://localhost:8080/health
      status_code: 200
```

## Variables in Playbooks

### Defining Variables

**In playbook:**
```yaml
---
- name: Deploy application
  hosts: webservers
  vars:
    app_name: myapp
    app_port: 8080
    app_user: appuser
  tasks:
    - name: Create app user
      ansible.builtin.user:
        name: "{{ app_user }}"
        state: present
```

**From external file:**
```yaml
---
- name: Deploy application
  hosts: webservers
  vars_files:
    - vars/common.yml
    - vars/{{ env }}.yml
  tasks:
    # tasks here
```

**From command line:**
```bash
ansible-playbook playbook.yml -e "app_port=9090"
```

### Using Variables

```yaml
tasks:
  - name: Install {{ app_name }}
    ansible.builtin.yum:
      name: "{{ app_name }}"
      state: present
  
  - name: Start service
    ansible.builtin.service:
      name: "{{ app_name }}"
      state: started
  
  - name: Print info
    ansible.builtin.debug:
      msg: "{{ app_name }} running on port {{ app_port }}"
```

## Playbook Keywords

### At Play Level

```yaml
---
- name: Example play
  hosts: webservers
  remote_user: admin           # SSH user
  become: yes                  # Use sudo
  become_user: root            # Become this user
  become_method: sudo          # How to escalate
  gather_facts: yes            # Collect system info
  serial: 5                    # Run on 5 hosts at a time
  max_fail_percentage: 25      # Continue if <25% fail
  ignore_errors: yes           # Don't stop on errors
  ignore_unreachable: yes      # Ignore unreachable hosts
  any_errors_fatal: yes        # Stop entire play on any error
```

### At Task Level

```yaml
tasks:
  - name: Example task
    ansible.builtin.command: /bin/false
    when: ansible_os_family == "Debian"    # Conditional
    loop:                                   # Loop over items
      - item1
      - item2
    register: result                        # Save output
    changed_when: false                     # Control changed status
    failed_when: result.rc != 0            # Define failure
    ignore_errors: yes                      # Continue on error
    delegate_to: localhost                  # Run on different host
    run_once: true                          # Run only once
    tags:                                   # Tag for selective runs
      - configuration
      - webserver
```

## Execution Order

### Default: Top to Bottom

Playbooks execute in order:
1. Plays run top to bottom
2. Within each play, tasks run top to bottom
3. Each task runs on all hosts before moving to next task

### Example Flow

```yaml
---
- name: Play 1                  # Runs first
  hosts: webservers
  tasks:
    - name: Task 1.1            # Runs on all webservers
      ...
    - name: Task 1.2            # Then this on all webservers
      ...

- name: Play 2                  # Runs second
  hosts: databases
  tasks:
    - name: Task 2.1            # Runs on all databases
      ...
```

### Control Execution Order

**Serial execution:**
```yaml
- name: Rolling update
  hosts: webservers
  serial: 2                     # 2 hosts at a time
  tasks:
    - name: Update app
      ...
```

**Run once:**
```yaml
tasks:
  - name: Run on first host only
    ansible.builtin.command: /opt/setup.sh
    run_once: true
```

**Delegate to specific host:**
```yaml
tasks:
  - name: Add to load balancer
    ansible.builtin.uri:
      url: http://lb.example.com/add
    delegate_to: localhost
```

## Conditionals

### Basic When Condition

```yaml
tasks:
  - name: Install Apache (Debian)
    ansible.builtin.apt:
      name: apache2
      state: present
    when: ansible_os_family == "Debian"
  
  - name: Install Apache (RedHat)
    ansible.builtin.yum:
      name: httpd
      state: present
    when: ansible_os_family == "RedHat"
```

### Multiple Conditions

```yaml
tasks:
  - name: Complex condition
    ansible.builtin.debug:
      msg: "This will run"
    when:
      - ansible_distribution == "Ubuntu"
      - ansible_distribution_major_version == "20"
      - app_env == "production"
```

### Using Registered Variables

```yaml
tasks:
  - name: Check if file exists
    ansible.builtin.stat:
      path: /etc/myapp/config
    register: config_file
  
  - name: Create config if missing
    ansible.builtin.template:
      src: config.j2
      dest: /etc/myapp/config
    when: not config_file.stat.exists
```

## Loops

### Basic Loop

```yaml
tasks:
  - name: Install packages
    ansible.builtin.yum:
      name: "{{ item }}"
      state: present
    loop:
      - nginx
      - postgresql
      - redis
```

### Loop with Dictionaries

```yaml
tasks:
  - name: Create users
    ansible.builtin.user:
      name: "{{ item.name }}"
      groups: "{{ item.groups }}"
      state: present
    loop:
      - { name: 'alice', groups: 'admins' }
      - { name: 'bob', groups: 'developers' }
      - { name: 'charlie', groups: 'operators' }
```

### Loop with Register

```yaml
tasks:
  - name: Check services
    ansible.builtin.service_facts:
    register: service_state
    loop:
      - nginx
      - postgresql
    loop_control:
      loop_var: service_name
```

## Error Handling

### Ignore Errors

```yaml
tasks:
  - name: This might fail
    ansible.builtin.command: /bin/might_fail
    ignore_errors: yes
  
  - name: This will still run
    ansible.builtin.debug:
      msg: "Previous task might have failed"
```

### Custom Failure Conditions

```yaml
tasks:
  - name: Check status
    ansible.builtin.command: /usr/local/bin/check_status
    register: result
    failed_when: "'ERROR' in result.stdout"
```

### Block with Rescue

```yaml
tasks:
  - block:
      - name: Try this
        ansible.builtin.command: /bin/might_fail
      
      - name: And this
        ansible.builtin.command: /bin/also_risky
    
    rescue:
      - name: Run if block fails
        ansible.builtin.debug:
          msg: "Something failed, handling it"
    
    always:
      - name: Always run
        ansible.builtin.debug:
          msg: "This always runs"
```

## Complete Example Playbook

```yaml
---
- name: Deploy Web Application
  hosts: webservers
  become: yes
  vars:
    app_name: mywebapp
    app_port: 8080
    app_user: webapp
  
  tasks:
    - name: Install dependencies
      ansible.builtin.yum:
        name:
          - python3
          - python3-pip
          - nginx
        state: present
    
    - name: Create app user
      ansible.builtin.user:
        name: "{{ app_user }}"
        system: yes
        create_home: yes
    
    - name: Deploy application code
      ansible.builtin.git:
        repo: https://github.com/example/webapp.git
        dest: "/home/{{ app_user }}/app"
        version: main
      become_user: "{{ app_user }}"
      notify: Restart application
    
    - name: Install Python dependencies
      ansible.builtin.pip:
        requirements: "/home/{{ app_user }}/app/requirements.txt"
      become_user: "{{ app_user }}"
    
    - name: Configure nginx
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/conf.d/{{ app_name }}.conf
      notify: Reload nginx
    
    - name: Ensure nginx is started
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes
  
  handlers:
    - name: Restart application
      ansible.builtin.systemd:
        name: "{{ app_name }}"
        state: restarted
    
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

## Running Playbooks

### Basic Execution

```bash
# Run playbook
ansible-playbook playbook.yml

# With specific inventory
ansible-playbook -i inventory.ini playbook.yml

# Limit to specific hosts
ansible-playbook playbook.yml --limit webservers

# Check syntax
ansible-playbook playbook.yml --syntax-check

# Dry run (check mode)
ansible-playbook playbook.yml --check

# Show what would change (diff mode)
ansible-playbook playbook.yml --check --diff

# Verbose output
ansible-playbook playbook.yml -v
ansible-playbook playbook.yml -vvv  # More verbose
```

### Using Tags

```bash
# Run only tagged tasks
ansible-playbook playbook.yml --tags "configuration"

# Skip tagged tasks
ansible-playbook playbook.yml --skip-tags "testing"

# List all tags
ansible-playbook playbook.yml --list-tags

# List all tasks
ansible-playbook playbook.yml --list-tasks
```

## Best Practices

### Naming
✅ Always name your plays and tasks
✅ Use descriptive names
✅ Makes troubleshooting easier

### YAML Formatting
✅ Use 2-space indentation
✅ Start files with `---`
✅ Use YAML syntax for complex data
✅ Quote strings with special characters

### Organization
✅ One play per major component
✅ Group related tasks together
✅ Use roles for reusable content
✅ Keep playbooks under source control

### Idempotency
✅ Use appropriate modules (not shell/command when possible)
✅ Test playbooks can run multiple times safely
✅ Use `changed_when` to control change reporting

### Variables
✅ Use meaningful variable names
✅ Store secrets in Ansible Vault
✅ Use group_vars and host_vars for organization
✅ Document what variables are needed

## Next Steps

- Create reusable [[Roles-Official]]
- Learn about [[Variables-And-Facts-Official]]
- Explore [[Templates-Jinja2-Official]]
- Secure secrets with [[Ansible-Vault-Official]]

## Related Topics

- [[Core-Concepts-Official]] - Understanding fundamentals
- [[Inventories-Official]] - Managing your hosts
- [[Modules-Official]] - Available modules reference

## Tags
#ansible #playbooks #yaml #automation #official-docs #tasks #handlers
