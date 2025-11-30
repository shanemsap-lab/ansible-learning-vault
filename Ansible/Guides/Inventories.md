# Building Ansible Inventories (Official Guide)

> **Source**: [Ansible Official Documentation](https://docs.ansible.com)  
> **Date Added**: November 28, 2024

## What is an Inventory?

An inventory is a list of managed nodes (hosts) that Ansible deploys and configures. Your inventory defines:
- The managed nodes you automate
- Variables associated with those hosts
- Groups of related hosts
- Patterns for selecting hosts

## Inventory Basics

### Default Location
- **Default file**: `/etc/ansible/hosts`
- **Override**: Use `-i <path>` option at command line
- **Configuration**: Set in `ansible.cfg`

### Supported Formats
- **INI format** (most common for small inventories)
- **YAML format** (better for larger, complex inventories)
- **Dynamic inventory** (from cloud providers, LDAP, etc.)
- **Multiple sources** (combine static and dynamic)

## INI Format Examples

### Basic INI Inventory

```ini
# Ungrouped hosts
mail.example.com

[webservers]
foo.example.com
bar.example.com

[dbservers]
one.example.com
two.example.com
three.example.com
```

### With IP Addresses

```ini
[myhosts]
192.0.2.50
192.0.2.51
192.0.2.52
```

### With Aliases and Variables

```ini
[webservers]
web1 ansible_host=192.168.1.10 ansible_user=admin
web2 ansible_host=192.168.1.11 ansible_user=admin

[dbservers]
db1 ansible_host=192.168.1.20 ansible_port=2222
```

## YAML Format Examples

### Basic YAML Inventory

```yaml
ungrouped:
  hosts:
    mail.example.com:

webservers:
  hosts:
    foo.example.com:
    bar.example.com:

dbservers:
  hosts:
    one.example.com:
    two.example.com:
    three.example.com:
```

### With Unique Names and Variables

```yaml
myhosts:
  hosts:
    my_host_01:
      ansible_host: 192.0.2.50
    my_host_02:
      ansible_host: 192.0.2.51
    my_host_03:
      ansible_host: 192.0.2.52
```

### Complex Example with Metagroups

```yaml
datacenter:
  children:
    network:
      children:
        routers:
          hosts:
            router1:
              ansible_host: 192.168.1.1
        switches:
          hosts:
            switch1:
              ansible_host: 192.168.1.2
    webservers:
      hosts:
        web1:
          ansible_host: 192.168.1.10
```

## Organizing Your Inventory

### The "What, Where, When" Method

**What** - Group by topology/function:
```ini
[db]
[web]
[cache]
[monitoring]
```

**Where** - Group by location:
```ini
[datacenter_east]
[datacenter_west]
[region_us]
[region_eu]
```

**When** - Group by stage:
```ini
[development]
[test]
[staging]
[production]
```

### Using Metagroups

Organize multiple groups together:

```yaml
network:
  children:
    routers:
    switches:
    firewalls:

datacenter:
  children:
    network:
    webservers:
    dbservers:
```

## Built-in Groups

Ansible automatically creates two groups:

### all
- Contains every host in the inventory
- Always exists, even if not explicitly defined

### ungrouped
- Contains all hosts not in any other group (except `all`)

## Group Naming Best Practices

✅ **Good names:**
- `floor_19`
- `webservers_prod`
- `db_primary`

❌ **Avoid:**
- `19th_floor` (don't start with numbers)
- `web-servers` (avoid hyphens)
- `Web Servers` (avoid spaces)
- Non-unique names

**Rules:**
- Use meaningful, descriptive names
- Names are case-sensitive
- Follow variable naming guidelines
- Make them unique

## Common Inventory Variables

### Connection Variables

```ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11 ansible_port=2222
web3 ansible_host=192.168.1.12 ansible_user=admin
web4 ansible_host=192.168.1.13 ansible_connection=ssh
```

**Common connection variables:**
- `ansible_host` - Real hostname/IP to connect to
- `ansible_port` - SSH port (default 22)
- `ansible_user` - Username for SSH connection
- `ansible_connection` - Connection type (ssh, local, etc.)
- `ansible_password` - SSH password (use vault for security)
- `ansible_python_interpreter` - Python path on remote host

### Example from Your vagrant Setup

```ini
[vagrant]
127.0.0.1 ansible_port=2222 ansible_user=vagrant ansible_password=vagrant ansible_connection=ssh ansible_python_interpreter=/usr/bin/python3
```

## Variable Precedence

Variables can be defined in multiple places. From lowest to highest priority:

1. `group_vars/all`
2. `group_vars/group_name`
3. `host_vars/hostname`
4. Inventory file host variables
5. Playbook variables
6. Command line variables (`-e`)

## Dynamic Inventory

### When to Use Dynamic Inventory

- Cloud environments (AWS, Azure, GCP)
- Infrastructure that changes frequently
- Large-scale deployments
- CMDB integration

### Methods

1. **Inventory Plugins** (recommended)
   - Modern approach
   - Take advantage of latest Ansible features
   - More maintainable

2. **Inventory Scripts** (legacy)
   - Backwards compatible
   - Still supported but plugins preferred

### Enabling Inventory Plugins

In `ansible.cfg`:

```ini
[inventory]
enable_plugins = host_list, script, auto, yaml, ini, toml
```

### Example: AWS EC2 Plugin

Create `demo.aws_ec2.yml`:

```yaml
plugin: amazon.aws.aws_ec2
regions:
  - us-east-1
filters:
  tag:Environment: production
```

View the inventory:

```bash
ansible-inventory -i demo.aws_ec2.yml --graph
```

## Multiple Inventory Sources

You can use multiple inventory sources simultaneously:

```bash
# Directory with multiple inventory files
ansible-playbook -i inventory/ playbook.yml

# Multiple files
ansible-playbook -i inventory1.ini -i inventory2.yml playbook.yml
```

## Verifying Your Inventory

### List all hosts

```bash
ansible all --list-hosts
```

### List hosts in a group

```bash
ansible webservers --list-hosts
```

### View inventory structure

```bash
ansible-inventory --list
ansible-inventory --graph
```

### Ping hosts

```bash
ansible all -m ping
ansible webservers -m ping -u admin
```

## Inventory Directory Structure

For complex setups, organize in a directory:

```
inventory/
├── production/
│   ├── hosts.ini
│   ├── group_vars/
│   │   ├── all.yml
│   │   ├── webservers.yml
│   │   └── dbservers.yml
│   └── host_vars/
│       ├── web1.yml
│       └── db1.yml
└── staging/
    ├── hosts.ini
    └── group_vars/
        └── all.yml
```

## Common Patterns

### Localhost

```ini
[local]
localhost ansible_connection=local
```

### Range of Hosts

```ini
[webservers]
web[01:50].example.com

[databases]
db-[a:f].example.com
```

### Variables for Entire Groups

```ini
[webservers]
web1.example.com
web2.example.com

[webservers:vars]
http_port=80
max_clients=200
```

## Security Best Practices

### Don't store passwords in plain text!

❌ **Bad:**
```ini
web1 ansible_password=mysecretpassword
```

✅ **Good - Use SSH keys:**
```bash
ssh-copy-id user@host
```

✅ **Good - Use Ansible Vault:**
```bash
ansible-vault create group_vars/webservers/vault.yml
```

## Troubleshooting Inventory

### Common Issues

1. **"Unable to parse inventory"**
   - Check file format (INI vs YAML)
   - Verify syntax errors
   - Ensure file is readable

2. **"No hosts matched"**
   - Group name doesn't exist
   - Check group spelling
   - Verify hosts are in the group

3. **"Could not connect"**
   - Check `ansible_host` value
   - Verify SSH connectivity
   - Check `ansible_user` and credentials

### Debug Commands

```bash
# Verify inventory can be parsed
ansible-inventory -i hosts.ini --list

# Check specific host variables
ansible-inventory -i hosts.ini --host web1

# Test connectivity
ansible all -i hosts.ini -m ping -v
```

## Quick Reference

### Verify inventory file
```bash
ansible-inventory -i hosts.ini --list
```

### List all hosts
```bash
ansible all --list-hosts
```

### Ping all hosts
```bash
ansible all -m ping
```

### Run command on specific group
```bash
ansible webservers -a "uptime"
```

### Limit to specific hosts
```bash
ansible-playbook -i inventory --limit web1,web2 playbook.yml
```

## Related Files in Your Setup

- Your inventory: `~/ansible-book/hosts.ini`
- Your vagrant config: Uses `127.0.0.1` with port `2222`

## Next Steps

- Create group variables in `group_vars/`
- Define host-specific vars in `host_vars/`
- Set up SSH keys for passwordless access
- Explore dynamic inventory for cloud resources

## Related Topics

- [[Core-Concepts-Official]] - Understanding Ansible basics
- [[Playbooks-Official]] - Using your inventory in playbooks
- [[Troubleshooting-ansible-inventory-grapher]] - Visualizing inventory

## Tags
#ansible #inventory #hosts #groups #official-docs #configuration
