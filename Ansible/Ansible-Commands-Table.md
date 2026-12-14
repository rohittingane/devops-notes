# 📋 Ansible Commands and Modules Quick Reference

Short tables for fast lookup. Full explanations are in `Ansible-Master-Cheat-Sheet.md`.

---

## 🖥️ 1. Core CLI tools

| Command | What it does | Example |
|---|---|---|
| `ansible` | Run a single module on hosts (ad-hoc) | `ansible all -m ping` |
| `ansible-playbook` | Run a playbook file | `ansible-playbook site.yml` |
| `ansible-inventory` | Show or graph the inventory | `ansible-inventory --graph` |
| `ansible-galaxy` | Install/create roles and collections | `ansible-galaxy install geerlingguy.docker` |
| `ansible-vault` | Encrypt/decrypt secret files | `ansible-vault create vault.yml` |
| `ansible-doc` | Read module documentation offline | `ansible-doc apt` |
| `ansible-config` | View/dump config settings | `ansible-config dump --only-changed` |
| `ansible --version` | Show version and config path | `ansible --version` |

---

## 🎯 2. Ad-hoc options

| Option | What it does | Example |
|---|---|---|
| `-i` | Choose inventory file | `ansible all -i inventory.ini -m ping` |
| `-m` | Module to run | `ansible web -m setup` |
| `-a` | Module arguments | `ansible all -m command -a "uptime"` |
| `-b` / `--become` | Run with sudo | `ansible all -b -m apt -a "name=git"` |
| `-u` | SSH user | `ansible all -u ubuntu -m ping` |
| `--private-key` | SSH key file | `ansible all --private-key k.pem -m ping` |
| `-e` | Extra variables | `ansible web -m debug -a "msg={{ x }}" -e "x=hi"` |
| `-f` | Parallel forks | `ansible all -f 10 -m ping` |
| `-k` | Ask SSH password | `ansible all -k -m ping` |
| `-K` | Ask sudo password | `ansible all -b -K -m ping` |

---

## 🔍 3. Host patterns

| Pattern | What it does | Example |
|---|---|---|
| `all` | Every host | `ansible all -m ping` |
| `group` | One group | `ansible web -m ping` |
| `a:b` | Group a OR b | `ansible 'web:app' -m ping` |
| `a:!b` | a but NOT b | `ansible 'all:!db' -m ping` |
| `a:&b` | In a AND b | `ansible 'web:&app' -m ping` |
| `hostname` | Single host | `ansible web-server -m ping` |
| `a,b` | Comma list | `ansible app,db -m ping` |

---

## 🚀 4. ansible-playbook flags

| Flag | What it does | Example |
|---|---|---|
| `--syntax-check` | Validate syntax only | `ansible-playbook site.yml --syntax-check` |
| `--check` | Dry run, no changes | `ansible-playbook site.yml --check` |
| `--diff` | Show file differences | `ansible-playbook site.yml --check --diff` |
| `-v` / `-vv` / `-vvv` | Increase verbosity | `ansible-playbook site.yml -vv` |
| `--limit` | Restrict to hosts | `ansible-playbook site.yml --limit web-server` |
| `--list-hosts` | Show targeted hosts | `ansible-playbook site.yml --list-hosts` |
| `--list-tasks` | Show task order | `ansible-playbook site.yml --list-tasks` |
| `--list-tags` | Show available tags | `ansible-playbook site.yml --list-tags` |
| `-e` | Extra variables (top priority) | `ansible-playbook site.yml -e "app_port=9090"` |
| `--tags` | Run only tagged tasks | `ansible-playbook site.yml --tags nginx` |
| `--skip-tags` | Skip tagged tasks | `ansible-playbook site.yml --skip-tags docker` |
| `--start-at-task` | Begin at a named task | `ansible-playbook site.yml --start-at-task "Install nginx"` |
| `--ask-vault-pass` | Prompt for vault password | `ansible-playbook db.yml --ask-vault-pass` |
| `--vault-password-file` | Read vault password from file | `ansible-playbook db.yml --vault-password-file .vault_pass` |
| `-K` | Ask sudo password | `ansible-playbook site.yml -K` |

---

## 🗂️ 5. Inventory commands

| Command | What it does | Example |
|---|---|---|
| `ansible-inventory --graph` | Tree of groups and hosts | `ansible-inventory -i inventory.ini --graph` |
| `ansible-inventory --list` | JSON dump of inventory | `ansible-inventory --list` |
| `ansible-inventory --host` | Variables for one host | `ansible-inventory --host web-server` |

---

## 📦 6. Core modules

