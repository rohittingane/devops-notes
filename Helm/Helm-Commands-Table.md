# ⎈ Helm Commands Table

> Quick reference. Format: Command | What it does | Example.
> Based on 90 Days of DevOps, Days 78-80 (AI-BankApp chart).

---

## 🔧 Setup and Info

| Command | What it does | Example |
|---------|--------------|---------|
| `helm version` | Shows installed Helm version | `helm version` |
| `brew install helm` | Installs Helm on macOS | `brew install helm` |
| `get-helm-3` script | Installs Helm on Linux | `curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 \| bash` |
| `helm env` | Prints Helm environment settings | `helm env` |

## 📦 Repositories

| Command | What it does | Example |
|---------|--------------|---------|
| `helm repo add` | Registers a chart repository under a nickname | `helm repo add bitnami https://charts.bitnami.com/bitnami` |
| `helm repo update` | Refreshes the local cache of chart lists | `helm repo update` |
| `helm repo list` | Lists configured repositories | `helm repo list` |
| `helm repo remove` | Removes a repository | `helm repo remove bitnami` |
| `helm repo index` | Builds `index.yaml` for a folder of packaged charts | `helm repo index chart-repo/ --url https://user.github.io/helm-charts` |
| `helm search repo` | Searches charts in added repos | `helm search repo bitnami/mysql` |
| `helm search hub` | Searches the public Artifact Hub | `helm search hub prometheus` |

## 🔍 Inspecting Charts

| Command | What it does | Example |
|---------|--------------|---------|
| `helm show values` | Prints a chart's default values (all the knobs) | `helm show values bitnami/mysql \| head -80` |
| `helm show chart` | Prints Chart.yaml metadata | `helm show chart bitnami/mysql` |
| `helm show readme` | Prints the chart README | `helm show readme bitnami/mysql` |
| `helm pull` | Downloads a chart as `.tgz` | `helm pull bitnami/mysql` |
| `helm pull --untar` | Downloads and unpacks the chart folder | `helm pull bitnami/mysql --untar` |

## 🚀 Installing and Releases

| Command | What it does | Example |
|---------|--------------|---------|
| `helm install` | Creates a new release from a chart | `helm install bankapp-mysql bitnami/mysql` |
| `helm install --set` | Overrides one value on the command line | `helm install bankapp-mysql bitnami/mysql --set auth.database=bankappdb` |
| `helm install -f` | Installs using a values file | `helm install bankapp-mysql-v2 bitnami/mysql -f mysql-values.yaml` |
| `helm install -n --create-namespace` | Installs into a namespace, creating it if missing | `helm install bankapp-dev bankapp/ -f bankapp/values-dev.yaml -n dev --create-namespace` |
| `helm install <name> <file.tgz>` | Installs from a packaged archive | `helm install my-bankapp bankapp-0.2.0.tgz -n bankapp --create-namespace` |
| `helm install --dry-run --debug` | Simulates the install against the cluster and prints output | `helm install my-bankapp bankapp/ --dry-run --debug -n bankapp` |
| `helm upgrade` | Updates an existing release (new revision) | `helm upgrade bankapp-mysql bitnami/mysql --set metrics.enabled=true` |
| `helm upgrade --install` | Installs if missing, upgrades if present | `helm upgrade --install bankapp bankapp/ -f bankapp/values-prod.yaml -n bankapp` |
| `--wait` | Waits until all pods are Ready | `helm upgrade --install bankapp bankapp/ --wait` |
| `--timeout` | Max time to wait (used with `--wait`) | `helm upgrade --install bankapp bankapp/ --wait --timeout 300s` |
| `--atomic` | Rolls back automatically on a failed upgrade | `helm upgrade --install bankapp bankapp/ --atomic` |
| `helm rollback` | Goes back to an earlier revision (creates a new one) | `helm rollback bankapp-mysql 1` |
| `helm uninstall` | Deletes a release and its resources | `helm uninstall bankapp-mysql -n dev` |

## 📋 Release Information

| Command | What it does | Example |
|---------|--------------|---------|
| `helm list` | Lists releases in the current namespace | `helm list` |
| `helm list -n` | Lists releases in a given namespace | `helm list -n bankapp` |
| `helm list -A` | Lists releases in all namespaces | `helm list -A` |
| `helm status` | Shows state and notes of a release | `helm status bankapp-mysql` |
| `helm history` | Shows all revisions of a release | `helm history bankapp-mysql` |
| `helm get values` | Shows values the release was installed with | `helm get values bankapp-mysql` |
| `helm get manifest` | Shows the YAML Helm applied | `helm get manifest bankapp-mysql` |
| `helm get all` | Shows everything about a release | `helm get all bankapp-mysql` |
| `helm test` | Runs the chart's test hooks | `helm test bankapp-dev -n dev` |

