# 🅰️ Ansible Master Cheat Sheet (Beginner to Project)

> Personal study notes covering Days 68-72: intro and inventory, playbooks and modules, variables/facts/conditionals/loops, roles/Galaxy/templates/Vault, and a Docker + Nginx project.

---

## 📑 Table of Contents

1. [What is Ansible](#-1-what-is-ansible)
2. [Key vocabulary](#-2-key-vocabulary)
3. [Install and setup](#-3-install-and-setup)
4. [Inventory](#-4-inventory)
5. [Ad-hoc commands](#-5-ad-hoc-commands)
6. [YAML basics](#-6-yaml-basics)
7. [Playbooks](#-7-playbooks-word-by-word)
8. [Core modules](#-8-core-modules)
9. [Handlers](#-9-handlers)
10. [Error handling](#-10-error-handling)
11. [Dry run, diff, verbose, limit](#-11-running-playbooks-safely)
12. [Variables](#-12-variables)
13. [Facts](#-13-facts)
14. [Conditionals (when)](#-14-conditionals-when)
15. [Loops](#-15-loops)
16. [Register and debug](#-16-register-and-debug)
17. [Templates (Jinja2)](#-17-templates-jinja2)
18. [Roles](#-18-roles)
19. [Galaxy and collections](#-19-ansible-galaxy)
20. [Vault](#-20-ansible-vault)
21. [Tags](#-21-tags)
22. [Project: Docker and Nginx](#-22-project-docker--nginx-reverse-proxy)
23. [Common errors](#-23-common-errors-and-fixes)
24. [Golden rules](#-24-golden-rules)

---

## 📘 1. What is Ansible

- Ansible is an **automation tool**: you describe the state you want, and it makes many servers match it.
- **Agentless**: nothing is installed on the servers. It talks over **SSH**.
- You write plain text files (**YAML** for playbooks, **INI** for inventory).
- **Idempotent**: running the same playbook twice is safe. If something is already correct, Ansible leaves it alone.
- **Push model**: the control machine pushes work out to the servers.

Analogy: a teacher giving one instruction to the whole class instead of telling each student separately.

```
   Control Node (Ansible installed)
          |  SSH
   +------+-------+---------+
   |              |         |
 web-server   app-server  db-server    <- Managed Nodes (no agent)
```

---

## 📘 2. Key vocabulary

| Word | Meaning |
|---|---|
| **Control node** | The machine where Ansible is installed and commands are run |
| **Managed node** | A server Ansible controls (also called a host) |
| **Inventory** | The list of servers, grouped by name |
| **Module** | A small built-in tool that does one job (install package, copy file...) |
| **Task** | One call to one module |
| **Play** | A set of tasks aimed at one group of hosts |
| **Playbook** | A YAML file holding one or more plays |
| **Role** | A reusable, structured folder of tasks, templates, variables |
| **Handler** | A task that runs only when notified (e.g. restart a service) |
| **Facts** | Info Ansible auto-collects about each server (OS, RAM, IP) |
| **Vault** | Encryption for secrets |
| **Galaxy** | Public hub of shared roles and collections |
| **Idempotency** | Same result no matter how many times you run it |
| **become** | Run with sudo (privilege escalation) |

---

## 📘 3. Install and setup

```bash
# Ubuntu control node
sudo apt update
sudo apt install -y ansible
ansible --version            # confirm install
```

Password-less SSH to managed nodes (key-based) is required:

```bash
chmod 400 mykey.pem
ssh -i mykey.pem ubuntu@<server-ip>      # test manually first
```

### ansible.cfg (saves typing)

```ini
[defaults]
inventory = inventory.ini      # no need for -i every time
host_key_checking = False      # skip the "trust this host?" prompt (lab only)
remote_user = ubuntu
```

Word by word: `[defaults]` is the section header; `inventory` points at your host list; `host_key_checking = False` disables the fingerprint prompt (fine for labs, not for production).

---

## 📘 4. Inventory

An inventory lists servers and puts them in `[groups]`.

```ini
[web]
web-server ansible_host=10.0.1.10

[app]
app-server ansible_host=10.0.1.11

[db]
db-server ansible_host=10.0.1.12

# variables for every host
[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/mykey.pem

# group of groups
[application:children]
web
app

[all_servers:children]
application
db
```

| Part | Meaning |
|---|---|
| `[web]` | Group name |
| `web-server` | Your own alias for the host |
| `ansible_host` | The real IP or DNS name |
| `ansible_user` | SSH login user |
| `ansible_ssh_private_key_file` | Path to the private key |
| `ansible_connection=local` | Run on the control node itself, no SSH |
| `[all:vars]` | Variables applied to every host |
| `[x:children]` | Makes group `x` out of other groups |

### Host patterns

| Pattern | Meaning |
|---|---|
| `all` | Every host |
| `web` | One group |
| `web:app` | web OR app |
| `all:!db` | Everything except db |
| `web:&app` | In web AND in app |
| `web-server` | A single host |

```bash
ansible-inventory --graph        # draw the group tree
ansible-inventory --list         # full JSON view
```

---

## 📘 5. Ad-hoc commands

One-off commands, no playbook. Good for quick checks.

```
ansible <hosts> -i <inventory> -m <module> -a "<arguments>" [--become]
```

| Piece | Meaning |
|---|---|
| `<hosts>` | Group, host or pattern |
| `-i` | Inventory file |
| `-m` | Module name |
| `-a` | Arguments to the module |
| `--become` or `-b` | Use sudo |

```bash
ansible all -m ping                                   # test connectivity
ansible all -m command -a "uptime"                    # load and uptime
ansible web -m command -a "free -h"                   # memory on web only
ansible all -m command -a "df -h"                     # disk space
ansible all -m apt -a "name=git state=present update_cache=yes" --become
ansible all -m copy -a "src=hello.txt dest=/tmp/hello.txt"
ansible all:!db -m ping                               # all except db
```

Note: `ping` here is **not** ICMP ping. It checks that SSH works and Python is available, and answers `pong`.

---

## 📘 6. YAML basics

1. Indent with **2 spaces. Never tabs.**
2. Alignment decides structure.
3. Lists start with `- `.
4. Key/value pairs use `key: value` (space after the colon).
5. If a value starts with `{{`, wrap it in quotes.

```yaml
name: nginx                 # simple value
ports:                      # a list
  - 80
  - 443
app:                        # a dictionary
  name: demo
  port: 8080
enabled: true               # boolean
```

---

## 📘 7. Playbooks (word by word)

```yaml
---                                   # 1
- name: Install and start Nginx       # 2
  hosts: web                          # 3
  become: true                        # 4
  tasks:                              # 5
    - name: Install nginx             # 6
      apt:                            # 7
        name: nginx                   # 8
        state: present                # 9
        update_cache: true            # 10

    - name: Start and enable nginx
      service:
        name: nginx
        state: started
        enabled: true
```

| # | Word | Meaning |
|---|---|---|
| 1 | `---` | Marks the start of a YAML document |
| 2 | `- name:` | Starts a play; the name is just a label shown in output |
| 3 | `hosts` | Which inventory group/host this play targets |
| 4 | `become: true` | Run as root via sudo |
| 5 | `tasks:` | The ordered list of jobs |
| 6 | `- name:` | A task label (always write good ones) |
| 7 | `apt:` | The module used |
| 8 | `name` | Package to manage |
| 9 | `state: present` | Desired state: installed |
| 10 | `update_cache` | Refresh the package index first |

### Common `state` values

| Module | state | Result |
|---|---|---|
| apt | `present` / `absent` / `latest` | Installed / removed / newest |
| service | `started` / `stopped` / `restarted` / `reloaded` | Service status |
| file | `directory` / `touch` / `absent` | Folder / empty file / delete |

### Reading the PLAY RECAP

```
web-server : ok=4  changed=2  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```

| Counter | Meaning |
|---|---|
| ok | Task ran, nothing needed changing (or it just gathered info) |
| changed | Ansible modified something |
| unreachable | SSH failed |
| failed | Task errored |
| skipped | `when` condition was false |
| ignored | Failed but `ignore_errors` was set |

Output colors: green = ok, yellow = changed, red = failed, cyan = skipped.

### Multi-play playbook

One file, different work for different groups:

```yaml
---
- name: Web servers get Nginx
  hosts: web
  become: true
  tasks:
    - name: Install nginx
      apt: { name: nginx, state: present, update_cache: true }

- name: App servers get Docker
  hosts: app
  become: true
  tasks:
    - name: Install docker
      apt: { name: docker.io, state: present }

- name: DB servers get a data folder
  hosts: db
  become: true
  tasks:
    - name: Create data dir
      file: { path: /var/data, state: directory, mode: '0750' }
```

---

## 📘 8. Core modules

Use the full name (`ansible.builtin.apt`) or the short name (`apt`). Both work.

### apt (packages on Debian/Ubuntu)

```yaml
- name: Install several packages
  apt:
    name: [git, curl, wget]
    state: present
    update_cache: true
```
(On Amazon Linux/RHEL use `yum` or `dnf` instead.)

### service (start/stop/enable)

```yaml
- name: Make sure nginx runs now and on boot
  service:
    name: nginx
    state: started
    enabled: true
```

### copy (send a file or write inline content)

```yaml
- name: Copy a file
  copy:
    src: hello.txt
    dest: /tmp/hello.txt
    mode: '0644'

- name: Write text directly
  copy:
    content: "Managed by Ansible\n"
    dest: /etc/motd
```

### file (folders, permissions, links, delete)

```yaml
- name: Create app dir
  file:
    path: /opt/app
    state: directory
    owner: ubuntu
    mode: '0755'
```

### command vs shell

| | command | shell |
|---|---|---|
| Runs through a shell | No | Yes |
| Pipes `\|`, `&&`, `>` , `$VAR` | Not supported | Supported |
| Safety | Safer | Riskier |
| Use when | Plain commands | You need shell features |

```yaml
- name: Plain command
  command: uptime

- name: Needs a pipe
  shell: ps aux | grep nginx | wc -l
```
Both always report `changed` unless you control it with `changed_when`. Prefer a real module when one exists.

### lineinfile (edit one line)

```yaml
- name: Disable root SSH login
  lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^PermitRootLogin'
    line: 'PermitRootLogin no'
```
`regexp` finds the line, `line` is what it becomes. If none matches, the line is appended.

### user and group

```yaml
- name: Create deploy user
  user:
    name: deploy
    groups: sudo
    shell: /bin/bash
    state: present
```

### Other handy modules

| Module | Quick use |
|---|---|
| `debug` | Print a message or variable |
| `fail` | Stop the play with a message |
| `get_url` | Download a file |
| `unarchive` | Extract tar/zip |
| `cron` | Manage cron jobs |
| `git` | Clone a repository |
| `template` | Render a Jinja2 file |
| `setup` | Gather facts |
| `wait_for` | Wait for a port or file |
| `uri` | Make an HTTP request |

---

## 📘 9. Handlers

A handler runs **only if a task reports `changed`**, and **once at the end** of the play even if notified many times.

```yaml
---
- name: Configure nginx
  hosts: web
  become: true
  tasks:
    - name: Deploy config
      copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
      notify: Restart nginx          # must match the handler name exactly

  handlers:
    - name: Restart nginx
      service:
        name: nginx
        state: restarted
```

| Word | Meaning |
|---|---|
| `notify` | "Call this handler if I changed something" |
| `handlers:` | Section holding the reactive tasks |
| Name match | `notify` text and handler `name` must be identical |

Second run with no file change = no restart. That avoids needless downtime.

---

## 📘 10. Error handling

By default a failed task stops the play for that host.

```yaml
- name: Force a failure with a clear message
  fail:
    msg: "Something is wrong, stopping"

- name: Try something that may fail
  command: /bin/false
  ignore_errors: true          # keep going, mark as ignored
```

More options:

| Keyword | Effect |
|---|---|
| `ignore_errors: true` | Continue after failure |
| `failed_when:` | Define your own failure condition |
| `changed_when:` | Define when to report changed |
| `block / rescue / always` | try / catch / finally style |

```yaml
- block:
    - command: /bin/false
  rescue:
    - debug: { msg: "Handled the error" }
  always:
    - debug: { msg: "Always runs" }
```

---

## 📘 11. Running playbooks safely

| Flag | What it does |
|---|---|
| `--syntax-check` | Check YAML/playbook syntax, no run |
| `--check` | **Dry run**: shows what would change, changes nothing |
| `--diff` | Shows before/after of file changes |
| `-v`, `-vv`, `-vvv` | More verbose output (-vvv shows SSH detail) |
| `--limit web-server` | Run only on matching hosts |
| `--list-hosts` | Show target hosts, do not run |
| `--list-tasks` | Show task list, do not run |
| `-e "k=v"` | Extra variables (highest priority) |
| `--tags x` / `--skip-tags x` | Run or skip tagged tasks |
| `--ask-vault-pass` | Prompt for the Vault password |

```bash
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff
ansible-playbook site.yml --limit web-server -v
```

Good habit: syntax-check, then check+diff, then the real run.

---

## 📘 12. Variables

A variable is a **named box** holding a value. Use it with `{{ name }}`.

```yaml
---
- name: Variable demo
  hosts: all
  become: true
  vars:
    app_name: terraweek-app
    app_port: 8080
    app_dir: "/opt/{{ app_name }}"      # built from another variable
    packages: [git, curl, wget]         # list variable

  tasks:
    - name: Show details
      debug:
        msg: "Deploying {{ app_name }} on {{ app_port }} to {{ app_dir }}"

    - name: Make directory
      file:
        path: "{{ app_dir }}"
        state: directory
```

Override from the command line:

```bash
ansible-playbook demo.yml -e "app_name=custom app_port=9090"
```

### Where variables can live

| Place | Scope |
|---|---|
| `vars:` in a play | That play |
| `vars_files:` | Loaded from an external file |
| `group_vars/<group>.yml` | All hosts in the group |
| `group_vars/all.yml` | Every host |
| `host_vars/<host>.yml` | One host |
| role `defaults/main.yml` | Lowest priority, easy to override |
| role `vars/main.yml` | High priority, hard to override |
| `-e` extra vars | Always wins |

Recommended layout:

```
project/
  inventory.ini
  ansible.cfg
  group_vars/
    all.yml
    web.yml
    db.yml
  host_vars/
    web-server.yml
  playbooks/
    site.yml
```

File names must match the group or host **exactly**, or they are silently ignored.

### Precedence (simplified, low to high)

`role defaults` < `group_vars/all` < `group_vars/<group>` < `host_vars` < `play vars` < `role vars` < `-e` extra vars

So a value in `host_vars/web-server.yml` beats the same name in `group_vars/web.yml`.

---

## 📘 13. Facts

Facts are details Ansible auto-collects from each host at the start of a play (the `Gathering Facts` step).

```bash
ansible web-server -m setup                                  # everything
ansible web-server -m setup -a "filter=ansible_os_family"    # one fact
ansible web-server -m setup -a "filter=ansible_memtotal_mb"
```

| Fact | Holds |
|---|---|
| `ansible_hostname` | Short host name |
| `ansible_os_family` | Debian, RedHat... |
| `ansible_distribution` | Ubuntu, Amazon... |
| `ansible_distribution_version` | e.g. 22.04 |
| `ansible_memtotal_mb` | RAM in MB |
| `ansible_processor_vcpus` | CPU count |
| `ansible_default_ipv4.address` | Main IP |

```yaml
- name: Show facts
  hosts: all
  tasks:
    - debug:
        msg: "{{ ansible_hostname }} runs {{ ansible_distribution }} {{ ansible_distribution_version }} with {{ ansible_memtotal_mb }} MB RAM"
```

Speed tip: `gather_facts: false` on a play skips collection when you do not need it.

---

## 📘 14. Conditionals (when)

`when` runs a task only if the expression is true. Do **not** wrap the variable in `{{ }}` inside `when`.

```yaml
tasks:
  - name: Install on Debian family only
    apt:
      name: nginx
      state: present
    when: ansible_os_family == "Debian"

  - name: Only on big machines
    debug:
      msg: "Lots of RAM"
    when: ansible_memtotal_mb > 2000

  - name: Combine conditions
    debug:
      msg: "Web in production"
    when:
      - app_env == "production"
      - "'web' in group_names"
```

| Operator | Use |
|---|---|
| `==`, `!=`, `>`, `<`, `>=`, `<=` | Compare |
| `and`, `or`, `not` | Logic |
| `in` | Membership, e.g. `'web' in group_names` |
| `is defined` / `is not defined` | Check a variable exists |
| A list under `when:` | All items must be true (AND) |

Skipped tasks appear as `skipping` in the output.

---

## 📘 15. Loops

Repeat a task for many items. The current item is `{{ item }}`.

```yaml
tasks:
  - name: Install packages one by one
    apt:
      name: "{{ item }}"
      state: present
    loop:
      - git
      - curl
      - tree

  - name: Create users with details
    user:
      name: "{{ item.name }}"
      groups: "{{ item.group }}"
    loop:
      - { name: alice, group: sudo }
      - { name: bob,   group: users }

  - name: Loop over a variable list
    debug:
      msg: "{{ item }}"
    loop: "{{ common_packages }}"
```

| Keyword | Meaning |
|---|---|
| `loop` | The modern way to repeat |
| `item` | The current element |
| `loop_control: { label: ... }` | Cleaner output |
| `with_items` | Older syntax of the same thing |

Tip: many modules (like `apt`) accept a list directly in `name:`, which is faster than looping.

---

## 📘 16. Register and debug

`register` saves a task result into a variable for later use.

```yaml
tasks:
  - name: Check nginx status
    command: systemctl is-active nginx
    register: nginx_status
    ignore_errors: true

  - name: Show the result
    debug:
      var: nginx_status.stdout

  - name: React to it
    debug:
      msg: "Nginx is down"
    when: nginx_status.rc != 0
```

| Field | Meaning |
|---|---|
| `.stdout` | Normal output text |
| `.stderr` | Error output text |
| `.rc` | Return code (0 = success) |
| `.changed` | Did it change something |
| `.failed` | Did it fail |

`debug` has two forms: `msg:` (text, can use `{{ }}`) and `var:` (print a variable by name).

---

## 📘 17. Templates (Jinja2)

A **template** is a text file with placeholders. Ansible fills them per host and copies the result. Files end in `.j2`.

`templates/nginx-vhost.conf.j2`
```jinja
# Managed by Ansible - do not edit by hand
server {
    listen {{ http_port }};
    server_name {{ ansible_hostname }};
    root {{ web_root }};
}
```

Playbook:

```yaml
- name: Deploy config from template
  hosts: web
  become: true
  tasks:
    - name: Render vhost
      template:
        src: nginx-vhost.conf.j2
        dest: /etc/nginx/conf.d/app.conf
        mode: '0644'
      notify: Reload nginx

  handlers:
    - name: Reload nginx
      service: { name: nginx, state: reloaded }
```

Jinja2 syntax:

| Syntax | Meaning |
|---|---|
| `{{ var }}` | Print a value |
| `{% if x %} ... {% endif %}` | Condition |
| `{% for i in list %} ... {% endfor %}` | Loop |
| `{# comment #}` | Comment, not output |
| `{{ var \| default('x') }}` | Filter with fallback |
| `{{ name \| upper }}` | Uppercase filter |

Three kinds of values appear in templates: your own variables, facts (`ansible_*`), and magic variables (`inventory_hostname`, `groups`, `group_names`).

Check what would change with `ansible-playbook x.yml --diff`.

`template` vs `copy`: `copy` sends a file as-is; `template` fills in variables first.

---

## 📘 18. Roles

A **role** packages tasks, files, templates and variables into a reusable unit with a fixed layout.

Why: keeps playbooks short, makes work reusable and shareable, and scales to big projects.

```bash
ansible-galaxy init roles/webserver
```

```
roles/webserver/
  defaults/main.yml    # default variables (lowest priority, override freely)
  vars/main.yml        # fixed variables (high priority)
  tasks/main.yml       # the work
  handlers/main.yml    # restart/reload handlers
  templates/           # .j2 files
  files/               # static files for copy
  meta/main.yml        # author info, dependencies
  README.md
  tests/
```

**defaults vs vars:** put things the user may change in `defaults/` (easy to override); put internal constants in `vars/`.

Example role pieces:

`roles/webserver/defaults/main.yml`
```yaml
---
http_port: 80
web_root: /var/www/html
```

`roles/webserver/tasks/main.yml`
```yaml
---
- name: Install nginx
  apt:
    name: nginx
    state: present
    update_cache: true

- name: Render index page
  template:
    src: index.html.j2
    dest: "{{ web_root }}/index.html"
  notify: Reload nginx

- name: Ensure nginx is running
  service:
    name: nginx
    state: started
    enabled: true
```

`roles/webserver/handlers/main.yml`
```yaml
---
- name: Reload nginx
  service:
    name: nginx
    state: reloaded
```

Calling the role in `site.yml`:

```yaml
---
- name: Configure web tier
  hosts: web
  become: true
  roles:
    - role: webserver
      vars:
        http_port: 8080        # override a default
```

Inside a role, task and handler files do not need a `tasks:`/`handlers:` header; they are plain lists.

---

## 📘 19. Ansible Galaxy

Galaxy is the public library of community roles and collections.

```bash
ansible-galaxy search nginx                  # find roles
ansible-galaxy install geerlingguy.docker    # install a role
ansible-galaxy list                          # list installed roles
ansible-galaxy collection install community.docker   # install a collection
ansible-galaxy collection list
```

### requirements.yml (recommended)

```yaml
---
roles:
  - name: geerlingguy.docker
    version: "7.4.1"
collections:
  - name: community.docker
```

```bash
ansible-galaxy install -r requirements.yml
ansible-galaxy install -r requirements.yml --force    # reinstall/upgrade
```

Why use the file: it is versioned in git, repeatable by anyone, pins versions, and installs everything in one command (instead of manual, forgotten installs).

Using an installed role:

```yaml
- name: Install Docker with a community role
  hosts: app
  become: true
  roles:
    - geerlingguy.docker
```

---

## 📘 20. Ansible Vault

Vault encrypts secrets (passwords, API keys) so they can sit safely in git.

| Command | Purpose |
|---|---|
| `ansible-vault create file.yml` | Make a new encrypted file |
| `ansible-vault edit file.yml` | Edit an encrypted file |
| `ansible-vault view file.yml` | Read without editing |
| `ansible-vault encrypt file.yml` | Encrypt an existing plain file |
| `ansible-vault decrypt file.yml` | Turn it back into plain text |
| `ansible-vault rekey file.yml` | Change the vault password |

```bash
ansible-vault create group_vars/db/vault.yml
```
Contents (plain text before encryption):
```yaml
vault_db_password: "S3cr3t!"
vault_db_user: appuser
```

Folder trick: `group_vars/db/` is a **directory**, so you can keep `vars.yml` (readable) and `vault.yml` (encrypted) side by side.

Use the secret in a task:

```yaml
- name: Write DB config
  template:
    src: db-config.env.j2
    dest: /etc/db-config.env
    mode: '0600'            # only owner can read
  no_log: true              # hide secret values in output
```

Supply the password when running:

```bash
ansible-playbook db-setup.yml --ask-vault-pass                 # type it
ansible-playbook db-setup.yml --vault-password-file .vault_pass   # from file
```

Optional shortcut in `ansible.cfg`:
```ini
[defaults]
vault_password_file = .vault_pass
```

Why a password file for pipelines: CI/CD has no human to type a prompt. Keep `.vault_pass` out of git (`.gitignore`) and `chmod 600` it.

---

## 📘 21. Tags

Tags let you run only parts of a playbook.

```yaml
tasks:
  - name: Install nginx
    apt: { name: nginx, state: present }
    tags: [install, nginx]

  - name: Deploy config
    template: { src: a.j2, dest: /etc/a.conf }
    tags: config
```

```bash
ansible-playbook site.yml --tags config
ansible-playbook site.yml --skip-tags install
ansible-playbook site.yml --list-tags
```

---

## 📘 22. Project: Docker + Nginx reverse proxy

Goal: with one command, configure a base server, install Docker, run an app container, and put Nginx in front as a reverse proxy, with secrets in Vault.

### Layout

```
ansible-project/
  ansible.cfg
  inventory.ini
  requirements.yml
  site.yml
  group_vars/
    all.yml
    web/
      vars.yml
      vault.yml          # encrypted
  roles/
    common/    (tasks, defaults)
    docker/    (tasks, handlers, defaults)
    nginx/     (tasks, handlers, templates, defaults)
```

### common role: base server setup

```yaml
# roles/common/tasks/main.yml
---
- name: Update apt cache
  apt:
    update_cache: true
    cache_valid_time: 3600

- name: Install base packages
  apt:
    name: "{{ common_packages }}"
    state: present

- name: Set timezone
  timezone:
    name: "{{ timezone | default('UTC') }}"

- name: Create deploy user
  user:
    name: deploy
    groups: sudo
    shell: /bin/bash
```
```yaml
# roles/common/defaults/main.yml
---
common_packages: [git, curl, vim, htop, ufw]
```

### docker role

```yaml
# roles/docker/tasks/main.yml
---
- name: Install Docker packages
  apt:
    name: "{{ docker_packages }}"
    state: present
    update_cache: true

- name: Start and enable Docker
  service:
    name: docker
    state: started
    enabled: true

- name: Let deploy user run docker
  user:
    name: deploy
    groups: docker
    append: true

- name: Run the app container
  community.docker.docker_container:
    name: app
    image: nginx:alpine          # swap for your own image
    state: started
    restart_policy: unless-stopped
    published_ports:
      - "8080:80"
```
```yaml
# roles/docker/defaults/main.yml
---
docker_packages: [docker.io, python3-docker]
```
The `docker_container` module comes from the `community.docker` collection (`ansible-galaxy collection install community.docker`).

### nginx role: reverse proxy

```yaml
# roles/nginx/tasks/main.yml
---
- name: Install nginx
  apt: { name: nginx, state: present }

- name: Remove default site
  file:
    path: /etc/nginx/sites-enabled/default
    state: absent
  notify: Reload nginx

- name: Deploy reverse proxy config
  template:
    src: proxy.conf.j2
    dest: /etc/nginx/conf.d/app.conf
  notify: Reload nginx

- name: Validate config
  command: nginx -t
  changed_when: false

- name: Start nginx
  service: { name: nginx, state: started, enabled: true }
```
```jinja
{# roles/nginx/templates/proxy.conf.j2 #}
server {
    listen 80;
    location / {
        proxy_pass http://127.0.0.1:{{ app_port | default(8080) }};
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```
```yaml
# roles/nginx/handlers/main.yml
---
- name: Reload nginx
  service: { name: nginx, state: reloaded }
```

### site.yml (ties it all together)

```yaml
---
- name: Base setup for everything
  hosts: all
  become: true
  roles:
    - { role: common, tags: common }

- name: Web tier with Docker and Nginx
  hosts: web
  become: true
  roles:
    - { role: docker, tags: docker }
    - { role: nginx,  tags: nginx }
```

### Run it

```bash
ansible-galaxy collection install community.docker
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff          # dry run
ansible-playbook site.yml --ask-vault-pass        # real run
ansible-playbook site.yml --tags nginx            # only one role
ansible web -m shell -a "curl -s localhost"       # verify
ansible web -a "docker ps"
```

### Idempotency test

Change the container image or app (for example swap Nginx for Apache `httpd`), re-run, and confirm that only the affected tasks show `changed`.

### Production improvements to remember

- Pin versions of images, roles and collections.
- Use a real secret manager or Vault with a password file in CI.
- Turn host key checking back on.
- Add a firewall (ufw) rule set and HTTPS (certbot).
- Run `ansible-lint` and use CI to test playbooks.

### Which day taught what

| Day | Topic | Used in project as |
|---|---|---|
| 68 | Inventory, ad-hoc | `inventory.ini`, verification commands |
| 69 | Playbooks, modules, handlers | Tasks and reload handlers |
| 70 | Vars, facts, when, loops | `group_vars`, `defaults`, conditions |
| 71 | Roles, templates, Galaxy, Vault | Three roles, `.j2` proxy file, vault.yml |
| 72 | Everything together | Full `site.yml` run with tags |

---

## 📘 23. Common errors and fixes

| Error | Likely cause | Fix |
|---|---|---|
| `UNREACHABLE! Permission denied (publickey)` | Wrong key or user | Check `ansible_user`, key path, `chmod 400` the key |
| `Host key verification failed` | New host fingerprint | `host_key_checking = False` in lab, or ssh once manually |
| `Missing sudo password` | `become` needs a password | Use passwordless sudo, or `--ask-become-pass` |
| `Could not match supplied host pattern` | Typo in group name | Run `ansible-inventory --graph` |
| `mapping values are not allowed here` | YAML indent or missing space | Fix spacing, no tabs |
| `'var' is undefined` | Variable not defined or wrong file name | Check names and `group_vars` filename |
| `apt` not found on host | Using `apt` on Amazon Linux | Use `yum`/`dnf` |
| `Decryption failed` | Wrong Vault password | Re-enter or fix `.vault_pass` |
| `docker_container` module not found | Collection missing | `ansible-galaxy collection install community.docker` |
| Template error `undefined variable` | Missing var in role defaults | Add default or pass it in |
| Handler never runs | Name mismatch or task unchanged | Match `notify` text exactly |

---

## 📘 24. Golden rules

1. Describe the **desired state**, not the steps.
2. Always `--syntax-check`, then `--check --diff`, then run.
3. Name every task clearly.
4. Prefer modules over `command`/`shell`.
5. Keep data in `group_vars`/`host_vars`, logic in tasks and roles.
6. Never commit plain-text secrets; use Vault and `no_log: true`.
7. Use handlers for restarts so services only restart when needed.
8. Spaces, never tabs, in YAML.
9. Pin versions for roles and collections via `requirements.yml`.
10. Re-run the playbook: if the second run shows `changed=0`, it is idempotent.
