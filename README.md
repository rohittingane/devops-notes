### 🐧 Linux
Beginner-friendly, word-by-word explained notes covering:
- Linux architecture (Kernel, User Space, systemd)
- File system hierarchy & file operations
- File permissions & ownership
- User & group management
- Process management & systemd services
- Networking troubleshooting
- Disk usage & LVM (Logical Volume Manager)
- Cloud deployment (AWS EC2) & real troubleshooting scenarios

📘 [Linux Master Cheat Sheet](./Linux/linux-master-cheatsheet.md) — full explanations, from basics
📋 [Linux Commands Table](./Linux/linux-commands-table.md) — quick command reference
📅 Day-by-day notes: [Day 02](./Linux/day-02-notes.md) · [Day 03](./Linux/day-03-notes.md) · [Day 04](./Linux/day-04-notes.md) · [Day 05](./Linux/day-05-notes.md) · [Day 06](./Linux/day-06-notes.md) · [Day 07](./Linux/day-07-notes.md) · [Day 08](./Linux/day-08-notes.md) · [Day 09](./Linux/day-09-notes.md) · [Day 10](./Linux/day-10-notes.md) · [Day 11](./Linux/day-11-notes.md) · [Day 13](./Linux/day-13-notes.md)

Location: [Linux/](./Linux/)

---

### 🔀 Git & GitHub
Beginner-friendly, word-by-word explained notes covering:
- Git basics, staging, committing, and history
- Branching, merging, rebasing, squashing
- Stash & cherry-pick
- Reset vs Revert
- Branching strategies (GitFlow, GitHub Flow, Trunk-Based)
- GitHub CLI (`gh`) & profile setup

📘 [Git Master Cheat Sheet](./Git/git-master-cheatsheet.md) — full explanations, from basics
📋 [Git Commands Table](./Git/git-commands-table.md) — quick command reference
📅 Day-by-day notes: [Day 22](./Git/day-22-notes.md) · [Day 23](./Git/day-23-notes.md) · [Day 24](./Git/day-24-notes.md) · [Day 25](./Git/day-25-notes.md) · [Day 26](./Git/day-26-notes.md) · [Day 27](./Git/day-27-notes.md) · [Day 28 (Revision)](./Git/day-28-notes.md)
📄 [git-commands.md](./Git/git-commands.md)

Location: [Git/](./Git/)

---

### 📝 Shell Scripting
Beginner-friendly, word-by-word explained notes covering:
- Shell basics — shebang, variables, quoting rules
- Conditionals (if/elif/else, case statements)
- Loops (for, while, until) & loop control
- Functions, return values & local variables
- Text processing (grep, awk, sed, cut, sort, uniq, tr, wc)
- Error handling & debugging (`set -euo pipefail`, `trap`)
- Real-world scripts (health checks, backups, watchdogs, deployments)
- Scheduling scripts with `cron`

📘 [Shell Scripting Master Cheat Sheet](./Shell-Scripting/shell-scripting-master-cheatsheet.md) — full explanations, from basics
📋 [Shell Scripting Commands Table](./Shell-Scripting/shell-scripting-commands-table.md) — quick command reference
📅 Day-by-day notes: [Day 16](./Shell-Scripting/day-16-shell-scripting.md) · [Day 17](./Shell-Scripting/day-17-scripting.md) · [Day 18](./Shell-Scripting/day-18-scripting.md) · [Day 19](./Shell-Scripting/day-19-notes.md) · [Day 20](./Shell-Scripting/day-20-notes.md) · [Day 21](./Shell-Scripting/day-21-notes.md)

Location: [Shell-Scripting/](./Shell-Scripting/)

---

### 🐳 Docker
Beginner-friendly, word-by-word explained notes covering:
- Docker fundamentals & architecture
- Images, containers, and container lifecycle
- Dockerfile & building custom images
- CMD vs ENTRYPOINT, build caching, `.dockerignore`
- Volumes & bind mounts (data persistence)
- Docker networking (default bridge vs custom networks)
- Docker Compose — multi-container apps, `.env` files, healthchecks, `depends_on`
- Restart policies & troubleshooting (exit code 137, memory pressure, `docker stats`)
- Scaling services & Docker labels
- Multi-stage builds — shrinking images from 1GB+ down to ~130MB
- Docker Hub — tagging, pushing, pulling, `v1` vs `latest`, digests
- Image best practices — non-root users, minimal base images (Alpine)
- Real end-to-end project: Dockerizing a Flask + Postgres app and shipping it to Docker Hub

