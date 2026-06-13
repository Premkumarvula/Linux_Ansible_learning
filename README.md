# Linux_Ansible_learning


# 🐧 Linux & Ansible From Scratch — For SRE Interviews

> **For Prem** — You work with Linux servers daily as an SRE. This course fills the gaps from "I can use SSH" to "I understand Linux internals and can automate with Ansible." Every concept is tied to what you already do in production.

---

## 🧭 Quick Mental Model: Linux ↔ Ansible ↔ What You Know

| Linux Concept | Ansible Equivalent | What You Know |
|---|---|---|
| Shell commands | Ansible modules | Running commands on EC2 |
| Shell scripts | Ansible playbooks | Automation scripts |
| SSH | Ansible connection | How you connect to servers |
| /etc/ configs | Ansible templates (Jinja2) | Editing config files |
| Users & permissions | user/group modules | IAM + OS users |
| Cron jobs | cron module | EventBridge scheduled tasks |
| Package management | yum/apt modules | Installing software |
| Systemd services | service/systemd modules | Starting/stopping ECS agent |
| Firewalld/iptables | ufw/firewalld modules | Security Groups |
| Process management | — | Monitoring in CloudWatch |
| Disk management | — | EBS volumes |
| Network debugging | — | VPC troubleshooting |

---

# 📗 PART 1: LINUX — BASIC TO ADVANCED

---

## 📦 Module 1: Linux File System & Navigation

### 1.1 Directory Structure

```
/                    ← Root (top of everything)
├── bin/             ← Essential user binaries (ls, cp, mv)
├── sbin/            ← System binaries (fdisk, iptables) — root only
├── etc/             ← Configuration files (the most important dir!)
├── home/            ← User home directories
├── var/             ← Variable data (logs, caches, spool)
│   ├── log/         ← System & app logs
│   └── lib/         ← Application data (databases, etc.)
├── tmp/             ← Temporary files (cleared on reboot)
├── opt/             ← Optional/third-party software
├── usr/             ← User programs & libraries
│   ├── bin/         ← User commands
│   ├── local/       ← Locally compiled software
│   └── share/       ← Shared data (man pages, etc.)
├── proc/            ← Virtual filesystem (process & kernel info)
├── dev/             ← Device files
├── sys/             ← Kernel & hardware info
└── root/            ← Root user's home
```

### 1.2 Navigation Commands

```bash
pwd                  # Where am I?
cd /var/log          # Go to /var/log
cd ~                 # Go to home directory
cd -                 # Go to previous directory
ls                   # List files
ls -la               # List all (including hidden) with details
ls -lhS              # List by size (human-readable)
tree /etc/nginx      # Show directory tree
```

### 1.3 File Operations

```bash
# Create
touch file.txt                    # Create empty file
mkdir -p /app/logs/archive        # Create nested dirs

# Copy & Move
cp file.txt backup.txt            # Copy
cp -r /app /app-backup            # Copy directory recursively
mv old.txt new.txt                 # Move/rename

# Delete
rm file.txt                       # Delete file
rm -rf /app/old                   # Delete directory (DANGER!)

# View
cat file.txt                      # Print entire file
less file.txt                     # Scroll through file (q to quit)
head -20 file.txt                 # First 20 lines
tail -20 file.txt                 # Last 20 lines
tail -f /var/log/syslog           # Follow log in real-time (MOST USED!)

# Search
grep "error" /var/log/syslog      # Search for "error"
grep -i "error" file               # Case-insensitive
grep -r "TODO" /app/src/           # Recursive search
grep -c "ERROR" app.log           # Count matches
find /var/log -name "*.log"       # Find files by name
find / -size +100M                # Find files > 100MB
find / -mtime -7 -name "*.log"   # Files modified in last 7 days
```

---

## 📦 Module 2: Users, Groups & Permissions

### 2.1 User Management

```bash
# Create user
useradd -m -s /bin/bash appuser    # -m = create home, -s = shell

# Set password
passwd appuser

# Delete user
userdel -r appuser                  # -r = remove home dir

# Switch user
su - appuser                        # Switch to appuser
sudo -u appuser command             # Run command as appuser

# User info
id appuser                          # UID, GID, groups
whoami                              # Current user
who                                 # Who's logged in
```

