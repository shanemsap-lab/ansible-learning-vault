# Troubleshooting: ansible-inventory-grapher on macOS

**Date**: November 28, 2024  
**Issue**: `pip` command not found on macOS when trying to install ansible-inventory-grapher

## Problem Description

When attempting to install `ansible-inventory-grapher` using pip, received the error:
```bash
zsh: command not found: pip
```

This occurred because Python and pip are not installed by default on recent versions of macOS.

## Solution

### Step 1: Install Homebrew (if not already installed)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Step 2: Install Python via Homebrew
```bash
brew install python
```

This installs both Python 3 and pip3.

### Step 3: Install ansible-inventory-grapher
```bash
pip3 install ansible-inventory-grapher
```

### Step 4 (Optional): Create pip alias
To use `pip` instead of `pip3`:
```bash
echo "alias pip='pip3'" >> ~/.zshrc
source ~/.zshrc
```

## Using ansible-inventory-grapher

### Initial Error with Inventory File
When first running the tool, encountered:
```bash
ansible-inventory-grapher -i hosts demohosts
[WARNING]: Unable to parse /Users/shane.sapiente/ansible-book/hosts as an inventory source
[WARNING]: No inventory was parsed, only implicit localhost is available
[WARNING]: Could not match supplied host pattern, ignoring: demohosts
```

**Root causes identified:**
1. The inventory file was named `hosts.ini`, not `hosts`
2. The group name in the inventory was `[vagrant]`, not `demohosts`

### Correct Usage
```bash
# Use the correct filename and group name
ansible-inventory-grapher -i hosts.ini vagrant
```

## Understanding the Output

The tool outputs DOT format graph representation:
```
digraph "vagrant" {
  rankdir=TB;
  "127_0_0_1" [shape=record style=rounded label=<...>]
  "all" [shape=record label=<...>]
  "vagrant" [shape=record label=<...>]
  "all" -> "vagrant";
  "vagrant" -> "127_0_0_1";
}
```

This shows the hierarchy:
- `all` (top-level implicit group)
  - `vagrant` (your defined group)
    - `127.0.0.1` (your actual host)

## Creating Visual Diagrams

### Install Graphviz
```bash
brew install graphviz
```

### Generate PNG Image
```bash
ansible-inventory-grapher -i hosts.ini vagrant | dot -Tpng -o inventory-graph.png
```

### View the Image
```bash
open inventory-graph.png
```

**Note**: Successful execution returns no terminal output - the PNG file is created silently.

## Key Takeaways

1. **macOS requires manual Python/pip installation** via Homebrew
2. **Always verify inventory file names** - use the actual filename, not assumed names
3. **Group names must match** what's defined in the inventory file
4. **DOT format output** is the raw graph data - convert to images for visualization
5. **Silent success** - if no error appears and you get your prompt back, it worked!

## Related Files
- Inventory file: `~/ansible-book/hosts.ini`
- Generated diagram: `~/ansible-book/inventory-graph.png`

## Tags
#ansible #troubleshooting #macos #python #pip #inventory #visualization