📘 [Docker Master Cheat Sheet](./Docker/docker-master-cheatsheet.md) — full explanations, from basics
📋 [Docker Commands Table](./Docker/docker-commands-table.md) — quick command reference
📅 Day-by-day notes: [Day 29](./Docker/day-29-notes.md) · [Day 30](./Docker/day-30-notes.md) · [Day 31](./Docker/day-31-notes.md) · [Day 32](./Docker/day-32-notes.md) · [Day 33 (Compose Basics)](./Docker/day-33-notes.md) · [Day 34 (Compose Real-World)](./Docker/day-34-notes.md) · [Day 35 (Multi-Stage & Docker Hub)](./Docker/day-35-notes.md) · [Day 36 (Full Project + Ship)](./Docker/day-36-notes.md) · [Day 37 (Revision)](./Docker/day-37-notes.md)

Location: [Docker/](./Docker/)

---

## 🌐 Networking

Beginner-friendly, word-by-word explained notes covering:

- Networking fundamentals (IP, ports, protocols, OSI/TCP-IP)
- DNS, subnets, CIDR and how traffic flows
- Hands-on checks with ping, curl, dig, ss, traceroute
- Troubleshooting connectivity step by step

📘 [Networking Master Cheat Sheet](Networking/Networking-Master-Cheat-Sheet.md) — full explanations, from basics
📋 [Networking Commands Table](Networking/Networking-Commands-Table.md) — quick command reference

📅 Day-by-day notes (with screenshots): [Day 14](Networking/day-14-notes.md) · [Day 15](Networking/day-15-notes.md)

**Location:** `Networking/`

---

## ⚙️ CI/CD & GitHub Actions

Beginner-friendly, word-by-word explained notes covering:

- YAML basics and what CI/CD means
- Workflows, triggers, matrix builds
- GitHub-hosted vs self-hosted runners
- Jobs, steps, env vars, conditionals
- Secrets, artifacts and running tests in CI
- Docker build & push in pipelines
- Reusable workflows and composite actions
- Advanced triggers (PR events, cron) and an end-to-end pipeline
- DevSecOps — adding security scans to the pipeline

📘 [CI/CD Master Cheat Sheet](CI-CD/CI-CD-Master-Cheat-Sheet.md) — full explanations, from basics
📋 [CI/CD Commands Table](CI-CD/CI-CD-Commands-Table.md) — quick syntax reference

📅 Day-by-day notes (with screenshots): [Day 38](CI-CD/day-38-notes.md) · [Day 39](CI-CD/day-39-notes.md) · [Day 40](CI-CD/day-40-notes.md) · [Day 41](CI-CD/day-41-notes.md) · [Day 42](CI-CD/day-42-notes.md) · [Day 43](CI-CD/day-43-notes.md) · [Day 44](CI-CD/day-44-notes.md) · [Day 45](CI-CD/day-45-notes.md) · [Day 46](CI-CD/day-46-notes.md) · [Day 47](CI-CD/day-47-notes.md) · [Day 48](CI-CD/day-48-notes.md) · [Day 49](CI-CD/day-49-notes.md)

**Location:** `CI-CD/`

---

## ☸️ Kubernetes

Beginner-friendly, word-by-word explained notes covering:

- Architecture and cluster setup
- Manifests, Pods, Namespaces, Deployments
- Services, ConfigMaps and Secrets
- PV / PVC and StatefulSets
- Resource requests/limits and probes
- Metrics Server and HPA
- Real project: WordPress + MySQL on Kubernetes

📘 [Kubernetes Master Cheat Sheet](Kubernetes/Kubernetes-Master-Cheat-Sheet.md) — full explanations, from basics
📋 [Kubernetes Commands Table](Kubernetes/Kubernetes-Commands-Table.md) — quick kubectl reference

📅 Day-by-day notes (with screenshots): [Day 50](Kubernetes/day-50-notes.md) · [Day 51](Kubernetes/day-51-notes.md) · [Day 52](Kubernetes/day-52-notes.md) · [Day 53](Kubernetes/day-53-notes.md) · [Day 54](Kubernetes/day-54-notes.md) · [Day 55](Kubernetes/day-55-notes.md) · [Day 56](Kubernetes/day-56-notes.md) · [Day 57](Kubernetes/day-57-notes.md) · [Day 58](Kubernetes/day-58-notes.md) · [Day 59](Kubernetes/day-59-notes.md) · [Day 60](Kubernetes/day-60-notes.md)

**Location:** `Kubernetes/`

---

## 🏗️ Terraform

Beginner-friendly, word-by-word explained notes covering:

- Infrastructure as Code and your first AWS resources
- Providers, resources, dependencies
- Variables, outputs, data sources, expressions
- State management and remote backends
- Modules, EKS with modules
- Workspaces and multi-environment setup