### 2.2 Groups

```bash
groupadd developers                 # Create group
usermod -aG developers appuser     # Add user to group
usermod -aG docker appuser         # Add to docker group (common!)
groups appuser                      # Show user's groups
```

### 2.3 File Permissions

```
-rwxr-xr-- 1 appuser developers 4096 Jan 1 file.txt
│├──┤├──┤├──┤
│ │    │   └── Others: r-- (read only)
│ │    └────── Group: r-x (read + execute)
│ └─────────── Owner: rwx (read + write + execute)
└───────────── Type: - (file), d (directory), l (link)

r = 4 (read)     w = 2 (write)     x = 1 (execute)
rwx = 7, r-x = 5, r-- = 4, --- = 0

Common permissions:
755 = rwxr-xr-x  (directories, scripts)
644 = rw-r--r--  (files)
600 = rw-------  (private files like SSH keys)
```

```bash
# Change permissions
chmod 755 script.sh                 # Numeric
chmod u+x script.sh                  # Symbolic (add execute for owner)
chmod -R 755 /app/                  # Recursive

# Change ownership
chown appuser:developers file.txt    # owner:group
chown -R appuser:developers /app/    # Recursive

# Sudo (run as root)
visudo                              # Edit sudoers file safely
# Add: appuser ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart myapp
```

---

## 📦 Module 3: Process Management

### 3.1 Viewing Processes

```bash
ps aux                              # All processes (most used!)
ps -ef                              # All processes (alternative)
ps aux | grep nginx                 # Find nginx processes
pgrep -f "node server.js"          # Get PID by name pattern

top                                 # Real-time process monitor
htop                                # Better top (install separately)

# Process tree
pstree -p                           # Tree view with PIDs
```

### 3.2 Managing Processes

```bash
# Start in background
./server.sh &                       # & = run in background

# Foreground/Background
jobs                                # List background jobs
fg %1                               # Bring job 1 to foreground
bg %1                               # Resume job 1 in background

# Kill processes
kill 12345                          # SIGTERM (graceful)
kill -9 12345                       # SIGKILL (force, no cleanup)
killall nginx                       # Kill all nginx processes
pkill -f "node server"             # Kill by pattern

# NoHup (survive terminal close)
nohup ./server.sh &                 # Keep running after logout
```

### 3.3 Signals

```
Signal     Number  Meaning
─────────  ──────  ────────────────────────
SIGHUP     1       Reload config (hangup)
SIGINT     2       Interrupt (Ctrl+C)
SIGTERM    15      Graceful terminate (default kill)
SIGKILL    9       Force kill (cannot be caught!)
SIGSTOP    19      Pause process
SIGCONT    18      Resume paused process
```

---

## 📦 Module 4: Systemd — Service Management

### 4.1 Systemctl Commands

```bash
# Service management
systemctl start nginx               # Start
systemctl stop nginx                # Stop
systemctl restart nginx             # Restart
systemctl reload nginx              # Reload config (no downtime)
systemctl status nginx              # Check status
systemctl enable nginx              # Start on boot
systemctl disable nginx             # Don't start on boot

# List services
systemctl list-units --type=service
systemctl list-units --type=service --state=running
systemctl list-units --type=service --state=failed

# System level
systemctl reboot
systemctl poweroff
```

### 4.2 Creating a Custom Service

```ini
# /etc/systemd/system/my-api.service
[Unit]
Description=My API Service
After=network.target
Wants=network-online.target

[Service]
Type=simple
User=appuser
Group=appuser
WorkingDirectory=/app
ExecStart=/usr/bin/node /app/server.js
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5
Environment=NODE_ENV=production
Environment=PORT=3000

# Security hardening
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/app/logs

[Install]
WantedBy=multi-user.target
```

```bash
# After creating/editing service file
systemctl daemon-reload              # Reload systemd config
systemctl start my-api
systemctl enable my-api
systemctl status my-api
```

### 4.3 Journalctl (Systemd Logs)

```bash
journalctl                          # All logs
journalctl -u nginx                 # Logs for nginx service
journalctl -u my-api -f             # Follow logs
journalctl -u my-api --since "1 hour ago"
journalctl -u my-api --since "2024-01-01"
journalctl -p err                   # Only errors
journalctl --disk-usage             # Log disk usage
```

