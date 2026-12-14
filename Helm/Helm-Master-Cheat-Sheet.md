# ⎈ Helm Master Cheat Sheet (Beginner Friendly)

> Notes from 90 Days of DevOps, Days 78-80: Helm basics, building a custom chart, and multi-environment deployments with CI/CD.
> Running example: **AI-BankApp** (Spring Boot app + MySQL database + Ollama AI chatbot).

---

## 📑 Table of Contents
1. [What is Helm?](#-1-what-is-helm)
2. [Core vocabulary](#-2-core-vocabulary)
3. [Installing Helm](#-3-installing-helm)
4. [Using community charts](#-4-using-community-charts)
5. [Values: customizing a chart](#-5-values-customizing-a-chart)
6. [Release management](#-6-release-management-install-upgrade-rollback-uninstall)
7. [Anatomy of a chart](#-7-anatomy-of-a-chart)
8. [Go template syntax](#-8-go-template-syntax-word-by-word)
9. [Building a custom chart](#-9-building-a-custom-chart-step-by-step)
10. [Validate before deploying](#-10-validate-before-you-deploy)
11. [Multi-environment values](#-11-multi-environment-deployments)
12. [Hooks and tests](#-12-hooks-and-tests)
13. [Packaging and repositories](#-13-packaging-and-chart-repositories)
14. [Helm in CI/CD and GitOps](#-14-helm-in-cicd-and-gitops)
15. [Production best practices](#-15-production-best-practices)
16. [Helm vs raw manifests vs Kustomize](#-16-helm-vs-raw-manifests-vs-kustomize)
17. [Troubleshooting](#-17-troubleshooting-and-gotchas)

---

## 📘 1. What is Helm?

**Helm is the package manager for Kubernetes.** Think of it like `apt` on Ubuntu or `yum` on RHEL, but instead of installing software on a server, it installs applications into a Kubernetes cluster.

### The problem it solves
With raw Kubernetes you write many YAML files by hand (Deployment, Service, ConfigMap, Secret, PVC, HPA...). The AI-BankApp has **12 YAML files**. Now imagine you need dev, staging, and prod versions that differ only slightly (replicas, image tag, disk size). You would copy and edit files again and again. That is error prone.

### What Helm gives you

| Feature | Meaning | Why you care |
|---------|---------|--------------|
| 🧩 Templating | YAML with placeholders filled from a config file | One chart works for every environment |
| 🔢 Versioning | Every chart and every install has a version/revision | Safe upgrades and rollbacks |
| 🔗 Dependencies | A chart can depend on other charts | App chart can pull in a database chart |
| 🌍 Community | Thousands of ready-made charts (MySQL, Redis, Prometheus, ArgoCD) | No need to write everything yourself |
| ↩️ Rollback | `helm rollback` | `kubectl apply` has no built-in rollback |

---

## 📘 2. Core vocabulary

| Term | Plain-English meaning | Analogy |
|------|----------------------|---------|
| **Chart** | A folder of files describing a set of Kubernetes resources | An app installer package |
| **Release** | One running install of a chart in a cluster. You can install the same chart many times under different names | A specific installed copy of the app |
| **Revision** | A numbered snapshot of a release (1, 2, 3...). Each upgrade or rollback adds one | Save-game slots |
| **Repository** | A web location that stores and serves charts | Docker Hub (but for charts) |
| **Values** | Settings that customize a chart (replicas, image tag, resources) | The settings screen |
| **Template** | A Kubernetes YAML file containing `{{ }}` placeholders | A mail-merge letter |
| **Subchart / dependency** | A chart nested inside another chart | A library |
| **Hook** | A resource that runs at a special moment (before install, after upgrade...) | A trigger or event handler |

### How it all fits together
```
 Chart (templates + default values)
        +
 Your values (-f file or --set)
        |
        v   Helm renders the templates
 Plain Kubernetes YAML
        |
        v   Helm sends to the cluster
 Release (revision 1, 2, 3 ...)
```

---

## 📘 3. Installing Helm

```bash
# macOS
brew install helm

# Linux (official install script)
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify the install
helm version
```

Helm talks to whichever cluster your `kubectl` currently points at (your kubeconfig). Check it works:

```bash
kubectl cluster-info   # Is the cluster reachable?
helm list              # Lists releases (empty at first is fine)
```

**A local cluster** is good for practice. The course used **Kind** (Kubernetes in Docker) with 1 control plane + 2 workers:
```bash
kind create cluster --config setup-k8s/kind-config.yml
```
Minikube or Docker Desktop Kubernetes also work.

---

## 📘 4. Using community charts

### Step 1: add a repository
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update          # refresh the local cache of chart lists
```
Word by word: `helm repo add <nickname> <url>` registers a repository under a short name.

### Step 2: search
```bash
helm search repo bitnami/mysql
```

### Step 3: install with `--set` (quick overrides)
```bash
helm install bankapp-mysql bitnami/mysql \
  --set auth.rootPassword=Test@123 \
  --set auth.database=bankappdb \
  --set primary.persistence.size=5Gi
```

Word by word:

| Part | Meaning |
|------|---------|
| `helm install` | Create a new release |
| `bankapp-mysql` | The release name you choose |
| `bitnami/mysql` | `<repo>/<chart>` to install |
| `--set key=value` | Override one value; dots go down the YAML tree (`auth.rootPassword`) |
| `\` | Shell line continuation (just keeps the command readable) |

### Step 4: check what got created
```bash
helm list
kubectl get all -l app.kubernetes.io/instance=bankapp-mysql
kubectl get pvc -l app.kubernetes.io/instance=bankapp-mysql
kubectl get secret -l app.kubernetes.io/instance=bankapp-mysql
```
Charts label their resources with `app.kubernetes.io/instance=<release name>`, so `-l` (label selector) finds everything from one release.

### Step 5: test it
```bash
kubectl exec -it bankapp-mysql-0 -- mysql -uroot -pTest@123 -e "SHOW DATABASES;"
```

> 💡 One Helm command replaced five hand-written files (deployment, secret, pvc, pv, service).

---

## 📘 5. Values: customizing a chart

Every chart ships a `values.yaml` with defaults. You override them in two ways.

| Method | Use when | Example |
|--------|----------|---------|
| `--set key=value` | One or two quick tweaks | `--set replicaCount=3` |
| `-f file.yaml` | Anything bigger, and for anything you want in Git | `-f mysql-values.yaml` |

### See every available option
```bash
helm show values bitnami/mysql | head -80
```
This is your reference "menu of knobs" for a chart.

### Example values file (`mysql-values.yaml`)
```yaml
auth:
  rootPassword: Test@123     # root DB password
  database: bankappdb        # database created at start
primary:
  resources:
    limits:   { cpu: 500m, memory: 512Mi }   # hard ceiling
    requests: { cpu: 250m, memory: 256Mi }   # guaranteed minimum
  persistence:
    size: 5Gi                # disk size
    storageClass: ""         # empty = cluster default
metrics:
  enabled: true              # turn on a metrics exporter
```

```bash
helm install bankapp-mysql-v2 bitnami/mysql -f mysql-values.yaml
```

### Override order (later wins)
```bash
helm install app chart/ -f values.yaml -f values-prod.yaml --set image.tag=v2
```
Order of priority, lowest to highest: chart default `values.yaml` -> first `-f` -> second `-f` -> `--set`.

---

## 📘 6. Release management (install, upgrade, rollback, uninstall)

Helm records every change as a **revision**.

```bash
# Upgrade: change an existing release
helm upgrade bankapp-mysql bitnami/mysql \
  --set auth.rootPassword=Test@123 \
  --set auth.database=bankappdb \
  --set metrics.enabled=true

# View the revision list
helm history bankapp-mysql

# Roll back to revision 1
helm rollback bankapp-mysql 1

# History again: a NEW revision 3 appears (a copy of revision 1)
helm history bankapp-mysql

# Remove the release and its resources
helm uninstall bankapp-mysql
```

### Lifecycle picture
```
install   -> revision 1
upgrade   -> revision 2
rollback 1 -> revision 3 (content of 1)
uninstall -> release gone
```

### Handy extras
| Need | Command |
|------|---------|
| Install or upgrade in one command | `helm upgrade --install NAME CHART` |
| All releases in all namespaces | `helm list -A` |
| Status of one release | `helm status NAME` |
| Look at the applied YAML | `helm get manifest NAME` |

> 🔁 Compare: with plain `kubectl apply` there is no rollback. You would `git revert` and re-apply.

---

## 📘 7. Anatomy of a chart

Download a chart and look inside:
```bash
helm pull bitnami/mysql --untar
ls mysql/
```

```
mysql/
├── Chart.yaml        # Metadata: name, version, description
├── values.yaml       # Default settings
├── charts/           # Subcharts (dependencies)
└── templates/        # Kubernetes YAML with placeholders
    ├── primary/
    │   ├── statefulset.yaml
    │   └── svc.yaml
    ├── _helpers.tpl  # Reusable named snippets
    ├── NOTES.txt     # Message printed after install
    └── secrets.yaml
```

| File / folder | Role |
|---------------|------|
| `Chart.yaml` | Identity card of the chart |
| `values.yaml` | Default configuration |
| `templates/` | Every file here is rendered and sent to the cluster |
| `_helpers.tpl` | Files starting with `_` are not rendered as resources; they hold helper definitions |
| `NOTES.txt` | Help text shown to the user after install |
| `charts/` | Dependency charts |

### Chart.yaml explained
```yaml
apiVersion: v2          # Helm 3 chart format
name: mysql
description: A Helm chart for MySQL
version: 12.2.1         # CHART version (packaging changes)
appVersion: "8.0.40"    # APP version (software inside, here MySQL)
```

> ❓ **`version` vs `appVersion`?**
> `version` is the version of the *chart packaging*. Bump it whenever you change templates or structure.
> `appVersion` is the version of the *application* the chart installs. They move independently.

---

## 📘 8. Go template syntax (word by word)

Helm templates use Go templating. Anything inside `{{ }}` is evaluated.

| Syntax | Meaning | Example |
|--------|---------|---------|
| `{{ .Values.x.y }}` | Read a value from values.yaml | `{{ .Values.bankapp.image.tag }}` |
| `{{ .Release.Name }}` | Name you gave at install | `my-bankapp` |
| `{{ .Release.Namespace }}` | Namespace of the install | `bankapp` |
| `{{ .Chart.Name }}` | Chart name from Chart.yaml | `bankapp` |
| `{{- ... }}` | The `-` trims whitespace **before** | `{{- if ... }}` |
| `{{ ... -}}` | The `-` trims whitespace **after** | |
| `if` / `else` / `end` | Conditional block | see below |
| `with` | Change scope and skip if empty | see below |
| `range` | Loop over a list or map | `{{- range .Values.items }}` |
| `include "name" .` | Call a helper, returns text (pipeable) | `{{ include "bankapp.fullname" . }}` |
| `template "name" .` | Call a helper, streams output (not pipeable) | prefer `include` |
| `toYaml` | Convert a value tree into YAML text | `{{ toYaml .Values.resources }}` |
| `nindent N` | New line then indent N spaces | `{{- toYaml . \| nindent 12 }}` |
| `quote` | Wrap in double quotes | `{{ .Values.x \| quote }}` |
| `default A B` | Use A if B is empty | `default "x" .Values.y` |
| `b64enc` | Base64 encode (for Secrets) | `{{ .Values.pw \| b64enc }}` |
| `printf` | Format a string | `printf "http://%s:80" $name` |
| `\|` (pipe) | Pass the left result to the right function | `value \| quote` |

### The `.` (dot)
The dot is "the current context". At the top it holds `.Values`, `.Release`, `.Chart`. Inside `with` or `range` the dot changes to the inner item. That is why helpers get called as `include "x" .` (passing the dot).

### `if` example: optional component
```yaml
{{- if .Values.ollama.enabled }}
# ...everything for Ollama...
{{- end }}
```
Set `ollama.enabled=false` and the whole Deployment, Service, and PVC vanish. One boolean controls a whole component.

### `with` + `toYaml` example
```yaml
{{- with .Values.bankapp.resources }}
resources:
  {{- toYaml . | nindent 12 }}
{{- end }}
```
Meaning: if resources is set, print `resources:` and then dump the values tree indented 12 spaces. Always pair `toYaml` with `nindent`.

### Skip `replicas` when autoscaling
```yaml
{{- if not .Values.bankapp.autoscaling.enabled }}
replicas: {{ .Values.bankapp.replicaCount }}
{{- end }}
```
If an HPA manages the count, the Deployment should not fight it.

---

## 📘 9. Building a custom chart (step by step)

Goal: turn the 12 raw `k8s/` files of AI-BankApp into one chart.

### 9.1 Map raw files to their purpose

| Raw file | Purpose |
|----------|---------|
| `namespace.yml` | Creates the `bankapp` namespace |
| `configmap.yml` | MySQL host, port, DB name, Ollama URL |
| `secrets.yml` | MySQL credentials |
| `pv.yml` | StorageClass (gp3 through EBS CSI) |
| `pvc.yml` | Disk claims for MySQL (5Gi) and Ollama (10Gi) |
| `bankapp-deployment.yml` | App with init containers and probes |
| `mysql-deployment.yml` | Database |
| `ollama-deployment.yml` | AI model server |
| `service.yml` | ClusterIP services |
| `hpa.yml` | Autoscaler (2-4 pods, 70% CPU) |
| `gateway.yml` | Envoy Gateway, route, TLS |
| `cert-manager.yml` | Let's Encrypt issuer |

### 9.2 Scaffold
```bash
mkdir helm-chart && cd helm-chart
helm create bankapp                                   # generates a starter chart
rm -rf bankapp/templates/*.yaml bankapp/templates/tests/   # remove sample templates
```
Keep `_helpers.tpl` and `NOTES.txt` and customize them.

### 9.3 Chart.yaml
```yaml
apiVersion: v2
name: bankapp
description: AI-BankApp - Spring Boot banking app with MySQL and Ollama AI chatbot
type: application      # "application" deploys things; "library" only shares helpers
version: 0.1.0
appVersion: "1.0.0"
```

### 9.4 values.yaml (extract every hardcoded value)
```yaml
bankapp:
  replicaCount: 4
  image: { repository: trainwithshubham/ai-bankapp-eks, tag: "latest", pullPolicy: Always }
  resources:
    requests: { memory: "256Mi", cpu: "250m" }
    limits:   { memory: "512Mi", cpu: "500m" }
  service: { type: ClusterIP, port: 8080 }
  autoscaling: { enabled: true, minReplicas: 2, maxReplicas: 4, targetCPUUtilization: 70 }

mysql:
  enabled: true
  image: { repository: mysql, tag: "8.0" }
  persistence: { size: 5Gi, storageClass: gp3 }

ollama:
  enabled: true
  image: { repository: ollama/ollama, tag: "latest" }
  model: tinyllama
  persistence: { size: 10Gi, storageClass: gp3 }

config:
  mysqlDatabase: bankappdb
  ollamaUrl: ""          # empty = auto-build from service name

secrets:
  mysqlRootPassword: Test@123
  mysqlUser: root
  mysqlPassword: Test@123

storageClass: { create: true, name: gp3, provisioner: ebs.csi.aws.com }
gateway: { enabled: false, hostname: "", tls: { enabled: false } }
```
Values are grouped by component (`bankapp`, `mysql`, `ollama`), so each part can be switched on or off independently.

### 9.5 Key template patterns

**Helper-based naming** so names never clash between releases:
```yaml
name: {{ include "bankapp.fullname" . }}-mysql
```

**ConfigMap with computed default:**
```yaml
OLLAMA_URL: {{ default (printf "http://%s-ollama:11434" (include "bankapp.fullname" .)) .Values.config.ollamaUrl | quote }}
```
If the user leaves `ollamaUrl` empty, the chart builds the URL from the service name.

**Secret with automatic base64:**
```yaml
data:
  MYSQL_ROOT_PASSWORD: {{ .Values.secrets.mysqlRootPassword | b64enc | quote }}
```

**Conditional StorageClass:** wrap in `{{- if .Values.storageClass.create }}`; set it to false on Kind, which brings its own class.

**Deployment decisions worth remembering**
- Init containers wait for MySQL (and Ollama if enabled) using `nc -z host port` in a loop.
- Probes hit Spring Boot's `/actuator/health`.
- MySQL and Ollama use `strategy: Recreate` because an EBS disk attaches to one node at a time.
- Ollama pulls its model in a `postStart` lifecycle hook; the model name comes from `.Values.ollama.model`.
- The app Service uses `sessionAffinity: ClientIP` so logins stick to one pod.
- The HPA template only renders when `autoscaling.enabled` is true.

---

## 📘 10. Validate before you deploy

| Step | Command | What it catches |
|------|---------|-----------------|
| Lint | `helm lint bankapp/` | Missing fields, YAML or template errors |
| Render locally | `helm template my-bankapp bankapp/` | Shows final YAML, no cluster needed |
| Render with overrides | `helm template my-bankapp bankapp/ --set ollama.enabled=false` | Check conditionals |
| Dry run on cluster | `helm install my-bankapp bankapp/ --dry-run --debug -n bankapp --create-namespace` | Server-side validation |
| Real install on Kind | see below | |

```bash
helm install my-bankapp bankapp/ \
  -n bankapp --create-namespace \
  --set storageClass.create=false \
  --set mysql.persistence.storageClass=standard \
  --set ollama.persistence.storageClass=standard

kubectl port-forward svc/my-bankapp-bankapp-service -n bankapp 8080:8080
helm uninstall my-bankapp -n bankapp
```

> 🧪 `helm template` is the best debugging tool. Always render before you deploy.

---

## 📘 11. Multi-environment deployments

One chart, one values file per environment. Only differences go in each file.

### Comparison

| Setting | Dev | Staging | Prod |
|---------|-----|---------|------|
| App replicas | 1 (fixed) | 2-3 (HPA) | 2-4 (HPA) |
| Image tag | `latest` | `v1.2.0` | `v1.2.0` |
| Pull policy | Always | IfNotPresent | IfNotPresent |
| MySQL disk | 2Gi | 5Gi | 20Gi |
| StorageClass | standard | gp3 | gp3 |
| Gateway | off | off | on |
| Create StorageClass | no | yes | yes |

Why pin a version tag in staging/prod? `latest` can silently change; a fixed tag is reproducible.

### Commands
```bash
# Dev (real install on Kind)
helm install bankapp-dev bankapp/ -f bankapp/values-dev.yaml -n dev --create-namespace

# Staging and prod: render only, and check replica count
helm template bankapp-staging bankapp/ -f bankapp/values-staging.yaml | grep "replicas:"
helm template bankapp-prod    bankapp/ -f bankapp/values-prod.yaml    | grep "replicas:"
```

Multiple `-f` flags stack and the last one wins.

---

## 📘 12. Hooks and tests

A **hook** is a template with an annotation telling Helm *when* to run it. Hooks live outside the normal release, so they do not appear in `helm get manifest`.

### Pre-install database check (Job)
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "bankapp.fullname" . }}-db-ready
  annotations:
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation
spec:
  template:
    spec:
      containers:
        - name: db-check
          image: busybox:1.36
          command: ["/bin/sh","-c","until nc -z {{ include "bankapp.fullname" . }}-mysql 3306; do sleep 3; done"]
      restartPolicy: Never
  backoffLimit: 10
```

| Annotation | Meaning |
|------------|---------|
| `helm.sh/hook` | When to run: `pre-install`, `post-install`, `pre-upgrade`, `post-upgrade`, `pre-delete`, `post-delete`, `test` |
| `helm.sh/hook-weight` | Ordering among hooks (lower number first) |
| `helm.sh/hook-delete-policy` | `before-hook-creation` deletes the old copy before re-running |

Typical uses: `post-install` for database migrations, `pre-delete` for backups.

### Helm test
Add a Pod with the annotation `"helm.sh/hook": test` that does a health check, then run:
```bash
helm test bankapp-dev -n dev
```
Success means the pod exits with code 0.

---

## 📘 13. Packaging and chart repositories

```bash
helm lint bankapp/          # check first
helm package bankapp/       # creates bankapp-0.1.0.tgz
```

Bump `version` in Chart.yaml (e.g. to `0.2.0`) when templates change, and package again.

```bash
# Install from the archive
helm install my-bankapp bankapp-0.2.0.tgz -f bankapp/values-dev.yaml -n bankapp --create-namespace

# Make a simple chart repository (for GitHub Pages)
mkdir chart-repo && cp bankapp-*.tgz chart-repo/
helm repo index chart-repo/ --url https://your-username.github.io/helm-charts
cat chart-repo/index.yaml
```
`index.yaml` is the catalog that `helm repo add` reads.

---

## 📘 14. Helm in CI/CD and GitOps

### Before Helm
```
push code -> build image -> tag with git SHA -> sed the tag into k8s/bankapp-deployment.yml
          -> commit back -> ArgoCD syncs to the cluster
```

### With Helm
```
push code -> build image -> tag with git SHA
          -> yq sets bankapp.image.tag in values-prod.yaml -> commit back
          -> ArgoCD renders the chart and upgrades the release
```

CI step:
```yaml
- name: Update Helm values with new image tag
  run: yq -i '.bankapp.image.tag = "'$TAG'"' helm-chart/bankapp/values-prod.yaml
```
`yq` edits YAML safely and keeps structure; `sed` is fragile.

ArgoCD pointing at a chart:
```yaml
source:
  path: helm-chart/bankapp
  helm:
    valueFiles:
      - values-prod.yaml
```
ArgoCD understands Helm natively, so you do not pre-render templates into Git.

Advantages of ArgoCD + Helm over raw manifests: one chart for all environments, a one-line values change per deploy, rollback by reverting a commit, and drift detection on the rendered output.

---

## 📘 15. Production best practices

1. **Use `helm upgrade --install` with safety flags**
   ```bash
   helm upgrade --install bankapp bankapp/ \
     -f bankapp/values-prod.yaml \
     --set bankapp.image.tag=$GIT_SHA \
     -n bankapp --create-namespace \
     --wait --timeout 300s --atomic
   ```
   | Flag | Meaning |
   |------|---------|
   | `--install` | Create if it does not exist |
   | `--wait` | Block until pods are Ready |
   | `--timeout 300s` | Give up after 5 minutes |
   | `--atomic` | Automatically roll back if the upgrade fails |

2. **Preview changes** with the diff plugin:
   ```bash
   helm plugin install https://github.com/databus23/helm-diff
   helm diff upgrade bankapp bankapp/ -f bankapp/values-prod.yaml
   ```
3. **ResourceQuota per namespace** to cap CPU and memory.
4. **Never keep real secrets in values files.** Use External Secrets Operator (AWS Secrets Manager), Sealed Secrets, or HashiCorp Vault. Inject test passwords only via `--set` from pipeline secrets.
5. **Pin image tags** to a git SHA or version, not `latest`.
6. **Lint and template in CI** before any deploy.

---

## 📘 16. Helm vs raw manifests vs Kustomize

| Approach | Best for | AI-BankApp example |
|----------|----------|--------------------|
| Raw manifests | Simple, single environment | The original `k8s/` folder |
| Helm | Multi-environment, many parts, dependencies, versioned releases | The chart built in these notes |
| Kustomize | Patching existing YAML with overlays, no templating | Tweaking `k8s/` without rewriting it |

### Three-day journey

| Day | Learned | Connection |
|-----|---------|------------|
| 78 | Install, repos, values, upgrade, rollback | MySQL from the Bitnami chart |
| 79 | Custom chart and Go templates | 12 raw files became one chart |
| 80 | Env values, hooks, packaging, CI/CD | Dev/staging/prod configs |

---

## 📘 17. Troubleshooting and gotchas

| Symptom | Likely cause / fix |
|---------|-------------------|
| Install fails | `helm status <rel>`, then `kubectl describe pod <pod>` |
| Template looks wrong | `helm template ... --debug` and read the rendered YAML |
| Bad indentation errors | Use `toYaml . \| nindent N` and the `{{-` trim marker |
| Values not applied | Check key path spelling; `--set` keys are case sensitive |
| Old chart versions | `helm repo update` before installing |
| Release name already used | Pick a new name or use `helm upgrade --install` |
| Hook resources missing from manifest | Normal; hooks are not tracked in `helm get manifest` |
| Replica count fights HPA | Omit `replicas` when autoscaling is enabled |
| Cleanup | `helm uninstall <rel> -n <ns>`, then delete the namespace |

### Quick memory sheet
```
repo add -> repo update -> search -> show values -> install -> list -> upgrade
-> history -> rollback -> uninstall
create -> lint -> template -> dry-run -> package -> repo index
```