📘 [Terraform Master Cheat Sheet](Terraform/Terraform-Master-Cheat-Sheet.md) — full explanations, from basics
📋 [Terraform Commands Table](Terraform/Terraform-Commands-Table.md) — quick command reference

📅 Day-by-day notes (with screenshots): [Day 61](Terraform/day-61-notes.md) · [Day 62](Terraform/day-62-notes.md) · [Day 63](Terraform/day-63-notes.md) · [Day 64](Terraform/day-64-notes.md) · [Day 65](Terraform/day-65-notes.md) · [Day 66](Terraform/day-66-notes.md) · [Day 67](Terraform/day-67-notes.md)

**Location:** `Terraform/`

---

## 🤖 Ansible

Beginner-friendly, word-by-word explained notes covering:

- Inventory and ad-hoc commands
- Playbooks and modules
- Variables, facts, conditionals, loops
- Roles, Galaxy, templates, Vault
- Project: automating Docker and Nginx deployment

📘 [Ansible Master Cheat Sheet](Ansible/Ansible-Master-Cheat-Sheet.md) — full explanations, from basics
📋 [Ansible Commands Table](Ansible/Ansible-Commands-Table.md) — quick reference

📅 Day-by-day notes (with screenshots): [Day 68](Ansible/day-68-notes.md) · [Day 69](Ansible/day-69-notes.md) · [Day 70](Ansible/day-70-notes.md) · [Day 71](Ansible/day-71-notes.md) · [Day 72](Ansible/day-72-notes.md)

**Location:** `Ansible/`

---

## 📈 Observability

Beginner-friendly, word-by-word explained notes covering:

- Metrics, logs and traces
- Prometheus and PromQL
- Node Exporter, cAdvisor, Grafana dashboards
- Loki and Promtail for logs
- OpenTelemetry and alerting
- Full observability stack with Docker Compose

📘 [Observability Master Cheat Sheet](Observability/Observability-Master-Cheat-Sheet.md) — full explanations, from basics
📋 [Observability Commands Table](Observability/Observability-Commands-Table.md) — quick reference

📅 Day-by-day notes (with screenshots): [Day 73](Observability/day-73-notes.md) · [Day 74](Observability/day-74-notes.md) · [Day 75](Observability/day-75-notes.md) · [Day 76](Observability/day-76-notes.md) · [Day 77](Observability/day-77-notes.md)

**Location:** `Observability/`

---

## ⛵ Helm

Beginner-friendly, word-by-word explained notes covering:

- Charts, values, templates and releases
- Creating a custom Helm chart
- Multi-environment deployments and CI/CD with Helm

📘 [Helm Master Cheat Sheet](Helm/Helm-Master-Cheat-Sheet.md) — full explanations, from basics
📋 [Helm Commands Table](Helm/Helm-Commands-Table.md) — quick command reference

**Location:** `Helm/`

---

## ☁️ Amazon EKS

Beginner-friendly, word-by-word explained notes covering:

- EKS cluster provisioning with Terraform
- Networking with Gateway API
- Persistent storage on EKS
- Production deployment project

📘 [EKS Master Cheat Sheet](EKS/EKS-Master-Cheat-Sheet.md) — full explanations, from basics
📋 [EKS Commands Table](EKS/EKS-Commands-Table.md) — quick command reference

**Location:** `EKS/`

---

## 🔁 GitOps & ArgoCD

Beginner-friendly, word-by-word explained notes covering:

- GitOps principles and ArgoCD basics
- Sync strategies, rollbacks, multi-app management
- Project: end-to-end GitOps CI/CD pipeline

📘 [GitOps & ArgoCD Master Cheat Sheet](GitOps-ArgoCD/GitOps-ArgoCD-Master-Cheat-Sheet.md) — full explanations, from basics
📋 [GitOps & ArgoCD Commands Table](GitOps-ArgoCD/GitOps-ArgoCD-Commands-Table.md) — quick reference

**Location:** `GitOps-ArgoCD/`

---

## 🧠 AI for DevOps

Beginner-friendly, word-by-word explained notes covering:

- Agentic AI for DevOps
- Multi-tool agents, MCP, CI/CD analyzer
- Production AI agents and AIOps

📘 [AI-DevOps Master Cheat Sheet](AI-DevOps/AI-DevOps-Master-Cheat-Sheet.md) — full explanations, from basics
📋 [AI-DevOps Commands Table](AI-DevOps/AI-DevOps-Commands-Table.md) — quick reference

**Location:** `AI-DevOps/`