---

## 📦 Module 5: Networking Commands

### 5.1 Network Debugging (SRE Essential!)

```bash
# Connectivity
ping 8.8.8.8                        # Test connectivity
ping -c 4 google.com                # 4 packets only
traceroute google.com               # Trace route
mtr google.com                      # Continuous traceroute

# DNS
dig google.com                      # DNS lookup
dig +short google.com               # Just the IP
nslookup google.com                 # Alternative DNS lookup
host google.com                     # Simple DNS lookup

# Ports & Connections
ss -tlnp                            # Listening TCP ports with PIDs
ss -tnp                             # Established TCP connections
netstat -tlnp                      # (older, ss is preferred)
lsof -i :3000                      # What's using port 3000?
lsof -i -P -n | grep LISTEN        # All listening ports

# HTTP debugging
curl -v http://localhost:3000/health    # Verbose HTTP request
curl -s -o /dev/null -w "%{http_code}" http://example.com  # Just status code
curl -X POST -H "Content-Type: application/json" -d '{"key":"val"}' http://api/endpoint

# Download
wget https://example.com/file.tar.gz

# Network config
ip addr show                        # Show IP addresses
ip route show                       # Show routing table
cat /etc/resolv.conf                # DNS configuration
```

### 5.2 Firewall

```bash
# firewalld (RHEL/CentOS)
firewall-cmd --state
firewall-cmd --list-all
firewall-cmd --add-port=3000/tcp --permanent
firewall-cmd --reload

# ufw (Ubuntu)
ufw status
ufw allow 3000/tcp
ufw enable
ufw deny 22/tcp
```

---

## 📦 Module 6: Disk & Memory Management

### 6.1 Disk

```bash
# Disk usage
df -h                               # Filesystem disk usage
du -sh /var/log/*                   # Directory sizes
du -sh /var/log                     # Total size of dir
du -h --max-depth=1 /               # Top-level sizes

# Filesystem
lsblk                               # List block devices
fdisk -l                            # List partitions
mount                               # Show mounted filesystems

# Mount EBS volume
mkfs -t xfs /dev/xvdf               # Format
mkdir /data
mount /dev/xvdf /data               # Mount

# Permanent mount (add to /etc/fstab)
echo "/dev/xvdf /data xfs defaults 0 0" >> /etc/fstab

# Find large files
find / -type f -size +100M -exec ls -lh {} \;
```

### 6.2 Memory

```bash
free -h                             # Memory usage
cat /proc/meminfo                   # Detailed memory info

# Swap
swapon --show                       # Show swap
dd if=/dev/zero of=/swapfile bs=1G count=4   # Create 4GB swap
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile

# OOM killer
dmesg | grep -i "out of memory"     # Check OOM events
```

---

## 📦 Module 7: Shell Scripting

### 7.1 Script Basics

```bash
#!/bin/bash
# health-check.sh — Check if API is healthy

set -euo pipefail   # Exit on error, undefined var, pipe fail

API_URL="http://localhost:3000/health"
MAX_RETRIES=5
RETRY_DELAY=10

for i in $(seq 1 $MAX_RETRIES); do
    STATUS=$(curl -s -o /dev/null -w "%{http_code}" "$API_URL")
    if [ "$STATUS" = "200" ]; then
        echo "✅ API is healthy (HTTP $STATUS)"
        exit 0
    fi
    echo "⏳ Attempt $i: API returned $STATUS, retrying in ${RETRY_DELAY}s..."
    sleep $RETRY_DELAY
done

echo "❌ API unhealthy after $MAX_RETRIES attempts"
exit 1
```

### 7.2 Useful Script Patterns

```bash
# If/else
if [ -f /app/config.yml ]; then
    echo "Config exists"
elif [ -f /app/config.json ]; then
    echo "JSON config exists"
else
    echo "No config found!"
fi

# Case statement
case "$ENV" in
    production) echo "Prod config";;
    staging)    echo "Staging config";;
    *)          echo "Unknown env";;
esac

# Functions
check_port() {
    local port=$1
    if lsof -i :$port > /dev/null 2>&1; then
        echo "Port $port is in use"
        return 1
    else
        echo "Port $port is free"
        return 0
    fi
}
check_port 3000

# Process command line args
while getopts "e:p:" opt; do
    case $opt in
        e) ENV="$OPTARG";;
        p) PORT="$OPTARG";;
    esac
done
```

