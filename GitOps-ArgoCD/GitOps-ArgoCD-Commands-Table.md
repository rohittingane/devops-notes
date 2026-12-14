# 📋 GitOps and ArgoCD Commands Table

Quick lookup. Format: **Command | What it does | Example**.
Placeholders in `<angle brackets>` are values you replace.

---

## 🐙 ArgoCD CLI: Install and Login

| Command | What it does | Example |
|---------|--------------|---------|
| `brew install argocd` | Installs the ArgoCD CLI on macOS | `brew install argocd` |
| `curl -sSL -o argocd <url>` | Downloads the Linux CLI binary | `curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64` |
| `chmod +x argocd` | Makes the file executable | `chmod +x argocd` |
| `sudo mv argocd /usr/local/bin/` | Puts the CLI on your PATH | `sudo mv argocd /usr/local/bin/` |
| `argocd version --client` | Shows the CLI version (verifies install) | `argocd version --client` |
| `argocd login <server>` | Logs the CLI in to an ArgoCD server | `argocd login localhost:8443 --username admin --password <pw> --insecure` |

---

## 🔁 ArgoCD CLI: Applications

| Command | What it does | Example |
|---------|--------------|---------|
| `argocd app list` | Lists all Applications | `argocd app list` |
| `argocd app get <app>` | Shows sync status, health and resources | `argocd app get bankapp` |
| `argocd app get <app> --refresh` | Forces ArgoCD to re-check Git now | `argocd app get bankapp --refresh` |
| `argocd app wait <app>` | Blocks until the app is healthy/synced | `argocd app wait bankapp` |
| `argocd app sync <app>` | Syncs the app to the Git state | `argocd app sync bankapp` |
| `argocd app sync <app> --dry-run` | Previews what a sync would change | `argocd app sync bankapp --dry-run` |
| `argocd app diff <app>` | Shows differences between Git and cluster | `argocd app diff bankapp` |
| `argocd app history <app>` | Lists past sync revisions with IDs | `argocd app history bankapp` |
| `argocd app rollback <app> <id>` | Rolls the cluster back to a past revision (Git unchanged) | `argocd app rollback bankapp 1` |
| `argocd app set <app> --sync-policy none` | Switches to manual sync | `argocd app set bankapp --sync-policy none` |
| `argocd app set <app> --sync-policy automated --self-heal --auto-prune` | Re-enables automated sync with self-heal and prune | `argocd app set bankapp --sync-policy automated --self-heal --auto-prune` |
| `argocd app set <app> --repo <url>` | Changes the Git repo the app watches | `argocd app set bankapp --repo https://github.com/me/AI-BankApp-DevOps.git` |
| `argocd app set <app> --project <proj>` | Moves an app to another Project | `argocd app set bankapp --project bankapp-team` |
| `argocd app delete <app> --cascade -y` | Deletes the app and all resources it created | `argocd app delete bankapp --cascade -y` |

---

## 🔐 ArgoCD CLI: Projects

| Command | What it does | Example |
|---------|--------------|---------|
| `argocd proj create <name> --src ... --dest ...` | Creates a Project limiting repos and destinations | `argocd proj create bankapp-team --src "https://github.com/me/repo.git" --dest "https://kubernetes.default.svc,bankapp"` |
| `argocd proj add-destination <proj> <server> <ns>` | Allows another namespace in a Project | `argocd proj add-destination bankapp-team https://kubernetes.default.svc monitoring` |

---

## ☸️ kubectl Commands Used with ArgoCD