## 🏗️ Creating and Validating Charts

| Command | What it does | Example |
|---------|--------------|---------|
| `helm create` | Scaffolds a new chart folder | `helm create bankapp` |
| `helm lint` | Checks a chart for errors | `helm lint bankapp/` |
| `helm template` | Renders templates to YAML locally (no cluster) | `helm template my-bankapp bankapp/` |
| `helm template --set` | Renders with overridden values | `helm template my-bankapp bankapp/ --set ollama.enabled=false` |
| `helm template -f` | Renders using an environment file | `helm template bankapp-prod bankapp/ -f bankapp/values-prod.yaml \| grep "replicas:"` |
| `helm dependency update` | Downloads subcharts listed in Chart.yaml | `helm dependency update bankapp/` |
| `helm package` | Bundles a chart into `name-version.tgz` | `helm package bankapp/` |

## 🔌 Plugins

| Command | What it does | Example |
|---------|--------------|---------|
| `helm plugin install` | Installs a plugin from a URL | `helm plugin install https://github.com/databus23/helm-diff` |
| `helm plugin list` | Lists installed plugins | `helm plugin list` |
| `helm diff upgrade` | Previews what an upgrade would change | `helm diff upgrade bankapp bankapp/ -f bankapp/values-prod.yaml` |

## 🧩 Template Functions (inside `{{ }}`)

| Function | What it does | Example |
|----------|--------------|---------|
| `.Values` | Reads a configured value | `{{ .Values.bankapp.image.tag }}` |
| `.Release.Name` / `.Release.Namespace` | Release metadata | `namespace: {{ .Release.Namespace }}` |
| `include` | Calls a named helper, result pipeable | `{{ include "bankapp.fullname" . }}` |
| `toYaml` | Turns a values tree into YAML text | `{{- toYaml .Values.resources \| nindent 12 }}` |
| `nindent` | Adds a newline and indents | `{{- include "bankapp.labels" . \| nindent 4 }}` |
| `quote` | Wraps value in double quotes | `{{ .Values.config.mysqlDatabase \| quote }}` |
| `default` | Fallback if value empty | `{{ default "x" .Values.y }}` |
| `b64enc` | Base64-encodes a string | `{{ .Values.secrets.mysqlPassword \| b64enc }}` |
| `printf` | Formats a string | `{{ printf "http://%s-ollama:11434" .Release.Name }}` |
| `if / end` | Conditional block | `{{- if .Values.mysql.enabled }} ... {{- end }}` |
| `with` | Scopes to a value if set | `{{- with .Values.bankapp.resources }} ... {{- end }}` |
| `range` | Loops over a list | `{{- range .Values.hosts }} - {{ . }} {{- end }}` |

## 🪝 Hook Annotations

| Annotation | What it does | Example |
|------------|--------------|---------|
| `helm.sh/hook` | Chooses when the resource runs | `"helm.sh/hook": pre-install,pre-upgrade` |
| `helm.sh/hook-weight` | Orders hooks (low first) | `"helm.sh/hook-weight": "0"` |
| `helm.sh/hook-delete-policy` | Controls cleanup of hook resources | `"helm.sh/hook-delete-policy": before-hook-creation` |
| `helm.sh/hook: test` | Marks a pod to run on `helm test` | `"helm.sh/hook": test` |

## ☸️ Companion kubectl and CI Commands

| Command | What it does | Example |
|---------|--------------|---------|
| `kubectl get all -l` | Shows resources of one release by label | `kubectl get all -l app.kubernetes.io/instance=bankapp-mysql` |
| `kubectl get pvc` | Lists disk claims created by a chart | `kubectl get pvc -n bankapp` |
| `kubectl port-forward` | Reaches a service locally | `kubectl port-forward svc/my-bankapp-bankapp-service -n bankapp 8080:8080` |
| `kubectl describe pod` | Debugs failing pods | `kubectl describe pod mypod -n bankapp` |
| `kind create cluster` | Creates a local test cluster | `kind create cluster --config setup-k8s/kind-config.yml` |
| `kind delete cluster` | Removes the local cluster | `kind delete cluster --name tws-cluster` |
| `yq -i` | Edits a YAML value in place (CI) | `yq -i '.bankapp.image.tag = "abc123"' values-prod.yaml` |