---

# 📘 PART 2: ANSIBLE — CONFIGURATION MANAGEMENT

---

## 📦 Module 8: What Is Ansible & Why

### 8.1 The Problem Ansible Solves

```
Without Ansible:
┌──────────────────────────────────────────────┐
│  ssh server1 "sudo apt install nginx"          │
│  ssh server2 "sudo apt install nginx"          │
│  ssh server3 "sudo apt install nginx"          │
│  ssh server1 "sudo vi /etc/nginx/nginx.conf"   │
│  ssh server2 "sudo vi /etc/nginx/nginx.conf"   │
│  ssh server3 "sudo vi /etc/nginx/nginx.conf"   │
│  "Wait, did I configure all 50 servers?"       │
└──────────────────────────────────────────────┘

With Ansible:
┌──────────────────────────────────────────────┐
│  ansible-playbook site.yml                     │
│  → Configures ALL servers consistently          │
│  → Idempotent (run again = same result)        │
│  → Version controlled (Git)                    │
│  → Auditable (know exactly what changed)       │
└──────────────────────────────────────────────┘
```

### 8.2 Ansible vs Alternatives

```
┌──────────────┬──────────────────────────────────────┐
│ Ansible       │ Agentless, SSH-based, YAML playbooks │
│               │ Easy to learn, push model             │
├──────────────┼──────────────────────────────────────┤
│ Chef          │ Agent-based, Ruby DSL, pull model     │
├──────────────┼──────────────────────────────────────┤
│ Puppet        │ Agent-based, own DSL, pull model      │
├──────────────┼──────────────────────────────────────┤
│ SaltStack     │ Agent-based, Python, push/pull       │
└──────────────┴──────────────────────────────────────┘

Why Ansible for you:
  → No agents to install (just SSH)
  → YAML-based (like K8s, GitHub Actions)
  → Perfect for SRE (idempotent, auditable)
  → Works with AWS (EC2, ECS on EC2)
```

---

## 📦 Module 9: Ansible Setup & Inventory

### 9.1 Install

```bash
# macOS
brew install ansible

# Linux
pip install ansible
# or
sudo apt install ansible

# Verify
ansible --version
```

### 9.2 Inventory (Your Servers)

```ini
# inventory/production.ini
[webservers]
web1 ansible_host=10.0.1.10
web2 ansible_host=10.0.1.11

[appservers]
app1 ansible_host=10.0.2.10
app2 ansible_host=10.0.2.11

[dbservers]
db1 ansible_host=10.0.3.10

[production:children]
webservers
appservers
dbservers

[production:vars]
ansible_user=ec2-user
ansible_ssh_private_key_file=~/.ssh/prod-key.pem
```

```yaml
# inventory/production.yml (YAML format — preferred)
all:
  children:
    webservers:
      hosts:
        web1: { ansible_host: 10.0.1.10 }
        web2: { ansible_host: 10.0.1.11 }
    appservers:
      hosts:
        app1: { ansible_host: 10.0.2.10 }
        app2: { ansible_host: 10.0.2.11 }
    production:
      children:
        webservers:
        appservers:
      vars:
        ansible_user: ec2-user
        ansible_ssh_private_key_file: ~/.ssh/prod-key.pem
```

### 9.3 Dynamic Inventory (AWS EC2)

```bash
# Auto-discover EC2 instances
pip install boto3

# inventory/aws_ec2.yml
```

```yaml
plugin: aws_ec2
regions:
  - us-east-1
filters:
  tag:Environment: production
hostnames:
  - tag:Name
compose:
  ansible_host: private_ip_address
```

### 9.4 Ad-Hoc Commands

```bash
# Ping all servers
ansible all -i inventory/production.yml -m ping

# Check uptime
ansible appservers -i inventory/production.yml -a "uptime"

# Install package
ansible appservers -i inventory/production.yml -m apt -a "name=nginx state=present" --become

# Restart service
ansible webservers -i inventory/production.yml -m service -a "name=nginx state=restarted" --become

# Gather facts
ansible appservers -i inventory/production.yml -m setup
```

