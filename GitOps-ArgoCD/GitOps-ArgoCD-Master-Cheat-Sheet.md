# 🚀 GitOps and ArgoCD Master Cheat Sheet (Beginner Friendly)

> Covers: GitOps basics, ArgoCD setup, sync strategies, sync waves, rollbacks, App of Apps, notifications, Projects/RBAC, and an end-to-end CI/CD pipeline.
> Demo project used throughout: **AI-BankApp** (a Java Spring Boot + MySQL + Ollama app running on Amazon EKS).

---

## 📑 Table of Contents

1. [What is GitOps?](#-1-what-is-gitops)
2. [GitOps vs Traditional CI/CD](#-2-gitops-vs-traditional-cicd)
3. [The 4 GitOps Principles](#-3-the-four-gitops-principles)
4. [What is ArgoCD?](#-4-what-is-argocd)
5. [Installing and Accessing ArgoCD](#-5-accessing-argocd)
6. [The Application Manifest (field by field)](#-6-the-application-manifest-field-by-field)
7. [Deploying an App with ArgoCD](#-7-deploying-an-app-with-argocd)
8. [Self-Healing and Drift](#-8-self-healing-and-drift)
9. [Sync Strategies: Automated vs Manual](#-9-sync-strategies-automated-vs-manual)
10. [Sync Waves (ordering)](#-10-sync-waves-ordering-resources)
11. [Rollbacks vs git revert](#-11-rollbacks-vs-git-revert)
12. [App of Apps Pattern](#-12-app-of-apps-pattern)
13. [Notifications](#-13-notifications)
14. [Projects and RBAC](#-14-projects-and-rbac)
15. [End-to-End CI/CD Pipeline](#-15-end-to-end-gitops-cicd-pipeline)
16. [Teardown](#-16-teardown-clean-up-everything)
17. [Tips, Gotchas, Interview Q&A](#-17-tips-gotchas-and-quick-qa)

---

## 📘 1. What is GitOps?

**Word by word:**

- **Git** = the version control system that stores your files and their full history.
- **Ops** = operations, meaning running and managing software and servers.
- **GitOps** = a way of running infrastructure and applications where **Git is the single source of truth**. Whatever is written in Git is what *should* exist in the cluster.

**The problem it solves.** Imagine you deploy with `kubectl apply`. Later you ask:

- Who ran the command? From which laptop?
- Was the YAML they applied the same as what is in Git?
- Someone edited a Deployment by hand in the cluster. How would you know?

With plain `kubectl`, you cannot answer these. With GitOps, a **tool inside the cluster** (ArgoCD) watches Git and keeps the cluster matching it.

**Simple mental model:**

```
   You change YAML in Git  ──►  ArgoCD notices  ──►  Cluster is updated to match
   Someone edits the cluster by hand  ──►  ArgoCD notices  ──►  Reverts it back to Git
```

Key ideas:

| Term | Meaning |
|------|---------|
| **Desired state** | What Git says should exist (the YAML files). |
| **Live state** | What is actually running in the cluster right now. |
| **Drift** | When live state differs from desired state. |
| **Reconciliation** | The act of comparing desired vs live and fixing the difference. |
| **Operator / agent** | The program (ArgoCD) that does the comparing and fixing. |
| **Self-healing** | Automatically undoing manual changes made to the cluster. |

---

## ⚖️ 2. GitOps vs Traditional CI/CD

**CI/CD** = Continuous Integration / Continuous Delivery (or Deployment): automatically build, test and ship code.

| Aspect | Traditional CI/CD (push) | GitOps (pull) |
|--------|--------------------------|---------------|
| Deployment trigger | CI pipeline runs `kubectl apply` | A Git commit triggers a sync |
| Source of truth | Pipeline scripts | Git repository |
| Drift detection | None | Continuous reconciliation |
| Rollback | Re-run pipeline or fix by hand | `git revert` |
| Audit trail | Pipeline logs | Git history (who, what, when, why) |
| Cluster credentials | Pipeline needs them (risky) | Only ArgoCD (inside the cluster) has them |
| Security | CI server has broad cluster access | Developers push to Git, never to the cluster |

**Push vs Pull in one line:** In traditional CI/CD the pipeline *pushes* changes into the cluster. In GitOps the cluster *pulls* changes from Git.

---

## 🧭 3. The Four GitOps Principles

(From the OpenGitOps standard.)

| # | Principle | Plain English |
|---|-----------|---------------|
| 1 | **Declarative** | You describe *what* you want (YAML), not *how* to do it step by step. |
| 2 | **Versioned and immutable** | Desired state lives in Git, so every change is saved, reviewable and reversible. |
| 3 | **Pulled automatically** | An agent in the cluster pulls the state from Git. CI does not push into the cluster. |
| 4 | **Continuously reconciled** | The agent keeps comparing and correcting drift forever, not just once. |

---

## 🐙 4. What is ArgoCD?

**Argo CD** = a GitOps tool for Kubernetes. It runs as pods inside your cluster, watches a Git repo, and syncs the manifests to the cluster.

**Components (pods in the `argocd` namespace):**

| Pod / Component | Job |
|-----------------|-----|
| `argocd-server` | The API server and web UI you log in to. |
| `argocd-repo-server` | Clones Git repos and renders manifests (plain YAML, Helm, Kustomize). |
| `argocd-application-controller` | The brain. Compares Git vs live cluster and syncs. |
| `argocd-applicationset-controller` | Generates many Applications from templates. |
| `argocd-redis` | Cache used for speed. |
| `argocd-dex-server` | Handles single sign-on (login via GitHub, Google, etc.). |
| `notifications-controller` | Sends alerts (Slack, webhook) on events. |

**Status words you will see in the UI:**

| Status type | Value | Meaning |
|-------------|-------|---------|
| Sync | `Synced` | Cluster matches Git. |
| Sync | `OutOfSync` | Cluster differs from Git. |
| Health | `Healthy` (green) | Resources work properly. |
| Health | `Progressing` (yellow) | Still starting up. |
| Health | `Degraded` (red) | Something is broken. |

---

## 🔑 5. Accessing ArgoCD

In the course, ArgoCD was installed with Terraform (file `terraform/argocd.tf`) onto an EKS cluster.

**Step 1: check it is running**

```bash
kubectl get pods -n argocd
```

- `kubectl` = the Kubernetes command-line tool.
- `get pods` = list pods.
- `-n argocd` = in the namespace called `argocd`.

**Step 2: get the initial admin password**

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d && echo
```

- A **Secret** stores sensitive data, base64-encoded.
- `-o jsonpath="{.data.password}"` = print only the `password` field.
- `base64 -d` = decode it back to readable text.
- `&& echo` = add a newline so the prompt looks tidy.

**Step 3: open the UI (choose one)**

Option A, LoadBalancer:

```bash
export ARGOCD_URL=$(kubectl get svc argocd-server -n argocd \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "ArgoCD URL: http://$ARGOCD_URL"
```

Option B, port-forward (works anywhere):

```bash
kubectl port-forward svc/argocd-server -n argocd 8443:443
# then open https://localhost:8443  (accept the self-signed certificate)
```

Login: username `admin`, password from step 2.

**Step 4: install and log in with the CLI**

```bash
# macOS
brew install argocd

# Linux
curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
chmod +x argocd
sudo mv argocd /usr/local/bin/

argocd version --client
argocd login localhost:8443 --username admin --password <password> --insecure
```

`--insecure` skips TLS checks because the certificate is self-signed (fine for learning, not for production).

**UI areas to know:**

- **Applications**: everything ArgoCD manages.
- **Settings > Repositories**: Git repos ArgoCD may read.
- **Settings > Clusters**: clusters ArgoCD manages. Your own cluster is called `in-cluster`.

---

## 📄 6. The Application Manifest (field by field)

An **Application** is a Kubernetes custom resource (CRD) that tells ArgoCD: "take manifests from *here* and deploy them *there*."

```yaml
apiVersion: argoproj.io/v1alpha1     # API group for ArgoCD resources
kind: Application                    # The resource type
metadata:
  name: bankapp                      # Name of this Application
  namespace: argocd                  # Application objects live in the argocd namespace
spec:
  project: default                   # Which ArgoCD Project owns it
  source:
    repoURL: https://github.com/<you>/AI-BankApp-DevOps.git
    targetRevision: feat/gitops      # Branch, tag or commit to watch
    path: k8s                        # Folder holding the YAML files
  destination:
    server: https://kubernetes.default.svc   # "this same cluster"
    namespace: bankapp                       # where the app resources go
  syncPolicy:
    automated:
      prune: true                    # delete things removed from Git
      selfHeal: true                 # undo manual cluster changes
    syncOptions:
      - CreateNamespace=true         # create the namespace if missing
      - ServerSideApply=true         # let the API server merge changes
```

| Field | Value in course | Why it matters |
|-------|-----------------|----------------|
| `source.repoURL` | Your fork of the repo | Where manifests are fetched from. |
| `source.targetRevision` | `feat/gitops` | Which branch to follow. |
| `source.path` | `k8s` | Directory with Kubernetes YAML. |
| `destination.server` | `https://kubernetes.default.svc` | The in-cluster address of the Kubernetes API. |
| `destination.namespace` | `bankapp` | Target namespace for the app. |
| `syncPolicy.automated` | present | ArgoCD syncs by itself on Git changes. |
| `prune: true` | on | Resources deleted from Git are deleted from the cluster. |
| `selfHeal: true` | on | Manual changes in the cluster are reverted. |
| `CreateNamespace=true` | on | No need to pre-create the namespace. |
| `ServerSideApply=true` | on | Avoids annotation conflicts when several tools touch one resource. |

**Remember:** `selfHeal` only works when `automated` is set. Without automation, ArgoCD only *detects* drift.

---

## 🛠️ 7. Deploying an App with ArgoCD

**1. Fork the repo** so you can push changes to your own copy.

**2. Clean slate** (optional):

```bash
kubectl delete namespace bankapp 2>/dev/null
```

**3. Create the Application** by applying the YAML from section 6:

```bash
kubectl apply -f argocd/application.yml
# or pipe it with a heredoc: cat <<EOF | kubectl apply -f -
```

**4. Watch it:**

```bash
argocd app get bankapp        # status, health, resources
argocd app wait bankapp       # block until healthy
kubectl get pods -n bankapp -w   # -w = watch live
```

Expected after 5-10 minutes: `Health: Healthy`, `Sync: Synced`.

**The resource tree ArgoCD shows** (AI-BankApp): Namespace, StorageClass (`gp3`), two PVCs (`mysql-pvc`, `ollama-pvc`), ConfigMap, Secret, Deployments (`mysql`, `ollama`, `bankapp` x4 pods), three Services, and an HPA (Horizontal Pod Autoscaler).

**Check history:**

```bash
argocd app history bankapp
```

---

## 🩹 8. Self-Healing and Drift

With `selfHeal: true`, manual cluster edits are undone. ArgoCD checks about every **3 minutes** by default.

| Test | Command | Result |
|------|---------|--------|
| Scale down by hand | `kubectl scale deployment bankapp -n bankapp --replicas=1` | ArgoCD scales it back to the Git value. |
| Delete a ConfigMap | `kubectl delete configmap bankapp-config -n bankapp` | ArgoCD recreates it from Git. |
| Edit a ConfigMap | `kubectl edit configmap bankapp-config -n bankapp` | ArgoCD overwrites your edit. |
| Change image by hand | `kubectl set image deployment/bankapp bankapp=nginx:latest -n bankapp` | Reverted to the image tag in Git. |
| Delete a Service | `kubectl delete service bankapp-service -n bankapp` | Recreated from Git. |

**Core promise:** the cluster always matches Git. To change anything, change Git (pull request, review, merge).

**If `selfHeal` is off:** the app shows `OutOfSync`, nothing is fixed, and you must sync manually.

---

## 🔄 9. Sync Strategies: Automated vs Manual

| | Automated sync | Manual sync |
|---|----------------|-------------|
| YAML | `syncPolicy: { automated: {...} }` | `syncPolicy: {}` |
| Behaviour | Applies Git changes on its own | Detects drift, waits for a human |
| Best for | Dev and staging | Production (review gate) |
| Risk | A bad commit goes live quickly | Slower, needs a person |

**Try manual mode:**

```bash
argocd app set bankapp --sync-policy none      # turn automation off
# edit k8s/configmap.yml in Git and push, wait ~3 min
argocd app get bankapp                         # shows OutOfSync
argocd app diff bankapp                        # see exact differences
argocd app sync bankapp --dry-run              # preview only
argocd app sync bankapp                        # apply for real
argocd app set bankapp --sync-policy automated --self-heal --auto-prune   # turn automation back on
```

**Speed tip:** configure a GitHub **webhook** so ArgoCD syncs instantly instead of waiting for the 3-minute poll. You can also change the interval with `timeout.reconciliation` in the `argocd-cm` ConfigMap.

---

## 🌊 10. Sync Waves (ordering resources)

**Problem:** MySQL must be ready before the app starts. By default ArgoCD applies things in a sensible kind-based order, but you often need to control it.

**Solution:** annotate each resource with a **wave number**. Lower numbers go first. Same number = in parallel. ArgoCD waits for a wave to be healthy before starting the next.

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "-2"
```

**AI-BankApp wave plan:**

| Wave | Resources | Purpose |
|------|-----------|---------|
| `-2` | Namespace, StorageClass | Infrastructure |
| `-1` | PVCs, ConfigMap, Secret | Configuration and storage |
| `0` | MySQL, Ollama, Services | Databases and networking |
| `1` | BankApp Deployment | The application |
| `2` | HPA | Autoscaling |

Rules: integers only, negatives run first, then 0, then positives. The annotation value must be a quoted string.

---

## ⏪ 11. Rollbacks vs git revert

ArgoCD records every sync as a revision.

```bash
argocd app history bankapp          # list revisions with IDs
argocd app rollback bankapp 1       # roll the cluster back to revision ID 1
```

After a rollback the app shows `OutOfSync`, because the cluster now matches an *older* commit while Git still has the *newer* one.

| | `argocd app rollback` | `git revert` |
|---|-----------------------|--------------|
| Changes the cluster | Yes, immediately | Yes, after ArgoCD syncs |
| Changes Git | **No** | **Yes** (new commit) |
| Audit trail | Weak | Full history |
| Nature | Temporary emergency fix | **GitOps-correct** fix |

```bash
git revert HEAD
git push
```

Note: with automated sync on, ArgoCD will fight a rollback and re-sync to Git. Rollback is meant for manual-sync apps or quick emergencies.

---

## 🌳 12. App of Apps Pattern

**Idea:** one **parent** Application whose Git folder contains **child** Application YAML files. Add a new YAML file, and a new app appears in the cluster.

```
argocd-apps/
  root-app.yaml        <- the parent (applied by hand once)
  bankapp.yaml         <- child
  monitoring.yaml      <- child (Helm chart: kube-prometheus-stack)
  envoy-gateway.yaml   <- child (Helm chart: gateway-helm)
```

**Parent:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<you>/AI-BankApp-DevOps.git
    targetRevision: feat/gitops
    path: argocd-apps        # the folder of child Applications
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd        # children are created in argocd
  syncPolicy:
    automated: { prune: true, selfHeal: true }
```

**A child pointing at a Helm chart:**

```yaml
spec:
  source:
    repoURL: https://prometheus-community.github.io/helm-charts
    chart: kube-prometheus-stack
    targetRevision: "65.*"
    helm:
      values: |
        grafana:
          adminPassword: admin123
```

Notes:

- `chart:` (instead of `path:`) means the source is a Helm chart.
- `finalizers: [resources-finalizer.argocd.argoproj.io]` makes deleting an Application also delete the resources it created.
- ArgoCD can deploy plain YAML, Helm and Kustomize, all in one cluster.

```bash
kubectl apply -f argocd-apps/root-app.yaml
argocd app list
```

---

## 🔔 13. Notifications

Pattern: **trigger** (when) + **template** (what message) + **service** (where to send).

```yaml
# ConfigMap argocd-notifications-cm (data section)
trigger.on-sync-succeeded: |
  - when: app.status.operationState.phase in ['Succeeded']
    send: [app-sync-succeeded]
trigger.on-health-degraded: |
  - when: app.status.health.status == 'Degraded'
    send: [app-health-degraded]
template.app-sync-succeeded: |
  message: "Application {{.app.metadata.name}} sync succeeded."
```

**Subscribe an app** with an annotation:

```bash
kubectl annotate application bankapp -n argocd \
  notifications.argoproj.io/subscribe.on-sync-succeeded.webhook=""
```

For Slack, add a Slack service with a webhook URL to the same ConfigMap. Check the controller:

```bash
kubectl get pods -n argocd -l app.kubernetes.io/component=notifications-controller
```

---

## 🔐 14. Projects and RBAC

**Project** = a boundary that limits which repos an app may read and which clusters/namespaces it may deploy to (multi-tenancy).
**RBAC** = Role-Based Access Control: who can do what.

```bash
argocd proj create bankapp-team \
  --description "AI-BankApp team project" \
  --src "https://github.com/<you>/AI-BankApp-DevOps.git" \
  --dest "https://kubernetes.default.svc,bankapp" \
  --dest "https://kubernetes.default.svc,monitoring"

argocd app set bankapp --project bankapp-team
```

This project can read only that repo and deploy only to `bankapp` and `monitoring`, not `kube-system` or `argocd`.

**RBAC policy** (ConfigMap `argocd-rbac-cm`):

```
p, role:bankapp-dev, applications, get,      bankapp-team/*, allow
p, role:bankapp-dev, applications, sync,     bankapp-team/*, allow
p, role:bankapp-dev, applications, rollback, bankapp-team/*, deny
g, bankapp-developers, role:bankapp-dev
```

- `p` = a permission line (subject, resource, action, object, allow/deny).
- `g` = group mapping (members of `bankapp-developers` get `role:bankapp-dev`).

---

## 🏭 15. End-to-End GitOps CI/CD Pipeline

**Split of duties:** CI (GitHub Actions) builds and updates Git. CD (ArgoCD) deploys. ArgoCD only needs *read* access to Git.

```
Developer pushes code
      |
GitHub Actions: build (Maven) -> test -> build Docker image -> push to DockerHub (tag = git SHA)
      |
Workflow edits k8s/bankapp-deployment.yml with the new tag and commits it back [skip ci]
      |
ArgoCD sees the new commit (<= 3 min) -> compares -> rolling update
      |
New pods start, old pods stop, zero downtime
```

**Workflow trigger:**

```yaml
on:
  push:
    branches: [feat/gitops]
    paths: ['src/**', 'pom.xml', 'Dockerfile']   # only app code, not manifests
  workflow_dispatch:                              # allow manual runs
```

Why `paths`? The pipeline itself edits manifests. Ignoring manifest paths prevents an infinite loop.

**Pipeline steps:**

| Step | What it does |
|------|--------------|
| Checkout | Clone the repo. |
| Set up JDK 21 | Install Java with Maven cache. |
| Build | `./mvnw clean package -DskipTests -B` |
| Test | `./mvnw test -B` (`continue-on-error: true`, so it does not block). |
| Set image tag | Short git SHA from `git rev-parse --short HEAD`. |
| Docker login | Uses secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`. |
| Build and push | Pushes `:latest` and `:<sha>`. |
| Update manifest | `sed` rewrites the image line. |
| Commit manifest | Bot commits with `[skip ci]`. |

**The critical GitOps step:**

```yaml
- name: Update Kubernetes deployment manifest
  run: |
    sed -i "s|image: ${{ env.DOCKERHUB_REPO }}:.*|image: ${{ env.DOCKERHUB_REPO }}:${{ steps.tag.outputs.sha_short }}|" k8s/bankapp-deployment.yml

- name: Commit updated manifest
  run: |
    git config user.name "github-actions[bot]"
    git config user.email "github-actions[bot]@users.noreply.github.com"
    git add k8s/bankapp-deployment.yml
    git diff --staged --quiet || git commit -m "ci: update bankapp image to ${{ steps.tag.outputs.sha_short }} [skip ci]"
    git push
```

- `sed -i "s|old|new|"` = edit a file in place, replacing text.
- `[skip ci]` in the message tells GitHub Actions not to run again.
- `git diff --staged --quiet || git commit` = commit only if something changed.
- Using the git SHA as the tag gives exact traceability from a running pod back to a commit.

**Setting up your fork:** add repo secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`; change `DOCKERHUB_REPO` in the workflow; point the Application at your fork with `argocd app set bankapp --repo <your-fork-url>`.

**Trigger and verify:**

```bash
git add src/ && git commit -m "feat: customize app title" && git push origin feat/gitops
argocd app get bankapp --refresh
argocd app wait bankapp
kubectl get pods -n bankapp -w
kubectl port-forward svc/bankapp-service -n bankapp 8080:8080   # open http://localhost:8080
```

**Helm tip:** in a Helm-based setup, the pipeline would update `values.yaml` instead of using `sed` on a manifest.

---

## 🧹 16. Teardown (clean up everything)

```bash
argocd app delete bankapp --cascade -y
argocd app delete monitoring --cascade -y
argocd app delete envoy-gateway --cascade -y
argocd app delete root-app --cascade -y

cd AI-BankApp-DevOps/terraform
terraform destroy          # type yes; takes 10-15 minutes
```

- `--cascade` also deletes the Kubernetes resources. **Without it, resources keep running and billing.**
- If `terraform destroy` hangs, look for leftover load balancers or EBS volumes created by Kubernetes.
- Verify in AWS Console: no EKS clusters, EC2 instances, load balancers, EBS volumes, or the project VPC. Check the billing dashboard.

---

## 💡 17. Tips, Gotchas, and Quick Q&A

**Gotchas**

- Default poll interval is 3 minutes; use webhooks or `argocd app sync` for speed.
- `selfHeal` needs `automated`.
- Rollback does not change Git. Follow with `git revert`.
- Resources applied with `kubectl apply` outside ArgoCD may conflict, since ArgoCD tracks resources by label.
- The Application object lives in `argocd`, but it deploys into other namespaces.
- `OutOfSync`? Use the Diff view or `argocd app diff`.
- Never commit real secrets to Git. Use tools like External Secrets or Sealed Secrets in real projects.

**Quick Q&A**

| Question | Short answer |
|----------|--------------|
| What is GitOps? | Git as the single source of truth, with an agent reconciling the cluster to it. |
| Push vs pull? | CI/CD pushes; GitOps agents pull. |
| What does `prune` do? | Deletes cluster resources that were removed from Git. |
| What does `selfHeal` do? | Reverts manual cluster changes. |
| What are sync waves? | Ordered deployment using integer annotations. |
| Why `[skip ci]`? | Stop the manifest-update commit from retriggering CI. |
| Best rollback in GitOps? | `git revert`, because Git stays the truth. |
| What is App of Apps? | A parent Application that creates child Applications from a folder. |

**Journey recap**

| Day | Topic |
|-----|-------|
| 84 | ArgoCD setup, first GitOps deploy, self-healing |
| 85 | Sync waves, rollbacks, App of Apps, notifications, RBAC |
| 86 | Full CI/CD pipeline, drift tests, teardown |
