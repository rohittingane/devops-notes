# ☸️ Kubernetes Master Cheat Sheet (Beginner Friendly)

> Based on my 90 Days of DevOps journey, Days 50 to 60. Every term is explained in plain words, with YAML examples you can copy.
> Companion file: `Kubernetes-Commands-Table.md` (quick kubectl reference).

---

## 📑 Table of Contents

1. [Why Kubernetes?](#-1-why-kubernetes)
2. [Architecture](#-2-architecture)
3. [Local cluster setup and kubectl basics](#-3-local-cluster-setup-and-kubectl-basics)
4. [Manifests and Pods](#-4-manifests-and-pods)
5. [Labels, selectors, namespaces](#-5-labels-selectors-and-namespaces)
6. [Deployments and ReplicaSets](#-6-deployments-and-replicasets)
7. [Services](#-7-services)
8. [ConfigMaps and Secrets](#-8-configmaps-and-secrets)
9. [Storage: Volumes, PV, PVC, StorageClass](#-9-storage-volumes-pv-pvc-storageclass)
10. [StatefulSets](#-10-statefulsets)
11. [Resource requests and limits](#-11-resource-requests-and-limits)
12. [Probes (health checks)](#-12-probes-health-checks)
13. [Metrics Server and HPA](#-13-metrics-server-and-hpa)
14. [Helm](#-14-helm)
15. [Capstone: WordPress + MySQL](#-15-capstone-wordpress--mysql)
16. [How everything connects](#-16-how-everything-connects)
17. [Troubleshooting guide](#-17-troubleshooting-guide)
18. [Glossary](#-18-glossary)

---

## 📘 1. Why Kubernetes?

**The problem.** Docker runs a container on one machine. In real life you need to run hundreds of containers across many servers. Questions appear quickly:

- What if a container crashes at 3 AM?
- What if traffic doubles?
- How do containers on different servers find each other?
- How do I update the app without downtime?
- Where does database data live when a container dies?

**Kubernetes (K8s)** is a **container orchestrator**. You tell it the **desired state** ("I want 3 copies of this app running"), and it works continuously to make reality match.

| Fact | Detail |
|---|---|
| Created by | Google engineers, open sourced in 2014 |
| Inspired by | Google's internal system called **Borg** |
| Maintained by | CNCF (Cloud Native Computing Foundation) |
| Name meaning | Greek for "helmsman" or "pilot" (the one who steers a ship) |
| Short form | **K8s** (K, then 8 letters, then s) |

**What it gives you**

| Feature | Plain meaning |
|---|---|
| Self-healing | Dead containers are replaced automatically |
| Scaling | More or fewer copies, by hand or automatically |
| Rolling updates | Replace old version with new gradually, with rollback |
| Service discovery | Stable names and IPs to reach apps |
| Config and secrets | Keep settings out of images |
| Storage orchestration | Attach persistent disks to apps |

---

## 🏗️ 2. Architecture

A **cluster** = a set of machines (nodes) managed by Kubernetes. Two kinds of nodes:

```
                    ┌─────────────── CONTROL PLANE (the brain) ───────────────┐
 you ── kubectl ──► │  API Server ◄──► etcd (database)                         │
                    │      ▲  ▲                                                │
                    │      │  └── Scheduler  (picks a node for new pods)        │
                    │      └───── Controller Manager (fixes drift)             │
                    └──────────────────────────┬───────────────────────────────┘
                                               │
                 ┌─────────────────────────────┴─────────────────────────┐
                 ▼                                                       ▼
        ┌── WORKER NODE 1 ──┐                                  ┌── WORKER NODE 2 ──┐
        │ kubelet           │                                  │ kubelet           │
        │ kube-proxy        │                                  │ kube-proxy        │
        │ container runtime │                                  │ container runtime │
        │  [Pod] [Pod]      │                                  │  [Pod] [Pod]      │
        └───────────────────┘                                  └───────────────────┘
```

### Control plane components

| Component | Plain explanation | If it breaks |
|---|---|---|
| **API Server** (`kube-apiserver`) | The front door. Every command and every component talks through it. Checks who you are and validates requests. | You cannot run kubectl or change anything. Running pods keep running. |
| **etcd** | Key-value database holding all cluster state (what should exist). Only the API server talks to it. | Cluster loses its memory; back it up! |
| **Scheduler** (`kube-scheduler`) | Decides which node a new pod goes to, based on free CPU/memory, rules, and labels. | New pods stay `Pending`. |
| **Controller Manager** | Many small control loops. Each compares desired vs actual state and fixes the difference (e.g. "3 replicas wanted, 2 exist, create one"). | No self-healing or scaling. |

### Worker node components

| Component | Plain explanation |
|---|---|
| **kubelet** | Agent on every node. Receives pod specs from the API server, tells the runtime to start containers, reports health back. |
| **kube-proxy** | Maintains network rules so Service IPs reach the right pods. |
| **Container runtime** | Software that actually runs containers (containerd, CRI-O). Docker itself is no longer used directly. |

### What happens on `kubectl apply -f pod.yaml`

| Step | Who | Action |
|---|---|---|
| 1 | kubectl | Reads the YAML, sends it to the API server |
| 2 | API Server | Authenticates, validates, stores it |
| 3 | etcd | Saves the desired state |
| 4 | Scheduler | Notices an unassigned pod, picks a node |
| 5 | kubelet (on that node) | Sees the assignment, asks runtime to start it |
| 6 | Container runtime | Pulls the image, starts the container |
| 7 | kubelet | Reports status back, visible via `kubectl get pods` |

**Failure questions**

- *API server down?* No new commands, no scheduling changes. Already running pods continue to run.
- *Worker node down?* Pods on it are marked lost; controllers recreate them on healthy nodes (if managed by a Deployment/StatefulSet). A bare pod is simply gone.

### Core vocabulary

| Term | Meaning |
|---|---|
| Cluster | All nodes together |
| Node | One machine (VM or physical) |
| Pod | Smallest deployable unit, wraps one or more containers |
| Control plane | The management layer |
| Desired state | What you declared in YAML |
| Reconciliation | Constantly pushing actual state toward desired state |

---

## 🛠️ 3. Local cluster setup and kubectl basics

**kubectl** is the command line client for the API server. It reads connection info from the **kubeconfig** file (`~/.kube/config`), which holds clusters, users and **contexts** (a context = cluster + user + default namespace).

**Local cluster tools** (both need a container/VM driver, kind needs Docker):

| Tool | Notes |
|---|---|
| **kind** ("Kubernetes in Docker") | Nodes are Docker containers. Fast, great for learning and CI. |
| **minikube** | Single-node VM or container cluster, has addons (`metrics-server`) and `minikube service` helper. |

```bash
kubectl version --client          # is kubectl installed?
docker ps                         # kind needs Docker running
kind create cluster --name dev    # create a cluster
kind get clusters                 # list kind clusters
kubectl cluster-info              # API server and DNS addresses
kubectl get nodes -o wide         # nodes, IPs, OS, runtime
kubectl describe node <node>      # capacity, conditions, pods on it
kubectl get pods -n kube-system   # control plane pods (apiserver, etcd, scheduler...)
kubectl config get-contexts       # list contexts
kubectl config current-context    # which cluster am I talking to?
kubectl config use-context <name> # switch
```

Tip: the control plane components themselves run as pods in the `kube-system` namespace, so you can match what you drew in the diagram to real pods.

---

## 📦 4. Manifests and Pods

### What is a Pod?
A **Pod** wraps one (sometimes more) containers that share the same network (one IP, `localhost` between them) and storage. You rarely create bare pods in real life (use Deployments), but everything builds on them.

### What is a manifest?
A **manifest** is a YAML file describing the object you want. Every manifest has four top-level parts:

| Field | Meaning | Example |
|---|---|---|
| `apiVersion` | Which API group/version defines this kind | `v1`, `apps/v1` |
| `kind` | Type of object | `Pod`, `Deployment` |
| `metadata` | Name, namespace, labels | `name: nginx-pod` |
| `spec` | The desired state details | containers, ports... |

(Some kinds like ConfigMap and Secret use `data` instead of `spec`.)

**Common apiVersion cheatsheet**

| Kind | apiVersion |
|---|---|
| Pod, Service, ConfigMap, Secret, Namespace, PV, PVC | `v1` |
| Deployment, StatefulSet, ReplicaSet, DaemonSet | `apps/v1` |
| HorizontalPodAutoscaler | `autoscaling/v2` |
| Ingress | `networking.k8s.io/v1` |

### Example: nginx Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx          # labels are tags used by selectors
spec:
  containers:
    - name: nginx       # container name inside the pod
      image: nginx:1.25 # always pin a version, avoid :latest
      ports:
        - containerPort: 80   # documentation of the port the app listens on
```

### Example: BusyBox pod running a command

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: busybox-pod
spec:
  restartPolicy: Never          # Always (default), OnFailure, Never
  containers:
    - name: busybox
      image: busybox:1.36
      command: ["sh", "-c", "echo Hello from BusyBox && sleep 3600"]
```

### Imperative vs declarative

| Style | How | When |
|---|---|---|
| Imperative | `kubectl run`, `kubectl create`, `kubectl scale` | Quick tests, generating templates |
| Declarative | Write YAML, `kubectl apply -f` | Real work, version control (Git) |

Generate a template without creating anything:

```bash
kubectl run web --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl apply -f pod.yaml --dry-run=client   # check YAML locally
kubectl apply -f pod.yaml --dry-run=server   # validate against the real API
```

### Pod lifecycle statuses

| Status | Meaning |
|---|---|
| Pending | Accepted but not running yet (scheduling, pulling image) |
| ContainerCreating | Node assigned, container being set up |
| Running | At least one container is running |
| Succeeded / Completed | All containers exited with code 0 |
| Failed | Container exited non-zero |
| CrashLoopBackOff | Container keeps crashing, kubelet waits longer between restarts |
| ImagePullBackOff / ErrImagePull | Cannot download image (typo, private registry) |
| OOMKilled | Container exceeded memory limit |

### Everyday pod commands

```bash
kubectl apply -f pod.yaml
kubectl get pods -o wide                  # shows node and pod IP
kubectl describe pod nginx-pod            # events at the bottom = best debugging info
kubectl logs nginx-pod                    # container output
kubectl logs nginx-pod -c sidecar -f      # specific container, follow
kubectl exec -it nginx-pod -- /bin/sh     # shell inside (use sh if bash missing)
kubectl delete -f pod.yaml
```

---

## 🏷️ 5. Labels, selectors and namespaces

### Labels
Key-value tags on objects. Kubernetes does not care about their meaning, but **selectors** use them to connect objects (Service to Pods, Deployment to Pods).

```bash
kubectl get pods --show-labels
kubectl get pods -l app=nginx             # filter
kubectl get pods -l 'env in (dev,qa)'
kubectl label pod nginx-pod env=dev       # add
kubectl label pod nginx-pod env-          # remove (note trailing dash)
```

### Namespaces
Virtual folders inside a cluster. They separate teams, apps or environments and allow per-namespace quotas and permissions.

| Default namespace | Purpose |
|---|---|
| `default` | Where things go if you do not specify |
| `kube-system` | Kubernetes' own components |
| `kube-public` | Publicly readable info |
| `kube-node-lease` | Node heartbeat objects |

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```

```bash
kubectl create namespace staging
kubectl get pods -n dev                # one namespace
kubectl get pods -A                    # all namespaces
kubectl config set-context --current --namespace=dev   # change default
```

Notes: Nodes, PVs and StorageClasses are **cluster-wide** (not namespaced). Deleting a namespace deletes everything inside it. Services can be reached across namespaces by full DNS name.

---

## 🚀 6. Deployments and ReplicaSets

A **Deployment** manages a set of identical, interchangeable pods. Chain of ownership:

```
Deployment  ──creates──►  ReplicaSet  ──creates──►  Pods
(rollouts,                (keeps N pods alive)
 rollbacks)
```

It gives you: **self-healing**, **scaling**, **rolling updates**, **rollbacks**. Best for stateless apps.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deploy
  namespace: dev
spec:
  replicas: 3                  # how many pods
  selector:
    matchLabels:
      app: nginx               # which pods I own...
  template:                    # ...pod blueprint
    metadata:
      labels:
        app: nginx             # MUST match selector.matchLabels
    spec:
      containers:
        - name: nginx
          image: nginx:1.24
          ports:
            - containerPort: 80
```

> Golden rule: `selector.matchLabels` must match `template.metadata.labels`, otherwise the Deployment will not manage its pods (and the API rejects it).

### Reading `kubectl get deploy`

| Column | Meaning |
|---|---|
| READY | ready pods / desired pods (`3/3`) |
| UP-TO-DATE | pods already on the latest template |
| AVAILABLE | pods ready for users |

### Self-healing
Delete a pod and the ReplicaSet creates a new one with a **new random name and new IP**. This is why you never hardcode pod IPs.

### Scaling

```bash
kubectl scale deployment nginx-deploy --replicas=5 -n dev
```
Scaling down terminates the extra pods.

### Rolling update and rollback

```bash
kubectl set image deployment/nginx-deploy nginx=nginx:1.25 -n dev
kubectl rollout status deployment/nginx-deploy -n dev
kubectl rollout history deployment/nginx-deploy -n dev
kubectl rollout undo deployment/nginx-deploy -n dev            # previous revision
kubectl rollout undo deployment/nginx-deploy --to-revision=1
kubectl rollout restart deployment/nginx-deploy                # restart all pods gradually
```

A rolling update creates a new ReplicaSet and shifts pods over gradually (controlled by `maxSurge` and `maxUnavailable`), so the app stays up. The old ReplicaSet is kept (scaled to 0) to enable rollback.

---

## 🌐 7. Services

**Why?** Pod IPs change whenever pods are replaced, and a Deployment has many pods. A **Service** gives a **stable virtual IP and DNS name** and load balances to healthy pods that match its label selector.

```
client ──► Service (stable IP/DNS) ──► Endpoints ──► Pod A / Pod B / Pod C
                 selector: app=nginx   (list of ready pod IPs)
```

### Service types

| Type | Reachable from | Use case | Notes |
|---|---|---|---|
| **ClusterIP** (default) | Inside cluster only | Internal communication (backend, DB) | Test from a temporary pod |
| **NodePort** | Outside, via `<node-ip>:<nodePort>` | Dev/test access | Port range 30000-32767; also creates a ClusterIP |
| **LoadBalancer** | Outside, via cloud load balancer | Production on cloud | Needs a cloud provider; shows `<pending>` EXTERNAL-IP on local clusters; also creates NodePort + ClusterIP |
| **ExternalName** | Inside | Alias to an external DNS name | Returns a CNAME |
| **Headless** (`clusterIP: None`) | Inside | Direct pod DNS (StatefulSets) | No virtual IP, DNS returns pod IPs |

### The three port fields

| Field | Meaning |
|---|---|
| `port` | Port the **Service** listens on |
| `targetPort` | Port the **Pod/container** listens on |
| `nodePort` | Port opened on every **node** (NodePort/LoadBalancer) |

### ClusterIP

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-svc
spec:
  type: ClusterIP          # default, can be omitted
  selector:
    app: nginx             # must match pod labels
  ports:
    - port: 80
      targetPort: 80
```

### NodePort

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080      # optional, auto-picked if omitted
```

### LoadBalancer

```yaml
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```
Local trick: `minikube tunnel` gives it an external IP.

### Service DNS

CoreDNS gives every Service a name:

```
<service>.<namespace>.svc.cluster.local
```

- Same namespace: `curl http://nginx-svc` works (short name)
- Other namespace: `curl http://nginx-svc.dev` or the full name

```bash
kubectl run tmp --rm -it --image=busybox:1.36 --restart=Never -- sh
# inside:
wget -qO- http://nginx-svc
nslookup nginx-svc          # IP equals the CLUSTER-IP from "kubectl get svc"
```

### Debug a Service
`kubectl get endpoints nginx-svc` shows which pod IPs it routes to. **Empty endpoints = selector mismatch or pods not Ready.**

```bash
kubectl expose deployment nginx-deploy --port=80 --type=NodePort   # quick imperative way
kubectl port-forward svc/nginx-svc 8080:80                         # reach it from your laptop
minikube service nginx-nodeport --url                              # minikube helper
```

---

## 🔧 8. ConfigMaps and Secrets

Principle: **keep configuration out of the image**, so the same image runs in dev and prod.

| | ConfigMap | Secret |
|---|---|---|
| For | Non-sensitive settings | Passwords, tokens, keys |
| Storage format | Plain text | **base64 encoded** (NOT encrypted!) |
| Size limit | 1 MiB | 1 MiB |

> Warning: base64 is only an encoding, anyone can decode it. Protect Secrets with RBAC (access control), enable encryption at rest in etcd, or use an external secret manager for production. Never commit Secret YAML with real values to Git.

### Create ConfigMaps

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=APP_PORT=8080

kubectl create configmap nginx-config --from-file=default.conf=./default.conf
# key "default.conf" becomes the filename when mounted
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  APP_DEBUG: "false"      # values are strings, quote booleans/numbers
  APP_PORT: "8080"
```

### Create Secrets

```bash
kubectl create secret generic db-credentials \
  --from-literal=DB_USER=admin \
  --from-literal=DB_PASSWORD='s3cureP@ss'

kubectl get secret db-credentials -o jsonpath='{.data.DB_PASSWORD}' | base64 --decode
echo -n 'value' | base64        # -n avoids encoding a trailing newline
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque                  # generic secret
stringData:                   # write plain text, K8s stores it base64 under data
  DB_USER: admin
  DB_PASSWORD: s3cureP@ss
# alternative: data: with base64 values you encoded yourself
```

### Use them in a Pod

| Method | Syntax | Updates live? |
|---|---|---|
| All keys as env vars | `envFrom: configMapRef / secretRef` | No (needs pod restart) |
| One key as env var | `env: valueFrom: configMapKeyRef / secretKeyRef` | No |
| Mounted as files | `volumes` + `volumeMounts` | **Yes**, after ~30-60 s |

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-demo
spec:
  containers:
    - name: app
      image: nginx:1.25
      envFrom:                       # every key becomes an env var
        - configMapRef:
            name: app-config
      env:                           # single key
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: DB_USER
      volumeMounts:
        - name: nginx-conf
          mountPath: /etc/nginx/conf.d      # each key becomes a file here
        - name: creds
          mountPath: /etc/db-credentials
          readOnly: true
  volumes:
    - name: nginx-conf
      configMap:
        name: nginx-config
    - name: creds
      secret:
        secretName: db-credentials
```

Mounted Secret files contain the **decoded plain text**, not base64.

Live update test: `kubectl patch configmap live-config --type merge -p '{"data":{"message":"world"}}'`.

---

## 💾 9. Storage: Volumes, PV, PVC, StorageClass

**Problem:** container filesystems are ephemeral. When a pod dies, its data dies. Databases need storage that outlives pods.

### Volume types at a glance

| Type | Lifetime | Use |
|---|---|---|
| `emptyDir` | Same as the **pod** (survives container restart, lost when pod deleted) | Scratch space, sharing between containers |
| `hostPath` | Lives on the node's disk | Learning only; breaks if pod moves nodes; insecure |
| PVC-backed | Independent of pods | Real persistent data |

```yaml
# emptyDir demo (data is lost when the pod is deleted)
apiVersion: v1
kind: Pod
metadata:
  name: ephemeral-pod
spec:
  containers:
    - name: writer
      image: busybox:1.36
      command: ["sh","-c","date >> /data/message.txt && sleep 3600"]
      volumeMounts:
        - name: tmp
          mountPath: /data
  volumes:
    - name: tmp
      emptyDir: {}
```

### The PV / PVC model

| Object | Who creates it | What it is | Scope |
|---|---|---|---|
| **PersistentVolume (PV)** | Admin (or automatically) | A piece of real storage in the cluster | Cluster-wide |
| **PersistentVolumeClaim (PVC)** | Developer | A *request* for storage ("I need 500Mi, RWO") | Namespaced |
| **StorageClass** | Admin | Template describing how to auto-create PVs | Cluster-wide |

Think of PV as a parking space, PVC as a ticket asking for one, and the pod uses the ticket. Kubernetes **binds** a PVC to a PV that satisfies its size, access mode and class.

### Static provisioning (admin makes the PV first)

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-1gi
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /tmp/k8s-pv-data      # learning only
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
  storageClassName: manual      # "" would disable dynamic provisioning
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pvc-pod
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh","-c","echo \"$(date) hello\" >> /data/message.txt && sleep 3600"]
      volumeMounts:
        - name: storage
          mountPath: /data
  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: my-pvc
```

Delete and recreate the pod: the file now holds lines from both pods.

### Access modes

| Mode | Short | Meaning |
|---|---|---|
| ReadWriteOnce | RWO | Read-write by a single **node** |
| ReadOnlyMany | ROX | Read-only by many nodes |
| ReadWriteMany | RWX | Read-write by many nodes (needs NFS-like storage) |
| ReadWriteOncePod | RWOP | Read-write by a single **pod** |

### Reclaim policies (what happens when the PVC is deleted)

| Policy | Result |
|---|---|
| `Retain` | PV kept, status `Released`, data kept; admin must clean manually |
| `Delete` | PV and underlying storage deleted (default for dynamic) |
| `Recycle` | Deprecated |

### PV status flow
`Available` → `Bound` → `Released` (→ `Failed` if reclaim fails)

### Dynamic provisioning
Developer creates only a PVC with a `storageClassName`; the StorageClass **provisioner** creates the PV automatically.

```bash
kubectl get storageclass          # default one is marked "(default)"
kubectl describe storageclass standard
```
Look at: provisioner, reclaimPolicy, volumeBindingMode (`WaitForFirstConsumer` means the PV is created only when a pod uses the PVC, so it lands in the right zone/node).

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: standard
  resources:
    requests:
      storage: 1Gi
```

### Cleanup order
Delete pods first, then PVCs, then leftover PVs. The dynamic PV disappears (Delete policy); the manual one shows `Released` (Retain policy) and must be removed by hand.

---

## 🗃️ 10. StatefulSets

Deployments treat pods as disposable clones. **Databases** (MySQL, PostgreSQL, Kafka, etcd) need identity and their own data. A **StatefulSet** provides it.

| Feature | Deployment | StatefulSet |
|---|---|---|
| Pod names | Random (`app-7d9f-xk2`) | Stable, ordered (`web-0`, `web-1`, `web-2`) |
| Startup order | All at once | One by one: 0, then 1 (when 0 is Ready), then 2 |
| Shutdown order | Any | Reverse (2, 1, 0) |
| Storage | Usually shared PVC | **Own PVC per pod** via `volumeClaimTemplates` |
| Network identity | None | Stable DNS per pod |
| Short name | `deploy` | `sts` |
| Best for | Stateless apps | Databases, queues, clustered apps |

### Needs a Headless Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  clusterIP: None         # headless: no virtual IP, DNS returns each pod
  selector:
    app: web
  ports:
    - port: 80
      name: http
```

### StatefulSet manifest

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: web          # must match the headless Service name
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          volumeMounts:
            - name: web-data
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:      # a PVC is stamped out for each pod
    - metadata:
        name: web-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 100Mi
```

### Naming patterns

| Thing | Pattern | Example |
|---|---|---|
| Pod | `<sts-name>-<ordinal>` | `web-0` |
| PVC | `<template-name>-<sts-name>-<ordinal>` | `web-data-web-0` |
| Pod DNS | `<pod>.<headless-svc>.<ns>.svc.cluster.local` | `web-0.web.default.svc.cluster.local` |

```bash
kubectl run dns-test --rm -it --image=busybox:1.36 --restart=Never -- nslookup web-0.web.default.svc.cluster.local
# IP returned equals the pod IP in: kubectl get pods -o wide
```

### Key behaviours

- Delete `web-0`: it returns as `web-0` and **reattaches the same PVC**, data intact.
- Scale up creates new pods in order; scale down removes them in reverse.
- **Scaling down does NOT delete PVCs** (data safety). Deleting the StatefulSet does not delete PVCs either. Remove them manually with `kubectl delete pvc`.

---

## ⚖️ 11. Resource requests and limits

Kubernetes needs to know how big your containers are.

| Setting | Meaning | Who uses it |
|---|---|---|
| **requests** | Guaranteed minimum | **Scheduler** (picks a node with enough room) |
| **limits** | Hard maximum | **kubelet/kernel** at runtime |

**Units**

| Resource | Units |
|---|---|
| CPU | `1` = 1 core = `1000m`; `100m` = 0.1 core |
| Memory | `Mi` (mebibytes), `Gi` (gibibytes); `128Mi`, `1Gi` |

```yaml
spec:
  containers:
    - name: app
      image: nginx:1.25
      resources:
        requests:
          cpu: 100m
          memory: 128Mi
        limits:
          cpu: 250m
          memory: 256Mi
```

### What happens when you exceed limits

| Resource | Type | Over the limit |
|---|---|---|
| CPU | Compressible | **Throttled** (slowed down) |
| Memory | Incompressible | **OOMKilled** (killed), exit code **137** (128 + SIGKILL 9) |

### Pending because of too-big requests
If a request (e.g. `cpu: 100`, `memory: 128Gi`) exceeds any node, the pod stays `Pending`. `kubectl describe pod` Events show: `0/1 nodes are available: Insufficient cpu / Insufficient memory`.

### QoS classes (eviction priority when node is short on resources)

| Class | Rule | Evicted |
|---|---|---|
| **Guaranteed** | requests == limits for all containers (CPU and memory) | Last |
| **Burstable** | requests set but lower than limits | Middle |
| **BestEffort** | nothing set | First |

Check with `kubectl describe pod <name> | grep -i qos`.

Other guardrails: `LimitRange` (defaults/min/max per container in a namespace) and `ResourceQuota` (total cap per namespace).

OOM demo: image `polinux/stress` with limit `100Mi` and args `["--vm","1","--vm-bytes","200M","--vm-hang","1"]`. Check `kubectl describe pod` for `Reason: OOMKilled`.

---

## 🩺 12. Probes (health checks)

A running container is not necessarily a healthy one. Probes let the kubelet check.

| Probe | Question | On failure | Typical use |
|---|---|---|---|
| **startupProbe** | Has it finished starting? | Container killed (restarted) | Slow-starting apps; disables the other two until it passes |
| **livenessProbe** | Is it alive or stuck? | Container **restarted** | Detect deadlocks |
| **readinessProbe** | Can it take traffic right now? | Pod **removed from Service endpoints**, no restart | Warm-up, temporary overload |

### Check mechanisms

| Type | How |
|---|---|
| `httpGet` | HTTP request, 200-399 = success |
| `tcpSocket` | Can it open a TCP connection? |
| `exec` | Run a command inside, exit code 0 = success |
| `grpc` | gRPC health check |

### Timing fields

| Field | Meaning | Default |
|---|---|---|
| `initialDelaySeconds` | Wait before first probe | 0 |
| `periodSeconds` | Time between probes | 10 |
| `timeoutSeconds` | Time to answer | 1 |
| `successThreshold` | Passes needed to become healthy | 1 |
| `failureThreshold` | Consecutive failures before action | 3 |

### Examples

```yaml
spec:
  containers:
    - name: app
      image: nginx:1.25
      startupProbe:                  # up to 12 x 5 = 60 s to start
        exec:
          command: ["cat", "/tmp/started"]
        periodSeconds: 5
        failureThreshold: 12
      livenessProbe:                 # restart if stuck
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 5
        failureThreshold: 3
      readinessProbe:                # stop traffic if not ready
        httpGet:
          path: /
          port: 80
        periodSeconds: 5
```

Liveness with exec (busybox that deletes its health file after 30 s, so after 3 failed checks it is restarted):

```yaml
command: ["sh","-c","touch /tmp/healthy; sleep 30; rm -f /tmp/healthy; sleep 600"]
livenessProbe:
  exec:
    command: ["cat","/tmp/healthy"]
  periodSeconds: 5
  failureThreshold: 3
```

Readiness demo: break nginx with `kubectl exec <pod> -- rm /usr/share/nginx/html/index.html`. After a few seconds READY shows `0/1`, `kubectl get endpoints` is empty, **RESTARTS stays 0**.

Startup probe warning: with `failureThreshold: 2` and a 20-second start, the container would be killed before it ever finishes starting.

Watch with `kubectl get pod -w` and read the Events in `kubectl describe pod`.

---

## 📈 13. Metrics Server and HPA

### Metrics Server
A cluster add-on that collects **current** CPU/memory usage from each kubelet (about every 15 s) and exposes it through the API. It powers `kubectl top` and the HPA.

```bash
kubectl get pods -n kube-system | grep metrics-server     # already there?
minikube addons enable metrics-server                      # minikube
# kind / kubeadm: apply the official components.yaml from the metrics-server releases.
# On local clusters you may need the --kubelet-insecure-tls arg (never in production).
kubectl top nodes
kubectl top pods -A --sort-by=cpu
```

`kubectl top` = **actual usage now**. `kubectl describe pod` = **configured** requests/limits. Different things.

### HPA (Horizontal Pod Autoscaler)
Automatically changes the **number of replicas** of a Deployment, StatefulSet or ReplicaSet based on metrics. (Horizontal = more pods; Vertical = bigger pods.)

**Requirements**
1. Metrics Server running.
2. Pods must define `resources.requests` (HPA computes usage as a percent of the request). Without them, TARGETS shows `<unknown>`.

**Formula**

```
desiredReplicas = ceil( currentReplicas x currentUsage / targetUsage )
```
Example: 2 pods at 100% CPU with target 50% gives ceil(2 x 100/50) = 4 pods.

**Behaviour:** checks every ~15 s; scales up quickly; scales down slowly (default 5 min stabilization window to prevent flapping).

Imperative:

```bash
kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10
kubectl get hpa -w
```

Declarative (`autoscaling/v2`):

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
  behavior:                          # fine-tune speed
    scaleUp:
      stabilizationWindowSeconds: 0
    scaleDown:
      stabilizationWindowSeconds: 300
```

| API version | Supports |
|---|---|
| `autoscaling/v1` | CPU only |
| `autoscaling/v2` | CPU, memory, custom/external metrics, `behavior` |

Load test:

```bash
kubectl run load-generator --image=busybox:1.36 --restart=Never -- \
  /bin/sh -c "while true; do wget -q -O- http://php-apache; done"
kubectl delete pod load-generator     # stop the load
```

---

## ⛵ 14. Helm

**Helm** = the package manager for Kubernetes (like apt/yum/brew). Instead of many YAML files, you install one packaged application.

| Concept | Meaning |
|---|---|
| **Chart** | A package of templated Kubernetes manifests |
| **Release** | One installed instance of a chart in the cluster (has a name and revision history) |
| **Repository** | Place where charts are published (e.g. Bitnami) |
| **Values** | Settings that customize a chart |

```bash
helm version
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo nginx
helm show values bitnami/nginx > defaults.yaml     # see what you can change

helm install my-nginx bitnami/nginx
helm install web2 bitnami/nginx --set replicaCount=3 --set service.type=NodePort
helm install web3 bitnami/nginx -f custom-values.yaml

helm list
helm status my-nginx
helm get values my-nginx          # your overrides (--all for everything)
helm get manifest my-nginx        # rendered YAML

helm upgrade my-nginx bitnami/nginx --set replicaCount=5
helm history my-nginx
helm rollback my-nginx 1          # creates NEW revision (3), does not erase 2
helm uninstall my-nginx
```

`custom-values.yaml` example:

```yaml
replicaCount: 3
service:
  type: NodePort
resources:
  limits:
    cpu: 200m
    memory: 256Mi
```

### Build your own chart

```bash
helm create my-app
helm lint my-app                           # check for mistakes
helm template my-release ./my-app          # render YAML locally, nothing installed
helm install my-release ./my-app
helm upgrade my-release ./my-app --set replicaCount=5
```

```
my-app/
├── Chart.yaml        # name, version, description
├── values.yaml       # default settings
├── charts/           # dependencies
└── templates/        # YAML with Go templating
    ├── deployment.yaml
    ├── service.yaml
    └── _helpers.tpl  # reusable snippets
```

Template syntax:

```yaml
replicas: {{ .Values.replicaCount }}        # from values.yaml
name: {{ .Release.Name }}-{{ .Chart.Name }} # release and chart metadata
{{- if .Values.autoscaling.enabled }} ... {{- end }}
```

Note: Helm rollback is like Deployment rollout undo, but for the whole stack. `--keep-history` on uninstall retains release records.

---

## 🧩 15. Capstone: WordPress + MySQL

Everything together in a `capstone` namespace.

```
 Browser ─► NodePort Service :30080 ─► WordPress Deployment (2 pods, HPA 2-10)
                                          │  env: ConfigMap (host, db name)
                                          │  env: Secret (user, password)
                                          ▼
                        Headless Service "mysql" ─► StatefulSet mysql-0 ─► PVC (1Gi)
```

### Step 1: Namespace

```bash
kubectl create namespace capstone
kubectl config set-context --current --namespace=capstone
```

### Step 2: Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
  namespace: capstone
type: Opaque
stringData:
  MYSQL_ROOT_PASSWORD: rootpass123
  MYSQL_DATABASE: wordpress
  MYSQL_USER: wpuser
  MYSQL_PASSWORD: wppass123
```

### Step 3: MySQL headless Service and StatefulSet

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
  namespace: capstone
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
    - port: 3306
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
  namespace: capstone
spec:
  serviceName: mysql
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8.0
          ports:
            - containerPort: 3306
          envFrom:
            - secretRef:
                name: mysql-secret
          resources:
            requests: { cpu: 250m, memory: 512Mi }
            limits:   { cpu: 500m, memory: 1Gi }
          volumeMounts:
            - name: mysql-data
              mountPath: /var/lib/mysql
  volumeClaimTemplates:
    - metadata:
        name: mysql-data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

Verify: `kubectl exec -it mysql-0 -- mysql -u wpuser -pwppass123 -e "SHOW DATABASES;"`

### Step 4: WordPress ConfigMap and Deployment

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: wordpress-config
  namespace: capstone
data:
  WORDPRESS_DB_HOST: mysql-0.mysql.capstone.svc.cluster.local:3306
  WORDPRESS_DB_NAME: wordpress
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wordpress
  namespace: capstone
spec:
  replicas: 2
  selector:
    matchLabels:
      app: wordpress
  template:
    metadata:
      labels:
        app: wordpress
    spec:
      containers:
        - name: wordpress
          image: wordpress:latest
          ports:
            - containerPort: 80
          envFrom:
            - configMapRef:
                name: wordpress-config
          env:
            - name: WORDPRESS_DB_USER
              valueFrom:
                secretKeyRef: { name: mysql-secret, key: MYSQL_USER }
            - name: WORDPRESS_DB_PASSWORD
              valueFrom:
                secretKeyRef: { name: mysql-secret, key: MYSQL_PASSWORD }
          resources:
            requests: { cpu: 200m, memory: 256Mi }
            limits:   { cpu: 500m, memory: 512Mi }
          livenessProbe:
            httpGet: { path: /wp-login.php, port: 80 }
            initialDelaySeconds: 60
            periodSeconds: 10
          readinessProbe:
            httpGet: { path: /wp-login.php, port: 80 }
            initialDelaySeconds: 30
            periodSeconds: 5
```

### Step 5: Expose and autoscale

```yaml
apiVersion: v1
kind: Service
metadata:
  name: wordpress
  namespace: capstone
spec:
  type: NodePort
  selector:
    app: wordpress
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: wordpress-hpa
  namespace: capstone
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: wordpress
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

Access: `minikube service wordpress -n capstone` or `kubectl port-forward svc/wordpress 8080:80 -n capstone`.

### Step 6: Prove it works

| Test | Action | Expected |
|---|---|---|
| Self-healing (stateless) | `kubectl delete pod <wordpress-pod>` | Deployment recreates it in seconds, site stays up |
| Self-healing (stateful) | `kubectl delete pod mysql-0` | StatefulSet recreates `mysql-0`, same PVC |
| Persistence | Refresh the site after both | Blog post still present |
| Autoscaling | `kubectl get hpa -n capstone` | Shows min 2, max 10, target 50% |

Cleanup: `kubectl delete namespace capstone` removes everything inside (PVCs too, because the namespace owns them; any retained PV may need manual cleanup), then reset the default namespace:
`kubectl config set-context --current --namespace=default`.

Bonus: `helm install wp-helm bitnami/wordpress -n wp-helm --create-namespace` is far less typing, but you get less control (and it uses MariaDB by default).

### Concept-to-day map

| Concept | Day |
|---|---|
| Architecture, kubectl, kind/minikube | 50 |
| Manifests, Pods, labels | 51 |
| Namespaces, Deployments, rollouts | 52 |
| Services (ClusterIP, NodePort, LB, DNS) | 53 |
| ConfigMaps, Secrets | 54 |
| PV, PVC, StorageClass | 55 |
| StatefulSets, headless Service | 56 |
| Requests, limits, probes | 57 |
| Metrics Server, HPA | 58 |
| Helm | 59 |
| Capstone (all of the above) | 60 |

Production ideas to add next: Ingress with TLS, RBAC, NetworkPolicies, external secret manager, backups for the DB volume, a PodDisruptionBudget, a real managed StorageClass, pinned image tags, monitoring (Prometheus/Grafana).

---

## 🔗 16. How everything connects

```
Namespace (folder)
 ├─ Deployment ─► ReplicaSet ─► Pods ◄── labels/selector ── Service (stable IP, DNS)
 │                    ▲                                           ▲
 │                    └── HPA scales replicas (needs Metrics Server + requests)
 ├─ StatefulSet ─► Pods (web-0..n) ─► PVC per pod ─► PV ◄─ StorageClass
 │        └── Headless Service gives per-pod DNS
 ├─ ConfigMap / Secret ──► env vars or mounted files in Pods
 └─ Pod spec: resources (scheduler + limits), probes (restart / traffic control)
Helm = packages and installs a bundle of all the above with one command.
```

Key link rules to memorize:

- Service `selector` = Pod `labels`.
- Deployment `selector.matchLabels` = template `labels`.
- StatefulSet `serviceName` = headless Service name.
- Pod `claimName` = PVC `name`; PVC binds to PV by size, access mode, class.
- HPA `scaleTargetRef` = Deployment name.
- `envFrom`/`secretKeyRef` names must match existing ConfigMap/Secret names in the **same namespace**.

---

## 🚑 17. Troubleshooting guide

### Golden debugging routine

```bash
kubectl get pods -o wide                 # 1. status, node, restarts
kubectl describe pod <pod>               # 2. read EVENTS at the bottom
kubectl logs <pod> [--previous] [-c c]   # 3. app output (--previous = before last crash)
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl exec -it <pod> -- sh             # 4. look around inside
```

### Symptom table

| Symptom | Likely cause | What to check / fix |
|---|---|---|
| `Pending` pod | Not enough CPU/memory on any node; unbound PVC; node selector/taint | `describe pod` events ("Insufficient cpu"), lower requests, `kubectl get pvc` |
| `ImagePullBackOff` / `ErrImagePull` | Wrong image name/tag, private registry without credentials | Fix image, add `imagePullSecrets` |
| `CrashLoopBackOff` | App crashes at start, bad config, failing liveness probe | `logs --previous`, check env vars, probe path/delay |
| `OOMKilled`, exit code 137 | Memory limit too low or leak | Raise memory limit, fix app |
| `CreateContainerConfigError` | Missing ConfigMap/Secret or key | `kubectl get cm,secret`, check names and namespace |
| `0/1 READY` but Running | Readiness probe failing | Check probe path/port, `describe pod`, app logs |
| Service not reachable | Selector mismatch, wrong `targetPort`, pods not Ready | `kubectl get endpoints <svc>` (empty = problem), `describe svc` |
| NodePort not reachable | Wrong node IP, firewall, port out of 30000-32767 | `kubectl get nodes -o wide`, use `minikube service` or port-forward |
| LoadBalancer EXTERNAL-IP `<pending>` | No cloud provider (local cluster) | Use NodePort, port-forward or `minikube tunnel` |
| PVC `Pending` | No matching PV, wrong class/access mode, no default StorageClass | `kubectl get sc,pv,pvc`, `describe pvc` |
| PV `Released` and will not rebind | Retain policy keeps old claim reference | Delete/recreate PV (after saving data) |
| HPA shows `<unknown>` | Metrics Server missing, or pods have no CPU requests | `kubectl top pods`, add requests, wait ~1 min |
| `kubectl top` error | Metrics Server not ready | Check its pod in `kube-system`; on kind add `--kubelet-insecure-tls` |
| StatefulSet stuck at `web-0` | `web-0` not Ready (probe, PVC pending) | `describe pod web-0`, check PVC |
| Deployment not creating pods | Selector does not match template labels | Fix YAML labels |
| Connection refused to API | Cluster stopped, wrong context | `kind get clusters` / `minikube status`, `kubectl config current-context` |
| Changed ConfigMap, app unchanged | Env vars load only at start | Restart: `kubectl rollout restart deploy/<name>` |
| Wrong namespace "not found" | Looking in `default` | Add `-n <ns>` or `-A` |

### Quick rules of thumb

- Always read **Events** first.
- `Pending` = scheduler/storage problem; `CrashLoopBackOff` = app problem; `ImagePull...` = image/registry problem.
- Rolled out a bad version? `kubectl rollout undo` / `helm rollback`.
- Use `--dry-run=client -o yaml` to produce correct YAML skeletons instead of writing from memory.

---

## 📚 18. Glossary

| Term | Meaning |
|---|---|
| Orchestrator | Software that automates deploying, scaling and healing containers |
| Manifest | YAML file describing an object |
| Desired state | What you declare you want |
| Controller | Loop that makes actual state match desired state |
| ReplicaSet | Keeps a fixed number of identical pods running |
| Endpoints | Live list of pod IPs behind a Service |
| CoreDNS | Cluster DNS server giving Services names |
| Ephemeral | Temporary, lost when the pod goes away |
| Provisioner | Plugin that creates real storage for a StorageClass |
| Ordinal | The index number of a StatefulSet pod (0, 1, 2) |
| QoS | Quality of Service class, decides eviction order |
| Stabilization window | HPA wait time before changing replicas to avoid flapping |
| Release (Helm) | A named installed instance of a chart |
| Context | kubeconfig entry combining cluster, user, namespace |
| Taint / toleration | Node "keep out" mark and the pod's permission to ignore it |
| CRD | Custom Resource Definition, extends the Kubernetes API |
