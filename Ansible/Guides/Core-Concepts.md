# 💡 Ansible Core Concepts (Official + Enhanced)

> **Source**: [Ansible Official Documentation](https://docs.ansible.com)  
> **Enhanced with**: ADHD-friendly formatting & practical examples  
> **Date Added**: November 28, 2024

## 🎯 Overview

These concepts are common to all uses of Ansible and form the foundation for understanding how Ansible works.

**💭 Quick Summary for Beginners:**
- **Control Node** = Your Mac (runs Ansible)
- **Managed Nodes** = Servers you configure (your Vagrant box)
- **Inventory** = List of servers (your hosts.ini file)
- **Playbook** = Instructions in YAML format
- **Tasks** = Individual actions
- **Modules** = Pre-built tools (like apt, copy, service)

---

## Core Components

### Control Node
- **Definition**: The machine from which you run Ansible CLI tools (`ansible-playbook`, `ansible`, `ansible-vault`)
- **Requirements**: 
  - Any computer that meets software requirements
  - Python installed
  - Cannot be a Windows machine
- **Options**: Laptops, shared desktops, servers, or containers (Execution Environments)
- **Multiple control nodes**: Possible, but Ansible doesn't coordinate between them

**💻 In Your Setup:** Your M1 MacBook Pro is your control node

### Managed Nodes
- **Also called**: "hosts"
- **Definition**: Target devices (servers, network appliances, or computers) you manage with Ansible
- **Key point**: Ansible is NOT normally installed on managed nodes
- **Exception**: `ansible-pull` mode (rare and not recommended)

**🐳 In Your Setup:** Your Vagrant container at 127.0.0.1:2222

### Inventory
- **Definition**: A list of managed nodes provided by one or more inventory sources
- **Also called**: "hostfile"
- **Purpose**: Defines which hosts you automate and their associated variables
- **Can specify**: IP addresses, hostnames, groups, variables
- **Organization**: Can create and nest groups for easier scaling

### Playbooks
- **Definition**: Automation blueprints in YAML format
- **Contains**: Plays (basic unit of Ansible execution)
- **Format**: Easy to read, write, share, and understand
- **Purpose**: Deploy and configure managed nodes repeatedly

### Play
- **Definition**: Main context for Ansible execution
- **Maps**: Managed nodes (hosts) to tasks
- **Contains**: Variables, roles, ordered list of tasks
- **Execution**: Can run repeatedly, loops over hosts and tasks

### Tasks
- **Definition**: Units of action in Ansible
- **Purpose**: Define "actions" to apply to managed hosts
- **Execution**: 
  - Single task via ad-hoc command
  - Multiple tasks in a playbook
- **Order**: Run in order from top to bottom

### Handlers
- **Definition**: Special form of tasks
- **Trigger**: Only execute when notified by a previous task with 'changed' status
- **Execution**: Run once after all tasks complete, regardless of how many times notified
- **Order**: Always run in the order they are defined

### Modules
- **Definition**: Code or binaries that Ansible copies to and executes on managed nodes
- **Purpose**: Discrete units of code for specific actions
- **Examples**: 
  - Administering users on databases
  - Managing VLAN interfaces on network devices
- **Usage**: Invoked with tasks
- **Format**: Grouped in collections with Fully Qualified Collection Name (FQCN)

### Roles
- **Definition**: Limited distribution of reusable Ansible content
- **Contains**: Tasks, handlers, variables, plugins, templates, files
- **Purpose**: Automatically load related content based on known file structure
- **Usage**: Must be imported into a play to use

### Collections
- **Definition**: Distribution format for Ansible content
- **Can include**: Playbooks, roles, modules, plugins
- **Access**: Install and use through Ansible Galaxy
- **Starting version**: Ansible 2.10+

## How Ansible Works

### Basic Execution Flow

1. **Select machines** from inventory
2. **Connect** to those machines (usually via SSH)
3. **Copy modules** to remote machines
4. **Execute** modules remotely
5. **Return** information about the execution

### Playbook Execution Order

1. Any `pre_tasks` defined in the play
2. Any handlers triggered by pre_tasks
3. Each role listed in `roles:` (in order)
   - Role dependencies run first (subject to tags/conditionals)
4. Any `tasks` defined in the play
5. Any handlers triggered by roles or tasks
6. Any `post_tasks` defined in the play
7. Any handlers triggered by post_tasks

### Default Behavior

- **Parallel execution**: Runs against all machines in host pattern simultaneously
- **Task order**: One task at a time, in order, on all matched machines
- **Failed hosts**: Removed from rotation for rest of playbook
- **Idempotency**: Modules check if desired state achieved; skip if already there

## Key Principles

### Idempotency
Most Ansible modules are idempotent - they check if the desired final state has already been achieved and exit without performing actions if that state exists. Repeating the task doesn't change the final state.

### Execution Control
You can modify default behavior using:
- **Strategies**: Change parallel execution patterns
- **Serial**: Limit number of hosts managed at once
- **Tags**: Run specific parts of playbooks
- **Limits**: Target specific hosts or groups

### Variables
- From `vars/`: Imported into play scope
- From `defaults/`: Lower priority variables
- Can be disabled via `public` option in `import_role`/`include_role`

## Connection Methods

- **Default**: SSH for Linux/Unix systems
- **Network devices**: `ansible.netcommon.network_cli`
- **Configuration**: Set in inventory or playbook
- **Privilege escalation**: Available when needed

## Directory Structure Best Practice

```
.
├── inventory               # Inventory file
├── group_vars/            # Variables for groups
│   ├── group1.yml
│   └── group2.yml
├── host_vars/             # Variables for specific hosts
│   └── hostname1.yml
├── site.yml               # Master playbook
├── webservers.yml         # Playbook for webserver tier
└── roles/                 # Roles directory
    ├── common/
    │   ├── tasks/
    │   ├── handlers/
    │   ├── files/
    │   ├── templates/
    │   ├── vars/
    │   ├── defaults/
    │   └── meta/
    └── webservers/
```

## Important Notes

### Version Considerations
- **Ansible 2.10+**: Most modules in collections
- **FQCN**: Use Fully Qualified Collection Names (e.g., `ansible.builtin.copy`)
- **Best practice**: Always use FQCN to avoid conflicts

### Source Control
- Keep playbooks under version control (Git recommended)
- Provides audit trail
- Enables collaboration
- Allows rollback of mistakes

## Related Topics

- [[Inventories-Official]] - How to build inventories
- [[Playbooks-Official]] - Working with playbooks  
- [[Modules-Official]] - Understanding modules
- [[Roles-Official]] - Creating and using roles

## Tags
#ansible #concepts #fundamentals #official-docs #core-components