---

## 📦 Module 10: Playbooks — The Core of Ansible

### 10.1 Your First Playbook

```yaml
# playbooks/nginx.yml
- name: Install and configure Nginx
  hosts: webservers
  become: yes                    # Run as root (sudo)

  vars:
    nginx_port: 80
    worker_processes: auto

  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Start and enable Nginx
      service:
        name: nginx
        state: started
        enabled: yes

    - name: Deploy Nginx config
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/nginx.conf
      notify: Reload Nginx       # Trigger handler if config changed

    - name: Open firewall port
      ufw:
        rule: allow
        port: "{{ nginx_port }}"
        proto: tcp

  handlers:
    - name: Reload Nginx
      service:
        name: nginx
        state: reloaded
```

### 10.2 Running Playbooks

```bash
# Run playbook
ansible-playbook -i inventory/production.yml playbooks/nginx.yml

# Dry run (check mode — no changes)
ansible-playbook -i inventory/production.yml playbooks/nginx.yml --check

# Verbose output
ansible-playbook -i inventory/production.yml playbooks/nginx.yml -v   # -vv, -vvv for more

# Limit to specific hosts
ansible-playbook -i inventory/production.yml playbooks/nginx.yml --limit web1

# Tags (run only tagged tasks)
ansible-playbook -i inventory/production.yml playbooks/nginx.yml --tags "install"
```

---

## 📦 Module 11: Ansible Modules — The Building Blocks

### 11.1 Essential Modules

```yaml
# ─── Package Management ──────────────────
- name: Install packages
  apt:                              # Debian/Ubuntu
    name:
      - nginx
      - curl
      - git
    state: present

- name: Install packages (RHEL)
  yum:                              # RHEL/CentOS
    name: nginx
    state: present

# ─── Files ───────────────────────────────
- name: Create directory
  file:
    path: /app/logs
    state: directory
    mode: '0755'
    owner: appuser
    group: developers

- name: Copy file
  copy:
    src: files/app.conf
    dest: /etc/app/app.conf
    mode: '0644'

- name: Deploy config from template
  template:
    src: templates/app.conf.j2
    dest: /etc/app/app.conf

# ─── Services ────────────────────────────
- name: Ensure service is running
  service:
    name: nginx
    state: started
    enabled: yes

- name: Restart service
  systemd:
    name: my-api
    state: restarted
    daemon_reload: yes            # If service file changed

# ─── Users & Groups ──────────────────────
- name: Create user
  user:
    name: appuser
    shell: /bin/bash
    groups: docker,developers
    append: yes
    create_home: yes

- name: Add SSH key
  authorized_key:
    user: appuser
    key: "{{ lookup('file', '~/.ssh/appuser.pub') }}"

# ─── Command Execution ──────────────────
- name: Run a command
  command: /app/migrate.sh
  args:
    chdir: /app                   # Run in this directory

- name: Run shell command (supports pipes)
  shell: cat /var/log/app.log | grep ERROR | wc -l
  register: error_count

- name: Show error count
  debug:
    msg: "Found {{ error_count.stdout }} errors"

# ─── Git ────────────────────────────────
- name: Clone repo
  git:
    repo: https://github.com/org/app.git
    dest: /app
    version: main

# ─── Wait ────────────────────────────────
- name: Wait for port to be available
  wait_for:
    port: 3000
    host: localhost
    delay: 5
    timeout: 120

# ─── AWS Modules ─────────────────────────
- name: Create EC2 instance
  amazon.aws.ec2_instance:
    name: "my-server"
    image_id: ami-0c55b159cbfafe1f0
    instance_type: t3.medium
    key_name: my-key
    vpc_subnet_id: subnet-xxx
    security_group: sg-xxx
    region: us-east-1
    tags:
      Environment: production
```

---

## 📦 Module 12: Variables, Templates & Facts

### 12.1 Variable Precedence (Low → High)

```
1. Defaults in role defaults/main.yml
2. Inventory file or script group vars
3. Inventory group_vars/all
4. Playbook group_vars/all
5. Inventory host_vars/*
6. Playbook host_vars/*
7. Host facts
8. Playbook vars
9. Playbook vars_prompt
10. Playbook vars_files
11. Extra vars (ansible-playbook -e "var=val") ← WINS
```

