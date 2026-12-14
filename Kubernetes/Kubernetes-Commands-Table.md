# 📋 Kubernetes Commands Table (kubectl + Helm Quick Reference)

> Quick lookup from my 90 Days of DevOps journey, Days 50 to 60. Each row: the command, what it does in plain words, and a copy-paste example.
> Companion file: `Kubernetes-Master-Cheat-Sheet.md` (full explanations and YAML).

**Handy shortcuts used everywhere**

| Shortcut | Meaning |
|---|---|
| `-n <ns>` | Target one namespace |
| `-A` | All namespaces (same as `--all-namespaces`) |
| `-o wide` | Extra columns (node, pod IP) |
| `-o yaml` | Full object as YAML |
| `-l key=value` | Filter by label |
| `-w` | Watch changes live |
| `--dry-run=client -o yaml` | Generate YAML without creating anything |
| Short names | `po` pods, `svc` services, `deploy` deployments, `sts` statefulsets, `pv`, `pvc`, `cm` configmaps, `ns` namespaces, `hpa` |

---

## 📋 1. Cluster Setup and Context

| Command | What it does | Example |
|---|---|---|
| `kind create cluster` | Starts a local cluster inside Docker containers | `kind create cluster --name devops-cluster` |
| `kind delete cluster` | Removes that local cluster | `kind delete cluster --name devops-cluster` |
| `minikube start` | Starts a local single-node cluster | `minikube start` |
| `minikube status` | Shows whether minikube is running | `minikube status` |
| `kubectl version --client` | Prints the kubectl version (no cluster needed) | `kubectl version --client` |
| `kubectl cluster-info` | Shows API server and DNS addresses | `kubectl cluster-info` |
| `kubectl get nodes` | Lists machines in the cluster and their status | `kubectl get nodes -o wide` |
| `kubectl describe node` | Shows capacity, allocated resources, conditions | `kubectl describe node devops-cluster-control-plane` |
| `kubectl config view` | Prints your kubeconfig | `kubectl config view --minify` |
| `kubectl config get-contexts` | Lists every cluster/user combo you can switch to | `kubectl config get-contexts` |
| `kubectl config current-context` | Shows which cluster kubectl is talking to now | `kubectl config current-context` |
| `kubectl config use-context` | Switches to another cluster | `kubectl config use-context kind-devops-cluster` |
| `kubectl config set-context --current --namespace=` | Sets a default namespace so you can drop `-n` | `kubectl config set-context --current --namespace=capstone` |
| `kubectl get pods -n kube-system` | Checks the control plane add-on pods are healthy | `kubectl get pods -n kube-system` |

---

## 📋 2. Pods

| Command | What it does | Example |
|---|---|---|
| `kubectl apply -f` | Creates or updates objects from a YAML file (declarative) | `kubectl apply -f nginx-pod.yaml` |
| `kubectl run` | Starts a single pod quickly (imperative) | `kubectl run redis-pod --image=redis:latest` |
| `kubectl run ... --dry-run=client -o yaml` | Prints the YAML for a pod without creating it | `kubectl run test-pod --image=nginx --dry-run=client -o yaml > pod.yaml` |
| `kubectl apply --dry-run=server` | Asks the API server to validate a file without saving | `kubectl apply -f broken-pod.yaml --dry-run=server` |
| `kubectl get pods` | Lists pods in the current namespace | `kubectl get pods -o wide` |
| `kubectl get pods -A` | Lists pods in every namespace | `kubectl get pods -A` |
| `kubectl get pods -w` | Streams status changes as they happen | `kubectl get pods -w` |
| `kubectl get pod <name> -o yaml` | Shows the full spec plus live status | `kubectl get pod redis-pod -o yaml` |
| `kubectl describe pod` | Shows details and the **Events** section (first stop when debugging) | `kubectl describe pod nginx-pod` |
| `kubectl logs` | Prints container stdout/stderr | `kubectl logs nginx-pod` |
| `kubectl logs -f` | Follows logs live | `kubectl logs -f nginx-pod` |
| `kubectl exec -it` | Opens an interactive shell inside a pod | `kubectl exec -it nginx-pod -- /bin/sh` |
| `kubectl exec` | Runs one command inside a pod | `kubectl exec pvc-demo-pod -- cat /data/message.txt` |
| `kubectl label` | Adds or changes a label on an object | `kubectl label pod nginx-pod environment=production` |
| `kubectl label ... key-` | Removes a label (trailing dash) | `kubectl label pod nginx-pod environment-` |
| `kubectl get pods --show-labels` | Shows labels as a column | `kubectl get pods --show-labels` |
| `kubectl get pods -l` | Filters pods by label selector | `kubectl get pods -l app=webapp,environment=staging` |
| `kubectl delete pod` | Deletes a pod (a bare pod is gone for good; a managed pod is recreated) | `kubectl delete pod nginx-pod` |
| `kubectl delete -f` | Deletes whatever the file defines | `kubectl delete -f webapp-pod.yaml` |

