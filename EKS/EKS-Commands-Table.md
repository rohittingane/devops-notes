# ⚡ EKS Commands Quick Reference

Format: **Command | What it does | Example**. Companion to `EKS-Master-Cheat-Sheet.md`.

> Note: the source labs use **Terraform** to create the cluster. `eksctl` was not used there, so it is listed as an optional alternative.

---

## ☁️ AWS CLI

| Command | What it does | Example |
|---------|--------------|---------|
| `aws --version` | Shows CLI version (want v2) | `aws --version` |
| `aws configure` | Saves access key, secret, region, output format | `aws configure` |
| `aws sts get-caller-identity` | Shows which account/user you are authenticated as | `aws sts get-caller-identity` |
| `aws eks update-kubeconfig` | Adds the cluster to your kubeconfig so kubectl can connect | `aws eks update-kubeconfig --name bankapp-eks --region us-west-2` |
| `aws ec2 describe-volumes` | Lists EBS volumes, can filter by tag | `aws ec2 describe-volumes --filters "Name=tag:kubernetes.io/created-by,Values=ebs.csi.aws.com" --query "Volumes[*].{ID:VolumeId,Size:Size,AZ:AvailabilityZone,State:State}" --output table --region us-west-2` |

---

## 🧰 eksctl (optional alternative, not used in labs)

| Command | What it does | Example |
|---------|--------------|---------|
| `eksctl create cluster` | Creates a cluster and node group quickly | `eksctl create cluster --name demo --region us-west-2 --nodes 3` |
| `eksctl get cluster` | Lists clusters | `eksctl get cluster --region us-west-2` |
| `eksctl delete cluster` | Deletes a cluster | `eksctl delete cluster --name demo --region us-west-2` |

---

## 🏗️ Terraform

| Command | What it does | Example |
|---------|--------------|---------|
| `terraform --version` | Shows installed version | `terraform --version` |
| `terraform init` | Downloads providers and modules | `terraform init` |
| `terraform plan` | Previews changes, creates nothing | `terraform plan` |
| `terraform apply` | Creates or updates infrastructure (EKS ~15-20 min) | `terraform apply` |
| `terraform output` | Prints output values (kubeconfig command, ArgoCD tips) | `terraform output` |
| `terraform destroy` | Deletes everything Terraform created (~10-15 min) | `terraform destroy` |

---

## ☸️ kubectl: Connection and Cluster

| Command | What it does | Example |
|---------|--------------|---------|
| `kubectl version --client` | Shows client version | `kubectl version --client` |
| `kubectl config current-context` | Shows which cluster you are pointed at | `kubectl config current-context` |
| `kubectl cluster-info` | Shows API server and DNS addresses | `kubectl cluster-info` |
| `kubectl get nodes` | Lists nodes and status | `kubectl get nodes -o wide` |
| `kubectl top nodes` | Node CPU/memory use (needs metrics-server) | `kubectl top nodes` |
| `kubectl top pods` | Pod CPU/memory use | `kubectl top pods -n bankapp` |

## ☸️ kubectl: Workloads

| Command | What it does | Example |
|---------|--------------|---------|
| `kubectl apply -f` | Creates or updates resources from a file | `kubectl apply -f k8s/namespace.yml` |
| `kubectl delete -f` | Deletes resources defined in a file | `kubectl delete -f k8s/hpa.yml` |
| `kubectl get pods` | Lists pods (`-n` namespace, `-w` watch, `-l` label filter) | `kubectl get pods -n bankapp -w` |
| `kubectl get all` | Lists common resources in a namespace | `kubectl get all -n bankapp` |
| `kubectl get daemonsets` | Lists DaemonSets (one pod per node) | `kubectl get daemonsets -n kube-system` |
| `kubectl get svc` | Lists services | `kubectl get svc -n argocd` |
| `kubectl get hpa` | Shows autoscaler state | `kubectl get hpa -n bankapp` |
| `kubectl get secret -o jsonpath` | Extracts one field from a secret | `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" \| base64 -d` |
| `kubectl wait` | Blocks until a condition is true | `kubectl wait --for=condition=ready pod -l app=mysql -n bankapp --timeout=120s` |
| `kubectl exec` | Runs a command inside a pod | `kubectl exec -n bankapp deploy/ollama -- ollama list` |
| `kubectl port-forward` | Forwards a local port to a service | `kubectl port-forward svc/bankapp-service -n bankapp 8080:8080` |
| `kubectl delete pod` | Deletes pods (Deployment recreates them) | `kubectl delete pod -n bankapp -l app=mysql` |
| `kubectl delete namespace` | Deletes a namespace and its contents | `kubectl delete namespace monitoring envoy-gateway-system cert-manager` |