### 12.2 Group & Host Variables

```yaml
# group_vars/production.yml
nginx_port: 80
app_port: 3000
environment: production
db_host: my-rds.cluster-xxxxx.us-east-1.rds.amazonaws.com

# group_vars/staging.yml
nginx_port: 8080
app_port: 3000
environment: staging
db_host: staging-rds.cluster-xxxxx.us-east-1.rds.amazonaws.com

# host_vars/app1.yml
app_replicas: 3
```

### 12.3 Jinja2 Templates

```jinja2
# templates/nginx.conf.j2
worker_processes {{ worker_processes | default('auto') }};

events {
    worker_connections {{ worker_connections | default(1024) }};
}

http {
    upstream api {
        {% for host in groups['appservers'] %}
        server {{ hostvars[host]['ansible_host'] }}:{{ app_port }};
        {% endfor %}
    }

    server {
        listen {{ nginx_port }};
        server_name {{ server_name }};

        location / {
            proxy_pass http://api;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location /health {
            return 200 'OK';
        }
    }
}
```

### 12.4 Ansible Facts (System Info)

```yaml
# Auto-gathered from each host
- name: Show system info
  debug:
    msg: |
      OS: {{ ansible_distribution }} {{ ansible_distribution_version }}
      CPU: {{ ansible_processor_vcpus }} cores
      RAM: {{ ansible_memtotal_mb }} MB
      IP: {{ ansible_default_ipv4.address }}
      Disk: {{ ansible_mounts[0].size_total | filesizeformat }}
```

---

## 📦 Module 13: Roles — Organizing Playbooks

### 13.1 Role Structure

```
roles/
└── nginx/
    ├── defaults/          # Default variables (lowest precedence)
    │   └── main.yml
    ├── vars/              # Role variables (higher precedence)
    │   └── main.yml
    ├── tasks/             # The actual tasks
    │   └── main.yml
    ├── handlers/          # Handlers
    │   └── main.yml
    ├── templates/         # Jinja2 templates
    │   └── nginx.conf.j2
    ├── files/             # Static files
    │   └── index.html
    └── meta/              # Dependencies
        └── main.yml
```

### 13.2 Creating a Role

```yaml
# roles/nginx/defaults/main.yml
nginx_port: 80
worker_processes: auto

# roles/nginx/tasks/main.yml
- name: Install Nginx
  apt:
    name: nginx
    state: present
    update_cache: yes

- name: Deploy Nginx config
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: Reload Nginx

- name: Ensure Nginx is running
  service:
    name: nginx
    state: started
    enabled: yes

# roles/nginx/handlers/main.yml
- name: Reload Nginx
  service:
    name: nginx
    state: reloaded
```

### 13.3 Using Roles

```yaml
# site.yml
- name: Configure webservers
  hosts: webservers
  become: yes
  roles:
    - nginx
    - { role: app, app_port: 3000 }  # With variable override
```

---

## 📦 Module 14: Advanced Ansible

### 14.1 Conditionals

```yaml
- name: Install on Debian
  apt:
    name: nginx
    state: present
  when: ansible_os_family == "Debian"

- name: Install on RedHat
  yum:
    name: nginx
    state: present
  when: ansible_os_family == "RedHat"

- name: Only in production
  debug:
    msg: "Production config"
  when: environment == "production"
```

### 14.2 Loops

```yaml
# Simple loop
- name: Install packages
  apt:
    name: "{{ item }}"
    state: present
  loop:
    - nginx
    - curl
    - git

# Loop with dict
- name: Create users
  user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
  loop:
    - { name: "appuser", groups: "docker" }
    - { name: "deploy", groups: "www-data" }
```

### 14.3 Error Handling

```yaml
- name: Try to restart service
  block:
    - name: Restart my-api
      systemd:
        name: my-api
        state: restarted
  rescue:
    - name: Service restart failed, checking logs
      command: journalctl -u my-api -n 50
      register: logs
    - name: Show logs
      debug:
        var: logs.stdout_lines
    - name: Alert team
      mail:
        to: oncall@company.com
        subject: "Service restart failed on {{ inventory_hostname }}"
  always:
    - name: Always run health check
      uri:
        url: http://localhost:3000/health
        status_code: 200
```