---

## 📋 3. Namespaces

| Command | What it does | Example |
|---|---|---|
| `kubectl get namespaces` | Lists all namespaces | `kubectl get namespaces` |
| `kubectl create namespace` | Creates a namespace | `kubectl create namespace dev` |
| `kubectl apply -f namespace.yaml` | Creates a namespace from YAML | `kubectl apply -f namespace.yaml` |
| `kubectl run -n` | Starts a pod inside a specific namespace | `kubectl run nginx-dev --image=nginx:latest -n dev` |
| `kubectl get <resource> -n` | Lists resources in one namespace | `kubectl get pods -n dev` |
| `kubectl get <resource> -A` | Lists resources everywhere | `kubectl get deployments -A` |
| `kubectl delete namespace` | Deletes a namespace **and everything inside it** | `kubectl delete namespace dev staging production` |
| `kubectl get all -n` | Quick snapshot of pods, services, deployments in a namespace | `kubectl get all -n capstone` |

---

## 📋 4. Deployments and Rollouts

| Command | What it does | Example |
|---|---|---|
| `kubectl create deployment` | Creates a deployment imperatively | `kubectl create deployment web --image=nginx --replicas=3` |
| `kubectl apply -f` | Creates or updates a deployment from YAML | `kubectl apply -f nginx-deployment.yaml` |
| `kubectl get deployments` | Lists deployments with READY / UP-TO-DATE / AVAILABLE | `kubectl get deployments -n dev` |
| `kubectl get replicasets` | Shows the ReplicaSets a deployment manages | `kubectl get replicasets -n dev` |
| `kubectl describe deployment` | Shows strategy, selector, events | `kubectl describe deployment nginx-deployment -n dev` |
| `kubectl scale deployment` | Changes the replica count | `kubectl scale deployment nginx-deployment --replicas=5 -n dev` |
| `kubectl set image` | Changes a container image (triggers a rolling update) | `kubectl set image deployment/nginx-deployment nginx=nginx:1.25 -n dev` |
| `kubectl rollout status` | Waits and reports until the rollout finishes | `kubectl rollout status deployment/nginx-deployment -n dev` |
| `kubectl rollout history` | Lists past revisions | `kubectl rollout history deployment/nginx-deployment -n dev` |
| `kubectl rollout undo` | Rolls back to the previous revision | `kubectl rollout undo deployment/nginx-deployment -n dev` |
| `kubectl rollout undo --to-revision` | Rolls back to a specific revision | `kubectl rollout undo deployment/nginx-deployment --to-revision=2 -n dev` |
| `kubectl delete deployment` | Removes the deployment, its ReplicaSets and pods | `kubectl delete deployment nginx-deployment -n dev` |

---

## 📋 5. Services