| Command | What it does | Example |
|---------|--------------|---------|
| `kubectl get pods -n <ns>` | Lists pods in a namespace | `kubectl get pods -n argocd` |
| `kubectl get pods -n <ns> -w` | Watches pods change live | `kubectl get pods -n bankapp -w` |
| `kubectl get all -n <ns>` | Lists common resources in a namespace | `kubectl get all -n bankapp` |
| `kubectl get secret <name> -o jsonpath=...` | Reads one field from a Secret | `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" \| base64 -d` |
| `kubectl get svc <name> -n <ns> -o jsonpath=...` | Reads the LoadBalancer hostname | `kubectl get svc argocd-server -n argocd -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'` |
| `kubectl port-forward svc/<svc> <local>:<remote>` | Tunnels a cluster service to your machine | `kubectl port-forward svc/argocd-server -n argocd 8443:443` |
| `kubectl apply -f <file>` | Creates or updates resources from a file | `kubectl apply -f argocd-apps/root-app.yaml` |
| `kubectl delete namespace <ns>` | Deletes a namespace and everything in it | `kubectl delete namespace bankapp` |
| `kubectl scale deployment <d> --replicas=N` | Changes replica count (used to test drift) | `kubectl scale deployment bankapp -n bankapp --replicas=1` |
| `kubectl delete configmap <name> -n <ns>` | Deletes a ConfigMap (drift test) | `kubectl delete configmap bankapp-config -n bankapp` |
| `kubectl edit configmap <name> -n <ns>` | Edits a ConfigMap live (drift test) | `kubectl edit configmap bankapp-config -n bankapp` |
| `kubectl set image deployment/<d> <c>=<img>` | Changes a container image (drift test) | `kubectl set image deployment/bankapp bankapp=nginx:latest -n bankapp` |
| `kubectl delete service <name> -n <ns>` | Deletes a Service (drift test) | `kubectl delete service bankapp-service -n bankapp` |
| `kubectl annotate application <app> -n argocd <key>=<val>` | Subscribes an app to notifications | `kubectl annotate application bankapp -n argocd notifications.argoproj.io/subscribe.on-sync-succeeded.webhook=""` |
| `kubectl get applications <app> -n argocd -o jsonpath=...` | Reads Application status fields | `kubectl get applications bankapp -n argocd -o jsonpath='{.status.operationState.message}'` |

---

## 🌿 Git Commands in the GitOps Flow

| Command | What it does | Example |
|---------|--------------|---------|
| `git add <path>` | Stages changes | `git add src/` |
| `git commit -m "<msg>"` | Saves staged changes | `git commit -m "feat: customize app title"` |
| `git push origin <branch>` | Uploads commits (ArgoCD then picks them up) | `git push origin feat/gitops` |
| `git revert HEAD` | Creates a new commit that undoes the last one (GitOps rollback) | `git revert HEAD && git push` |
| `git rev-parse --short HEAD` | Prints the short commit SHA (used as image tag) | `git rev-parse --short HEAD` |
| `git diff --staged --quiet` | Exits non-zero only if staged changes exist | `git diff --staged --quiet \|\| git commit -m "..."` |

---

## 🏗️ Terraform and Misc

| Command | What it does | Example |
|---------|--------------|---------|
| `terraform destroy` | Deletes all infrastructure Terraform created (EKS, VPC...) | `cd terraform && terraform destroy` |
| `sed -i "s\|old\|new\|" <file>` | Replaces text inside a file in place (updates image tag) | `sed -i "s\|image: me/app:.*\|image: me/app:1c7cb0e\|" k8s/bankapp-deployment.yml` |
| `base64 -d` | Decodes base64 text | `echo c2VjcmV0 \| base64 -d` |

---

## 📌 Annotations, Options and Config Snippets

| Item | What it does | Example |
|------|--------------|---------|
| `argocd.argoproj.io/sync-wave` | Sets deployment order (low first) | `argocd.argoproj.io/sync-wave: "-1"` |
| `syncPolicy.automated.prune` | Deletes resources removed from Git | `prune: true` |
| `syncPolicy.automated.selfHeal` | Reverts manual cluster edits | `selfHeal: true` |
| `syncOptions: CreateNamespace=true` | Auto-creates target namespace | `- CreateNamespace=true` |
| `syncOptions: ServerSideApply=true` | Uses server-side apply to avoid conflicts | `- ServerSideApply=true` |
| `finalizers: resources-finalizer.argocd.argoproj.io` | Deleting the Application deletes its resources | `finalizers: [resources-finalizer.argocd.argoproj.io]` |
| `source.chart` / `source.helm.values` | Deploys a Helm chart with inline values | `chart: kube-prometheus-stack` |
| `syncPolicy: {}` | Manual sync only | `syncPolicy: {}` |
| `[skip ci]` in commit message | Prevents CI re-trigger | `git commit -m "ci: update image [skip ci]"` |
| `on.push.paths` (GitHub Actions) | Run only when listed paths change | `paths: ['src/**', 'pom.xml', 'Dockerfile']` |
| `workflow_dispatch` | Allows manual workflow runs | `on: { workflow_dispatch: }` |
| `argocd-cm` `timeout.reconciliation` | Changes the Git poll interval | `timeout.reconciliation: 60s` |
| `argocd-rbac-cm` `policy.csv` | Defines who can do what | `p, role:dev, applications, sync, proj/*, allow` |
| `argocd-notifications-cm` | Holds triggers, templates, services | `trigger.on-sync-failed: ...` |