### 14.4 Vault (Encrypt Secrets)

```bash
# Create encrypted file
ansible-vault create group_vars/production/vault.yml
# Enter password, then edit:
# db_password: supersecret
# api_key: key-12345

# Edit encrypted file
ansible-vault edit group_vars/production/vault.yml

# Encrypt existing file
ansible-vault encrypt group_vars/production/secrets.yml

# Run playbook with vault
ansible-playbook -i inventory/production.yml site.yml --ask-vault-pass
# Or with password file
ansible-playbook -i inventory/production.yml site.yml --vault-password-file ~/.vault_pass
```

---

## 📦 Module 15: Ansible for AWS ECS

### 15.1 Provision ECS on EC2 with Ansible

```yaml
# playbooks/ecs-cluster.yml
- name: Configure ECS EC2 instances
  hosts: ecs_instances
  become: yes
  vars:
    ecs_cluster: my-cluster
    ecs_log_group: /ecs/my-cluster

  tasks:
    - name: Install ECS Agent dependencies
      yum:
        name:
          - docker
          - amazon-ecs-init
        state: present

    - name: Start Docker
      service:
        name: docker
        state: started
        enabled: yes

    - name: Add ec2-user to docker group
      user:
        name: ec2-user
        groups: docker
        append: yes

    - name: Configure ECS Agent
      template:
        src: templates/ecs.config.j2
        dest: /etc/ecs/ecs.config
      notify: Restart ECS Agent

    - name: Start ECS Agent
      service:
        name: ecs
        state: started
        enabled: yes

  handlers:
    - name: Restart ECS Agent
      service:
        name: ecs
        state: restarted
```

```jinja2
# templates/ecs.config.j2
ECS_CLUSTER={{ ecs_cluster }}
ECS_LOG_DRIVER=json-file
ECS_LOG_OPTS={"max-size":"10m","max-file":"3"}
ECS_ENABLE_TASK_IAM_ROLE=true
ECS_ENABLE_TASK_IAM_ROLE_NETWORK_HOST=true
```

---

## 🎯 Interview Questions

### Linux Beginner
1. What is the difference between `kill` and `kill -9`?
2. Explain file permissions (rwx) and how to change them.
3. What is the difference between `grep` and `find`?
4. How do you check disk usage and find large files?
5. What is the difference between `systemctl restart` and `systemctl reload`?

### Linux Advanced
6. Explain the Linux boot process (BIOS → kernel → systemd → multi-user).
7. What is a zombie process and how do you deal with it?
8. How does DNS resolution work on Linux? (nsswitch.conf, resolv.conf)
9. What is swap and when should you use it?
10. How would you troubleshoot a server that's running slow?

### Ansible
11. What is idempotency and why is it important in Ansible?
12. Explain the difference between `copy` and `template` modules.
13. What are Ansible handlers and when do they run?
14. How does Ansible differ from Terraform? When would you use each?
15. What is Ansible Vault and when would you use it?

### Scenario-Based
16. A server's disk is 100% full. How do you troubleshoot and fix it?
17. You need to configure 50 EC2 instances with Nginx + your app. How?
18. Your ECS task keeps getting OOM killed. How do you debug on the EC2 instance?
19. Design an Ansible playbook structure for a 3-tier app (web → app → db).
20. How would you use Ansible + Terraform together for infrastructure management?

---

## 📚 Recommended Learning Path

| Week | Focus | What to Do |
|------|-------|-----------|
| **1** | Linux Basics | File system, permissions, navigation (Modules 1-2) |
| **2** | Linux Admin | Processes, systemd, networking (Modules 3-5) |
| **3** | Linux Advanced | Disk, memory, shell scripting (Modules 6-7) |
| **4** | Ansible Basics | Inventory, playbooks, modules (Modules 8-11) |
| **5** | Ansible Advanced | Templates, roles, vault, ECS (Modules 12-15) |

---

## 🔑 The One-Liner

> **Linux is the OS your containers run on; Ansible is how you configure it at scale.** Know Linux to debug, know Ansible to automate.

---

*Built with ❤️ by Cline SR for Prem — Linux & Ansible from scratch*