## ☸️ kubectl: Networking and Storage

| Command | What it does | Example |
|---------|--------------|---------|
| `kubectl get gatewayclass` | Lists GatewayClasses | `kubectl get gatewayclass` |
| `kubectl get gateway` | Shows Gateways and their load balancer address | `kubectl get gateway -n bankapp -w` |
| `kubectl get gateway -o jsonpath` | Extracts the NLB address | `kubectl get gateway bankapp-gateway -n bankapp -o jsonpath='{.status.addresses[0].value}'` |
| `kubectl get crd` | Checks whether a CRD exists | `kubectl get crd gateways.gateway.networking.k8s.io` |
| `kubectl get storageclass` | Shows storage classes | `kubectl get storageclass gp3` |
| `kubectl get pvc` | Shows storage claims | `kubectl get pvc -n bankapp` |
| `kubectl get pv` | Shows actual volumes | `kubectl get pv` |

---

## ⛵ Helm

| Command | What it does | Example |
|---------|--------------|---------|
| `helm version` | Shows Helm version | `helm version` |
| `helm repo add` | Registers a chart repository | `helm repo add jetstack https://charts.jetstack.io` |
| `helm repo update` | Refreshes chart lists | `helm repo update` |
| `helm install` | Installs a chart as a named release | `helm install cert-manager jetstack/cert-manager -n cert-manager --create-namespace --set crds.enabled=true --wait` |
| `helm install` (OCI) | Installs from a container registry | `helm install envoy-gateway oci://docker.io/envoyproxy/gateway-helm --version v1.4.0 -n envoy-gateway-system --create-namespace --wait` |
| `helm install` (monitoring) | Installs Prometheus + Grafana stack | `helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace --set grafana.adminPassword=admin123 --wait --timeout 600s` |
| `helm uninstall` | Removes a release | `helm uninstall monitoring -n monitoring` |

Common flags: `-n` namespace, `--create-namespace`, `--set key=value`, `--wait`, `--timeout`, `--version`.

---

## 🧪 Validation and Misc

| Command | What it does | Example |
|---------|--------------|---------|
| `curl -s URL` | Quiet HTTP request | `curl -s http://$APP_URL/actuator/health` |
| `curl -w "%{http_code}"` | Prints only the status code | `curl -s -o /dev/null -w "%{http_code}" http://$APP_URL` |
| `mysql -e` (via exec) | Runs SQL in the MySQL pod | `kubectl exec -n bankapp deploy/mysql -- mysql -uroot -pTest@123 -e "SHOW DATABASES;"` |
| `mysqladmin ping` | Checks MySQL is alive | `kubectl exec -n bankapp deploy/mysql -- mysqladmin ping -h localhost -uroot -pTest@123` |
| `whoami` (via exec) | Confirms the pod runs as non-root | `kubectl exec -n bankapp deploy/bankapp -- whoami` |
| `export VAR=$(...)` | Saves command output in a variable | `export APP_URL=$(kubectl get gateway bankapp-gateway -n bankapp -o jsonpath='{.status.addresses[0].value}')` |
| `kubectl get svc -A \| grep LoadBalancer` | Finds leftover load balancers before teardown | `kubectl get svc -A \| grep LoadBalancer` |

---

## 📊 PromQL

| Query | What it shows |
|-------|---------------|
| `jvm_memory_used_bytes{namespace="bankapp"}` | JVM memory in use |
| `rate(http_server_requests_seconds_count{namespace="bankapp"}[5m])` | Requests per second |
| `histogram_quantile(0.95, rate(http_server_requests_seconds_bucket{namespace="bankapp"}[5m]))` | 95th percentile latency |

---

## 🔑 Kubernetes Port-Forward Cheats

| Target | Command |
|--------|---------|
| App | `kubectl port-forward svc/bankapp-service -n bankapp 8080:8080` |
| Grafana | `kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80` |
| Prometheus | `kubectl port-forward svc/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090` |