| Module | What it does | Example |
|---|---|---|
| `ping` | Tests SSH + Python, replies pong | `ansible all -m ping` |
| `setup` | Gathers facts | `ansible web -m setup -a "filter=ansible_os_family"` |
| `apt` | Install/remove packages (Debian/Ubuntu) | `ansible all -b -m apt -a "name=git state=present update_cache=yes"` |
| `yum` / `dnf` | Packages on RedHat family | `ansible all -b -m yum -a "name=git state=present"` |
| `service` | Start/stop/enable services | `ansible web -b -m service -a "name=nginx state=started enabled=yes"` |
| `copy` | Copy a file or inline content | `ansible all -m copy -a "src=a.txt dest=/tmp/a.txt"` |
| `file` | Folders, permissions, delete | `ansible all -b -m file -a "path=/opt/app state=directory mode=0755"` |
| `template` | Render a `.j2` file to hosts | `ansible web -b -m template -a "src=a.j2 dest=/etc/a.conf"` |
| `command` | Run a command (no shell features) | `ansible all -m command -a "df -h"` |
| `shell` | Run with pipes and redirects | `ansible web -m shell -a "ps aux \| grep nginx"` |
| `lineinfile` | Ensure one line in a file | `ansible all -b -m lineinfile -a "path=/etc/motd line='Hi'"` |
| `user` | Manage users | `ansible all -b -m user -a "name=deploy groups=sudo"` |
| `group` | Manage groups | `ansible all -b -m group -a "name=devs state=present"` |
| `debug` | Print message or variable | `ansible all -m debug -a "msg=hello"` |
| `fail` | Stop with an error message | `- fail: { msg: "Stop here" }` |
| `get_url` | Download a file | `ansible all -m get_url -a "url=https://x/f dest=/tmp/f"` |
| `unarchive` | Extract archives | `ansible all -m unarchive -a "src=a.tgz dest=/opt"` |
| `cron` | Manage cron jobs | `ansible all -b -m cron -a "name=bk minute=0 job=/bin/bk"` |
| `git` | Clone repos | `ansible all -m git -a "repo=https://x/r.git dest=/opt/r"` |
| `uri` | HTTP request | `ansible web -m uri -a "url=http://localhost"` |
| `wait_for` | Wait for a port | `ansible web -m wait_for -a "port=80 timeout=30"` |
| `community.docker.docker_container` | Manage containers | `ansible web -m community.docker.docker_container -a "name=app image=nginx state=started"` |

---

## 🧱 7. Playbook keywords

| Keyword | What it does | Example |
|---|---|---|
| `hosts` | Target group for a play | `hosts: web` |
| `become` | Use sudo | `become: true` |
| `vars` | Define variables | `vars: { port: 80 }` |
| `vars_files` | Load variables from file | `vars_files: [vars.yml]` |
| `tasks` | List of jobs | `tasks:` |
| `name` | Label for play/task | `- name: Install git` |
| `register` | Save task output | `register: result` |
| `when` | Conditional | `when: ansible_os_family == "Debian"` |
| `loop` | Repeat for items | `loop: [git, curl]` |
| `notify` | Trigger a handler | `notify: Restart nginx` |
| `handlers` | Run-on-change tasks | `handlers:` |
| `tags` | Label for selective runs | `tags: [config]` |
| `ignore_errors` | Continue on failure | `ignore_errors: true` |
| `failed_when` | Custom failure rule | `failed_when: "'ERR' in result.stdout"` |
| `changed_when` | Custom changed rule | `changed_when: false` |
| `no_log` | Hide sensitive output | `no_log: true` |
| `gather_facts` | Toggle fact collection | `gather_facts: false` |
| `block` / `rescue` / `always` | try / catch / finally | `block:` |
| `roles` | Apply roles in a play | `roles: [common, nginx]` |

---

## 🔤 8. Variables, facts and Jinja2

| Item | What it does | Example |
|---|---|---|
| `{{ var }}` | Use a variable | `msg: "Port {{ app_port }}"` |
| `{{ var \| default('x') }}` | Fallback value | `{{ port \| default(80) }}` |
| `{{ var \| upper }}` | Uppercase filter | `{{ name \| upper }}` |
| `{{ item }}` | Current loop element | `name: "{{ item }}"` |
| `ansible_hostname` | Host name fact | `{{ ansible_hostname }}` |
| `ansible_os_family` | OS family fact | `when: ansible_os_family == "Debian"` |
| `ansible_distribution` | Distro fact | `{{ ansible_distribution }}` |
| `ansible_memtotal_mb` | RAM fact | `when: ansible_memtotal_mb > 2000` |
| `ansible_default_ipv4.address` | Main IP fact | `{{ ansible_default_ipv4.address }}` |
| `inventory_hostname` | Name in inventory | `{{ inventory_hostname }}` |
| `group_names` | Groups this host is in | `when: "'web' in group_names"` |
| `groups['web']` | Hosts in a group | `{{ groups['web'] }}` |
| `{% if %}` / `{% for %}` | Template logic | `{% for h in groups['web'] %}` |
| `-e "k=v"` | Override on CLI | `-e "app_env=prod"` |

