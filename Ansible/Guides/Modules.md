# Ansible Modules Reference (Official Guide)

> **Source**: [Ansible Official Documentation](https://docs.ansible.com)  
> **Date Added**: November 28, 2024

## What are Modules?

Modules (also called "task plugins" or "library plugins") are discrete units of code that Ansible executes on managed nodes. They are the "tools" in your Ansible workshop.

### Key Characteristics

- **Self-contained**: Each module performs a specific function
- **Idempotent**: Can run multiple times without changing the result
- **Return values**: Provide structured data about what they did
- **Cross-platform**: Many work on multiple operating systems

## Module Organization

### Ansible 2.10+ Collections

Modules are now organized in collections with Fully Qualified Collection Names (FQCN):

**Format**: `namespace.collection.module_name`

**Examples:**
- `ansible.builtin.copy`
- `ansible.builtin.service`
- `community.general.docker_container`
- `amazon.aws.ec2_instance`

### Why Use FQCN?

✅ **Benefits:**
- Avoid naming conflicts
- Clear which collection a module comes from
- Better documentation linking
- Future-proof your playbooks

⚠️ **Old style (avoid):**
```yaml
- name: Copy file
  copy:  # Which copy module?
    src: file
    dest: /path
```

✅ **Recommended:**
```yaml
- name: Copy file
  ansible.builtin.copy:  # Clear which module
    src: file
    dest: /path
```

## Using Modules

### From Command Line (Ad-Hoc)

```bash
# Basic syntax
ansible <hosts> -m <module> -a "<arguments>"

# Examples
ansible webservers -m ansible.builtin.ping
ansible all -m ansible.builtin.command -a "uptime"
ansible dbservers -m ansible.builtin.service -a "name=postgresql state=started"
```

### In Playbooks

**Simple format:**
```yaml
- name: Task description
  ansible.builtin.module_name:
    parameter1: value1
    parameter2: value2
```

**Alternative YAML format:**
```yaml
- name: Task description
  ansible.builtin.module_name:
    parameter1: value1
    parameter2: value2
    parameter3: |
      Multi-line
      value
```

## Essential Built-in Modules

### File Operations

#### copy - Copy files to remote hosts

```yaml
- name: Copy configuration file
  ansible.builtin.copy:
    src: /local/path/nginx.conf
    dest: /etc/nginx/nginx.conf
    owner: root
    group: root
    mode: '0644'
    backup: yes
```

#### template - Process Jinja2 template and copy

```yaml
- name: Deploy configuration from template
  ansible.builtin.template:
    src: app.conf.j2
    dest: /etc/app/app.conf
    owner: app
    group: app
    mode: '0640'
  notify: Restart app
```

#### file - Manage files and directories

```yaml
# Create directory
- name: Create application directory
  ansible.builtin.file:
    path: /opt/myapp
    state: directory
    owner: appuser
    group: appgroup
    mode: '0755'

# Create symlink
- name: Create symlink
  ansible.builtin.file:
    src: /opt/myapp/current
    dest: /usr/local/bin/myapp
    state: link

# Remove file
- name: Remove old config
  ansible.builtin.file:
    path: /etc/old_config
    state: absent
```

#### fetch - Fetch files from remote hosts

```yaml
- name: Fetch log file
  ansible.builtin.fetch:
    src: /var/log/app.log
    dest: /local/logs/{{ inventory_hostname }}/
    flat: yes
```

#### lineinfile - Manage lines in files

```yaml
- name: Ensure line in config
  ansible.builtin.lineinfile:
    path: /etc/hosts
    line: '192.168.1.100 myserver.example.com'
    state: present

- name: Remove line from config
  ansible.builtin.lineinfile:
    path: /etc/config
    regexp: '^#DEPRECATED'
    state: absent
```

#### blockinfile - Insert/update/remove block of lines

```yaml
- name: Add custom config block
  ansible.builtin.blockinfile:
    path: /etc/nginx/nginx.conf
    block: |
      server {
          listen 80;
          server_name example.com;
      }
    marker: "# {mark} ANSIBLE MANAGED BLOCK"
```

### Package Management

#### yum/dnf - Manage packages (RHEL/CentOS)

```yaml
- name: Install package
  ansible.builtin.yum:
    name: nginx
    state: present

- name: Install specific version
  ansible.builtin.yum:
    name: nginx-1.18.0
    state: present

- name: Install multiple packages
  ansible.builtin.yum:
    name:
      - nginx
      - postgresql
      - redis
    state: present

- name: Update all packages
  ansible.builtin.yum:
    name: '*'
    state: latest

- name: Remove package
  ansible.builtin.yum:
    name: old-package
    state: absent
```

#### apt - Manage packages (Debian/Ubuntu)

```yaml
- name: Update apt cache
  ansible.builtin.apt:
    update_cache: yes
    cache_valid_time: 3600

- name: Install package
  ansible.builtin.apt:
    name: nginx
    state: present

- name: Install with specific version
  ansible.builtin.apt:
    name: nginx=1.18.0
    state: present

- name: Upgrade all packages
  ansible.builtin.apt:
    upgrade: dist
```

#### pip - Manage Python packages

```yaml
- name: Install Python package
  ansible.builtin.pip:
    name: flask
    version: 2.0.1

- name: Install from requirements file
  ansible.builtin.pip:
    requirements: /path/to/requirements.txt

- name: Install in virtualenv
  ansible.builtin.pip:
    name: django
    virtualenv: /opt/myapp/venv
```

### Service Management

#### service - Manage services

```yaml
- name: Start service
  ansible.builtin.service:
    name: nginx
    state: started

- name: Stop service
  ansible.builtin.service:
    name: nginx
    state: stopped

- name: Restart service
  ansible.builtin.service:
    name: nginx
    state: restarted

- name: Reload service
  ansible.builtin.service:
    name: nginx
    state: reloaded

- name: Enable service at boot
  ansible.builtin.service:
    name: nginx
    enabled: yes

- name: Start and enable
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: yes
```

#### systemd - More control for systemd systems

```yaml
- name: Reload systemd daemon
  ansible.builtin.systemd:
    daemon_reload: yes

- name: Enable and start service
  ansible.builtin.systemd:
    name: myapp
    state: started
    enabled: yes
    daemon_reload: yes
```

### User and Group Management

#### user - Manage users

```yaml
- name: Create user
  ansible.builtin.user:
    name: johndoe
    comment: "John Doe"
    uid: 1040
    group: users
    groups: admin,developers
    shell: /bin/bash
    create_home: yes

- name: Remove user
  ansible.builtin.user:
    name: olduser
    state: absent
    remove: yes

- name: Add SSH key
  ansible.builtin.user:
    name: johndoe
    ssh_key_file: .ssh/id_rsa.pub
```

#### group - Manage groups

```yaml
- name: Create group
  ansible.builtin.group:
    name: developers
    gid: 1050
    state: present
```

#### authorized_key - Manage SSH authorized keys

```yaml
- name: Add SSH key for user
  ansible.builtin.authorized_key:
    user: johndoe
    state: present
    key: "{{ lookup('file', '/path/to/key.pub') }}"
```

### Command Execution

#### command - Execute commands

```yaml
- name: Run command
  ansible.builtin.command: /usr/bin/make install
  args:
    chdir: /opt/myapp
    creates: /opt/myapp/installed

# Note: Does NOT process through shell
# No pipes, redirects, or environment variables
```

#### shell - Execute through shell

```yaml
- name: Run shell command with pipes
  ansible.builtin.shell: cat /etc/hosts | grep localhost > /tmp/localhost

# Warning: Use sparingly, prefer specific modules
# Can't determine if changes were made
```

#### raw - Execute without Python

```yaml
# Useful for bootstrapping Python
- name: Bootstrap Python
  ansible.builtin.raw: yum install -y python3
```

#### script - Run local script on remote host

```yaml
- name: Run setup script
  ansible.builtin.script: /local/path/setup.sh
  args:
    creates: /opt/app/installed
```

### System Information

#### setup - Gather facts

```yaml
# Runs automatically, but can call explicitly
- name: Gather facts
  ansible.builtin.setup:

# Gather specific subset
- name: Gather only network facts
  ansible.builtin.setup:
    gather_subset:
      - network
```

#### stat - Get file/path information

```yaml
- name: Check if file exists
  ansible.builtin.stat:
    path: /etc/app/config
  register: config_file

- name: Do something if file exists
  ansible.builtin.debug:
    msg: "Config exists"
  when: config_file.stat.exists
```

#### service_facts - Gather service information

```yaml
- name: Get service facts
  ansible.builtin.service_facts:

- name: Check if service is running
  ansible.builtin.debug:
    msg: "Nginx is running"
  when: ansible_facts.services['nginx.service'].state == 'running'
```

### Network and Web

#### uri - Interact with HTTP/HTTPS

```yaml
- name: Check web service
  ansible.builtin.uri:
    url: http://localhost:8080/health
    status_code: 200

- name: POST data
  ansible.builtin.uri:
    url: http://api.example.com/endpoint
    method: POST
    body_format: json
    body:
      key: value
    headers:
      Authorization: "Bearer {{ api_token }}"
```

#### get_url - Download files

```yaml
- name: Download file
  ansible.builtin.get_url:
    url: https://example.com/file.tar.gz
    dest: /tmp/file.tar.gz
    checksum: sha256:abc123...
```

### Source Control

#### git - Manage git repositories

```yaml
- name: Clone repository
  ansible.builtin.git:
    repo: https://github.com/user/repo.git
    dest: /opt/myapp
    version: main

- name: Update to specific commit
  ansible.builtin.git:
    repo: https://github.com/user/repo.git
    dest: /opt/myapp
    version: abc123
    force: yes
```

### Archive Operations

#### unarchive - Extract archives

```yaml
- name: Extract tar.gz
  ansible.builtin.unarchive:
    src: /path/to/archive.tar.gz
    dest: /opt/myapp
    remote_src: yes

- name: Extract from local to remote
  ansible.builtin.unarchive:
    src: /local/path/archive.tar.gz
    dest: /opt/myapp
```

#### archive - Create archives

```yaml
- name: Create archive
  ansible.builtin.archive:
    path: /opt/myapp
    dest: /backup/myapp.tar.gz
    format: gz
```

### Database

#### mysql_db - Manage MySQL databases

```yaml
- name: Create database
  community.mysql.mysql_db:
    name: myapp
    state: present

- name: Import SQL dump
  community.mysql.mysql_db:
    name: myapp
    state: import
    target: /tmp/dump.sql
```

#### mysql_user - Manage MySQL users

```yaml
- name: Create MySQL user
  community.mysql.mysql_user:
    name: appuser
    password: "{{ mysql_password }}"
    priv: 'myapp.*:ALL'
    state: present
```

#### postgresql_db - Manage PostgreSQL databases

```yaml
- name: Create PostgreSQL database
  community.postgresql.postgresql_db:
    name: myapp
    owner: appuser
```

### Special Modules

#### debug - Print information

```yaml
- name: Print variable
  ansible.builtin.debug:
    var: my_variable

- name: Print message
  ansible.builtin.debug:
    msg: "The value is {{ my_variable }}"

- name: Print with verbosity
  ansible.builtin.debug:
    msg: "Only shown with -v"
    verbosity: 1
```

#### assert - Validate conditions

```yaml
- name: Validate configuration
  ansible.builtin.assert:
    that:
      - ansible_distribution == "Ubuntu"
      - ansible_distribution_major_version == "20"
    fail_msg: "Only Ubuntu 20 is supported"
    success_msg: "OS check passed"
```

#### wait_for - Wait for condition

```yaml
- name: Wait for port to be available
  ansible.builtin.wait_for:
    port: 8080
    delay: 10
    timeout: 300

- name: Wait for file to exist
  ansible.builtin.wait_for:
    path: /var/run/myapp.pid
    state: present
```

#### pause - Pause playbook execution

```yaml
- name: Pause for confirmation
  ansible.builtin.pause:
    prompt: "Press enter to continue"

- name: Pause for 30 seconds
  ansible.builtin.pause:
    seconds: 30
```

#### include_vars - Load variables from file

```yaml
- name: Load environment variables
  ansible.builtin.include_vars:
    file: "vars/{{ env }}.yml"
```

#### set_fact - Set variables

```yaml
- name: Set fact
  ansible.builtin.set_fact:
    app_version: "2.0.1"
    deployment_time: "{{ ansible_date_time.iso8601 }}"
```

## Module Return Values

All modules return data. Use `register` to capture:

```yaml
- name: Check service status
  ansible.builtin.service_facts:
  register: services

- name: Display return value
  ansible.builtin.debug:
    var: services

- name: Use returned data
  ansible.builtin.debug:
    msg: "Nginx state: {{ services.ansible_facts.services['nginx.service'].state }}"
```

### Common Return Values

- `changed`: Boolean, did anything change?
- `failed`: Boolean, did it fail?
- `msg`: String message
- `rc`: Return code (for command modules)
- `stdout`: Standard output
- `stderr`: Standard error
- `results`: List of results (when looping)

## Module Best Practices

### 1. Prefer Specific Modules Over Shell/Command

❌ **Bad:**
```yaml
- name: Install nginx
  ansible.builtin.shell: yum install -y nginx
```

✅ **Good:**
```yaml
- name: Install nginx
  ansible.builtin.yum:
    name: nginx
    state: present
```

**Why:** Specific modules are idempotent and report changes correctly.

### 2. Use check_mode When Available

```yaml
- name: Test task
  ansible.builtin.yum:
    name: nginx
    state: present
  check_mode: yes
  register: test_result
```

### 3. Handle Errors Gracefully

```yaml
- name: Task that might fail
  ansible.builtin.command: /bin/might_fail
  register: result
  failed_when: result.rc != 0 and result.rc != 2
  ignore_errors: yes
```

### 4. Use Module Documentation

```bash
# View module documentation
ansible-doc ansible.builtin.copy
ansible-doc ansible.builtin.service

# List all modules
ansible-doc -l

# Search for modules
ansible-doc -l | grep mysql
```

### 5. Use changed_when for Commands

```yaml
- name: Check configuration
  ansible.builtin.command: /usr/local/bin/check_config
  register: result
  changed_when: false  # This never changes anything
```

## Finding More Modules

### Official Sources

1. **Ansible Galaxy Collections**
   - https://galaxy.ansible.com
   - Community-contributed modules

2. **Collection Index**
   - https://docs.ansible.com/ansible/latest/collections/
   - Browse all available collections

3. **Command Line**
   ```bash
   ansible-doc -l  # List all modules
   ```

### Popular Collections

- `ansible.builtin` - Core modules (always available)
- `community.general` - General community modules
- `community.docker` - Docker modules
- `amazon.aws` - AWS modules
- `community.mysql` - MySQL modules
- `community.postgresql` - PostgreSQL modules
- `kubernetes.core` - Kubernetes modules

## Installing Collections

```bash
# Install from Galaxy
ansible-galaxy collection install community.general

# Install specific version
ansible-galaxy collection install community.general:3.0.0

# Install from requirements
ansible-galaxy collection install -r requirements.yml
```

**requirements.yml:**
```yaml
collections:
  - name: community.general
    version: ">=3.0.0"
  - name: amazon.aws
```

## Writing Custom Modules

If you can't find a module for your needs, you can write your own in Python.

**Basic structure:**
```python
#!/usr/bin/python

from ansible.module_utils.basic import AnsibleModule

def main():
    module = AnsibleModule(
        argument_spec=dict(
            name=dict(type='str', required=True),
            state=dict(type='str', default='present', choices=['present', 'absent'])
        )
    )
    
    # Your module logic here
    
    module.exit_json(changed=True, msg="Success")

if __name__ == '__main__':
    main()
```

Place in `library/` directory in your role or project.

## Next Steps

- Explore [[Playbooks-Official]] for using modules effectively
- Learn [[Variables-And-Facts-Official]] for dynamic module parameters
- Study [[Roles-Official]] for organizing module usage

## Related Topics

- [[Core-Concepts-Official]] - Understanding how modules fit in
- [[Getting-Started-Official]] - Using modules in practice
- [[Playbooks-Official]] - Orchestrating modules

## Tags
#ansible #modules #reference #official-docs #automation #builtin