| Command | What it does | Example |
|---|---|---|
| `kubectl apply -f` | Creates a ClusterIP / NodePort / LoadBalancer service from YAML | `kubectl apply -f nodeport-service.yaml` |
| `kubectl expose deployment` | Creates a service for a deployment quickly | `kubectl expose deployment php-apache --port=80` |
| `kubectl expose pod` | Creates a service for a single pod | `kubectl expose pod readiness-demo-pod --port=80 --name=readiness-svc` |
| `kubectl get services` | Lists services (type, cluster IP, ports) | `kubectl get svc -o wide` |
| `kubectl describe service` | Shows selector, ports and **Endpoints** | `kubectl describe service web-app-loadbalancer` |
| `kubectl get endpoints` | Shows which pod IPs a service routes to (empty = selector mismatch or pods not ready) | `kubectl get endpoints readiness-svc` |
| `kubectl port-forward` | Maps a local port to a service or pod for testing | `kubectl port-forward svc/wordpress 8080:80 -n capstone` |
| `minikube service` | Opens a NodePort/LoadBalancer service from minikube | `minikube service wordpress -n capstone` |
| `kubectl run --rm -it` (DNS test) | Starts a throwaway pod to test service names | `kubectl run dns-test --image=busybox:1.28 --rm -it --restart=Never -- nslookup web-svc` |
| `kubectl delete service` | Removes a service | `kubectl delete service web-svc` |

---

## 📋 6. ConfigMaps and Secrets

| Command | What it does | Example |
|---|---|---|
| `kubectl create configmap --from-literal` | Builds a ConfigMap from key=value pairs | `kubectl create configmap app-config --from-literal=APP_ENV=production --from-literal=APP_PORT=8080` |
| `kubectl create configmap --from-file` | Builds a ConfigMap from a file's contents | `kubectl create configmap file-config --from-file=app.properties` |
| `kubectl get configmap` | Lists ConfigMaps | `kubectl get configmap` |
| `kubectl describe configmap` | Shows the keys and values | `kubectl describe configmap app-config` |
| `kubectl get configmap -o yaml` | Shows the stored data as YAML | `kubectl get configmap app-config -o yaml` |
| `kubectl patch configmap` | Edits ConfigMap data in place (volume-mounted copies refresh after a short delay) | `kubectl patch configmap live-config --type merge -p '{"data":{"MESSAGE":"world"}}'` |
| `kubectl create secret generic` | Creates an opaque Secret | `kubectl create secret generic db-credentials --from-literal=DB_USER=admin --from-literal=DB_PASSWORD=s3cureP@ss` |
| `kubectl get secrets` | Lists Secrets | `kubectl get secrets -n capstone` |
| `kubectl get secret -o yaml` | Shows values (base64-encoded, **not encrypted**) | `kubectl get secret db-credentials -o yaml` |
| `kubectl get secret -o jsonpath` + `base64 --decode` | Extracts and decodes one value | `kubectl get secret db-credentials -o jsonpath='{.data.DB_PASSWORD}' \| base64 --decode` |
| `kubectl exec ... cat` | Verifies a mounted config/secret file inside a pod | `kubectl exec nginx-live-config -- cat /etc/config/MESSAGE` |
| `kubectl delete configmap` / `secret` | Removes them (pods using them keep running until restarted) | `kubectl delete configmap app-config file-config` |

---

## 📋 7. Persistent Volumes and Claims (PV / PVC)

| Command | What it does | Example |
|---|---|---|
| `kubectl get pv` | Lists cluster-wide volumes (status: Available, Bound, Released) | `kubectl get pv` |
| `kubectl get pvc` | Lists claims in the namespace (status: Pending or Bound) | `kubectl get pvc -n capstone` |
| `kubectl describe pvc` | Shows why a claim is stuck and which volume it bound to | `kubectl describe pvc my-pvc` |
| `kubectl get storageclass` | Lists storage classes (dynamic provisioning); one is marked `(default)` | `kubectl get storageclass` |
| `kubectl describe storageclass` | Shows provisioner and reclaim policy | `kubectl describe storageclass` |
| `kubectl apply -f` | Creates a PV, PVC, or a pod that mounts one | `kubectl apply -f pvc-demo.yaml` |
| `kubectl exec ... cat` | Proves data survives pod deletion | `kubectl exec pvc-demo-pod -- cat /data/message.txt` |
| `kubectl delete pvc` | Releases the claim (the PV then follows its reclaim policy) | `kubectl delete pvc my-pvc` |
| `kubectl delete pv` | Removes a manually created volume | `kubectl delete pv my-pv` |

> Order of deletion that avoids surprises: pod first, then PVC, then PV.

---

## 📋 8. StatefulSets