---

## 🧩 9. Roles and Galaxy

| Command | What it does | Example |
|---|---|---|
| `ansible-galaxy init` | Create role skeleton | `ansible-galaxy init roles/nginx` |
| `ansible-galaxy search` | Find roles | `ansible-galaxy search nginx` |
| `ansible-galaxy install` | Install a role | `ansible-galaxy install geerlingguy.docker` |
| `ansible-galaxy install -r` | Install from requirements file | `ansible-galaxy install -r requirements.yml` |
| `ansible-galaxy install -r ... --force` | Reinstall/upgrade | `ansible-galaxy install -r requirements.yml --force` |
| `ansible-galaxy list` | List installed roles | `ansible-galaxy list` |
| `ansible-galaxy collection install` | Install a collection | `ansible-galaxy collection install community.docker` |
| `ansible-galaxy collection list` | List collections | `ansible-galaxy collection list` |

### Role folder map

| Folder/File | Purpose |
|---|---|
| `tasks/main.yml` | The work |
| `handlers/main.yml` | Restart/reload actions |
| `defaults/main.yml` | Low-priority, overridable variables |
| `vars/main.yml` | High-priority variables |
| `templates/` | `.j2` files |
| `files/` | Static files |
| `meta/main.yml` | Role metadata and dependencies |

---

## 🔐 10. Ansible Vault

| Command | What it does | Example |
|---|---|---|
| `ansible-vault create` | New encrypted file | `ansible-vault create group_vars/db/vault.yml` |
| `ansible-vault edit` | Edit encrypted file | `ansible-vault edit group_vars/db/vault.yml` |
| `ansible-vault view` | Show contents | `ansible-vault view group_vars/db/vault.yml` |
| `ansible-vault encrypt` | Encrypt existing file | `ansible-vault encrypt secrets.yml` |
| `ansible-vault decrypt` | Decrypt to plain text | `ansible-vault decrypt secrets.yml` |
| `ansible-vault rekey` | Change vault password | `ansible-vault rekey secrets.yml` |
| `--ask-vault-pass` | Prompt at run time | `ansible-playbook db.yml --ask-vault-pass` |
| `--vault-password-file` | Non-interactive (CI/CD) | `ansible-playbook db.yml --vault-password-file .vault_pass` |

---

## ✅ 11. Handy verification one-liners

| Command | What it does | Example |
|---|---|---|
| Uptime | Check load on all | `ansible all -m command -a "uptime"` |
| Memory | Free memory on web | `ansible web -m command -a "free -h"` |
| Disk | Disk usage | `ansible all -m command -a "df -h"` |
| Service state | Is nginx running | `ansible web -a "systemctl is-active nginx"` |
| Config test | Validate nginx config | `ansible web -b -a "nginx -t"` |
| Web response | Hit the site locally | `ansible web -m shell -a "curl -s localhost"` |
| Containers | List running containers | `ansible web -a "docker ps"` |
| Open ports | Listening sockets | `ansible web -b -a "ss -tlnp"` |
| Remove a package | Clean up | `ansible app,db -b -m apt -a "name=nginx state=absent"` |

---

## 🛠️ 12. Config and file cheat

| Item | What it does | Example |
|---|---|---|
| `ansible.cfg` | Defaults for a project | `[defaults]` + `inventory = inventory.ini` |
| `host_key_checking` | Skip fingerprint prompt (lab) | `host_key_checking = False` |
| `vault_password_file` | Auto-use vault password | `vault_password_file = .vault_pass` |
| `group_vars/all.yml` | Variables for all hosts | `ntp_server: pool.ntp.org` |
| `group_vars/<group>.yml` | Variables for a group | `http_port: 80` |
| `host_vars/<host>.yml` | Variables for one host | `max_connections: 2000` |
| `requirements.yml` | List of roles/collections | `roles: [{ name: geerlingguy.docker }]` |
| `.vault_pass` | Vault password file (never commit) | `chmod 600 .vault_pass` |