| Command | What it does | Example |
|---|---|---|
| `kubectl apply -f` | Creates a StatefulSet (plus its headless service) | `kubectl apply -f statefulset.yaml` |
| `kubectl get sts` | Lists StatefulSets | `kubectl get sts` |
| `kubectl get pods -l` | Shows pods with stable names (`web-0`, `web-1`, ...) created in order | `kubectl get pods -l app=web -w` |
| `kubectl scale statefulset` | Scales up (adds the next ordinal) or down (removes the highest) | `kubectl scale statefulset web --replicas=5` |
| `kubectl get pvc` | Shows per-pod claims named `<template>-<pod>` | `kubectl get pvc` (look for `web-data-web-0`) |
| `kubectl exec` | Writes or reads per-pod data | `kubectl exec web-0 -- cat /usr/share/nginx/html/index.html` |
| `kubectl delete pod` | Deletes one pod; it returns with the same name and same data | `kubectl delete pod web-0` |
| `kubectl delete statefulset` | Removes the StatefulSet (PVCs stay behind as a safety feature) | `kubectl delete statefulset web` |
| `kubectl delete pvc` | Cleans up leftover claims manually | `kubectl delete pvc web-data-web-0 web-data-web-1 web-data-web-2` |

---

## 📋 9. Resources, Probes and Debugging

| Command | What it does | Example |
|---|---|---|
| `kubectl describe pod` | Shows Requests, Limits, **QoS Class**, probe settings, Events | `kubectl describe pod resource-demo-pod` |
| `kubectl describe pod` (OOM) | Look for `Reason: OOMKilled` and `Exit Code: 137` | `kubectl describe pod oom-demo-pod` |
| `kubectl describe pod` (Pending) | Events explain why the scheduler cannot place it (e.g. insufficient CPU) | `kubectl describe pod pending-demo-pod` |
| `kubectl describe node` | Compares what is allocated against node capacity | `kubectl describe node <node-name>` |
| `kubectl get pod -w` | Watches restarts and readiness changes live | `kubectl get pod liveness-demo-pod -w` |
| `kubectl get endpoints` | Confirms a not-ready pod was removed from a service | `kubectl get endpoints readiness-svc` |
| `kubectl exec ... rm` | Deliberately breaks a probe target to see the reaction | `kubectl exec readiness-demo-pod -- rm /usr/share/nginx/html/index.html` |
| `kubectl logs --previous` | Shows logs from the last crashed container | `kubectl logs nginx-pod --previous` |
| `kubectl get events` | Lists recent cluster events, oldest first | `kubectl get events --sort-by=.metadata.creationTimestamp` |
| `kubectl delete pod` (several) | Cleans up many demo pods at once | `kubectl delete pod oom-demo-pod pending-demo-pod liveness-demo-pod` |

**Common pod states and first move**

| Status | Likely meaning | First command |
|---|---|---|
| `Pending` | Not scheduled or PVC unbound | `kubectl describe pod <name>` |
| `ImagePullBackOff` | Wrong image name or no access | `kubectl describe pod <name>` |
| `CrashLoopBackOff` | App keeps crashing | `kubectl logs <name> --previous` |
| `OOMKilled` | Exceeded memory limit | `kubectl describe pod <name>` |
| Running but `0/1` READY | Readiness probe failing | `kubectl get endpoints <svc>` |

---

## 📋 10. Metrics and HPA

| Command | What it does | Example |
|---|---|---|
| `minikube addons enable metrics-server` | Turns on Metrics Server in minikube | `minikube addons enable metrics-server` |
| `kubectl get pods -n kube-system \| grep metrics-server` | Checks whether Metrics Server is already running | `kubectl get pods -n kube-system \| grep metrics-server` |
| `kubectl patch deployment metrics-server` | Adds `--kubelet-insecure-tls` (needed on kind) | `kubectl patch deployment metrics-server -n kube-system --type='json' -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'` |
| `kubectl top nodes` | Shows real CPU and memory use per node | `kubectl top nodes` |
| `kubectl top pods` | Shows real use per pod | `kubectl top pods -A` |
| `kubectl top pods --sort-by` | Finds the heaviest pods | `kubectl top pods -A --sort-by=cpu` |
| `kubectl autoscale deployment` | Creates an HPA imperatively | `kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10` |
| `kubectl apply -f` | Creates an HPA from YAML (autoscaling/v2) | `kubectl apply -f wordpress-hpa.yaml` |
| `kubectl get hpa` | Shows current vs target utilization and replicas | `kubectl get hpa php-apache --watch` |
| `kubectl describe hpa` | Shows scaling events and conditions | `kubectl describe hpa php-apache` |
| `kubectl run` (load generator) | Creates traffic to trigger scale-up | `kubectl run load-generator --image=busybox --restart=Never -- /bin/sh -c "while true; do wget -q -O- http://php-apache; done"` |
| `kubectl delete hpa` | Removes the autoscaler | `kubectl delete hpa php-apache` |

> `kubectl top` shows **actual usage**. `kubectl describe pod` shows **configured requests and limits**. They are different numbers. HPA needs CPU **requests** set on the target pods.

---

## 📋 11. Helm Basics

| Command | What it does | Example |
|---|---|---|
| `helm version` | Checks Helm is installed | `helm version` |
| `helm env` | Prints Helm paths and settings | `helm env` |
| `helm repo add` | Registers a chart repository | `helm repo add bitnami https://charts.bitnami.com/bitnami` |
| `helm repo update` | Refreshes the local chart index | `helm repo update` |
| `helm search repo` | Finds charts in added repos | `helm search repo nginx` |
| `helm show values` | Shows a chart's default settings you can override | `helm show values bitnami/nginx` |
| `helm install` | Installs a chart as a named release | `helm install my-nginx bitnami/nginx` |
| `helm install --set` | Installs with an inline override | `helm install my-nginx bitnami/nginx --set replicaCount=3` |
| `helm install -f` | Installs with a values file | `helm install my-nginx bitnami/nginx -f custom-values.yaml` |
| `helm install -n --create-namespace` | Installs into its own namespace | `helm install wp-helm bitnami/wordpress -n helm-demo --create-namespace` |
| `helm list` | Lists releases | `helm list` |
| `helm status` | Shows release status and notes | `helm status my-nginx` |
| `helm get values` | Shows your overrides (`--all` for everything) | `helm get values my-nginx` |
| `helm get manifest` | Shows the YAML Helm applied | `helm get manifest my-nginx` |
| `helm upgrade` | Changes a release (new values or chart version) | `helm upgrade my-nginx bitnami/nginx --set replicaCount=5` |
| `helm history` | Lists release revisions | `helm history my-nginx` |
| `helm rollback` | Returns to an earlier revision | `helm rollback my-nginx 1` |
| `helm uninstall` | Removes a release and its resources | `helm uninstall my-nginx` |
| `helm create` | Scaffolds a new chart | `helm create my-app` |
| `helm lint` | Checks chart structure for errors | `helm lint my-app` |
| `helm template` | Renders YAML locally without installing (great for debugging) | `helm template my-release ./my-app` |
| `kubectl get all -l app.kubernetes.io/instance=` | Lists everything a release created | `kubectl get all -l app.kubernetes.io/instance=my-nginx` |

---

## 📋 Bonus: Capstone Flow (WordPress + MySQL)

| Step | Command |
|---|---|
| Create namespace | `kubectl create namespace capstone` |
| Make it default | `kubectl config set-context --current --namespace=capstone` |
| Secret and ConfigMap | `kubectl create secret generic mysql-secret ...` then `kubectl apply -f wordpress-configmap.yaml` |
| Deploy database and app | `kubectl apply -f mysql-statefulset.yaml` then `kubectl apply -f wordpress-deployment.yaml` |
| Expose | `kubectl apply -f wordpress-service.yaml` |
| Autoscale | `kubectl apply -f wordpress-hpa.yaml` |
| Verify | `kubectl get all -n capstone` |
| Open the site | `kubectl port-forward svc/wordpress 8080:80 -n capstone` |
| Test self-healing | `kubectl delete pod mysql-0 -n capstone` (it returns with data intact) |
| Clean up | `kubectl delete namespace capstone` |
| Reset default | `kubectl config set-context --current --namespace=default` |
