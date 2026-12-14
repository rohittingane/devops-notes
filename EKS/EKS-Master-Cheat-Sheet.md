# ☸️ Amazon EKS Master Cheat Sheet (Beginner Friendly)

> Covers: EKS basics, Terraform cluster setup, networking, Gateway API, TLS, EBS storage, monitoring, production deployment and teardown.
> Running example: **AI-BankApp** (Spring Boot app + MySQL + Ollama AI chatbot).

---

## 📑 Table of Contents
1. [EKS Basics](#-1-eks-basics)
2. [EKS Components](#-2-eks-components)
3. [EKS Add-ons](#-3-eks-add-ons)
4. [Terraform Layout for EKS](#-4-terraform-layout-for-eks)
5. [Provision and Connect](#-5-provision-and-connect)
6. [Deploying the App Manually](#-6-deploying-the-app-manually)
7. [Gateway API vs Ingress](#-7-gateway-api-vs-ingress)
8. [Envoy Gateway and Gateway Resources](#-8-envoy-gateway-and-gateway-resources)
9. [TLS with cert-manager](#-9-tls-with-cert-manager)
10. [Storage: EBS CSI](#-10-storage-ebs-csi)
11. [Autoscaling and Capacity](#-11-autoscaling-and-capacity)
12. [Monitoring](#-12-monitoring-prometheus--grafana)
13. [Production Deployment Flow](#-13-production-deployment-flow)
14. [Validation Checklist](#-14-validation-checklist)
15. [Costs](#-15-costs)
16. [Teardown](#-16-teardown)
17. [Troubleshooting and Gotchas](#-17-troubleshooting-and-gotchas)
18. [Glossary](#-18-glossary)

---

## 📘 1. EKS Basics

**EKS = Elastic Kubernetes Service.** It is Kubernetes run for you by AWS.

| Word | Meaning |
|------|---------|
| Elastic | Capacity can grow and shrink |
| Kubernetes (K8s) | Software that runs and manages containers across many machines |
| Managed | AWS operates the hard parts for you |

### Control plane vs data plane

| Part | Who runs it | What is inside |
|------|-------------|----------------|
| **Control plane** (the brain) | AWS | API server, etcd (database of cluster state), scheduler, controller manager |
| **Data plane** (the muscle) | You (or AWS if Fargate) | Worker nodes (EC2) where your pods run |

AWS takes care of control plane patching, upgrades and spreading across multiple Availability Zones (AZs) so it stays available.

### Why EKS instead of local Kind?
Kind is great for learning, but a real app needs: a managed control plane, auto-scaling nodes, durable disks (EBS), and IAM integration.

---

## 📘 2. EKS Components

```
 Internet
    |
 [Load Balancer in PUBLIC subnet]
    |
 [Worker nodes in PRIVATE subnets]  <--- NAT Gateway for outbound internet
    |
 [Pods]
    ^
    | (talks via ENIs in INTRA subnets)
 [EKS Control Plane - AWS owned]
```

| Component | Explanation |
|-----------|-------------|
| **Control plane** | AWS-owned; you reach it through an API endpoint URL |
| **Managed node group** | EC2 instances AWS creates, scales and updates for you (used in this project) |
| **Self-managed nodes** | EC2 you fully control and patch yourself |
| **Fargate profile** | Serverless pods; no nodes to look after |
| **VPC** | Your private network in AWS where EKS lives |
| **IAM** | Controls who can use the cluster and what pods may call in AWS |
| **IRSA** | IAM Roles for Service Accounts: gives one pod an IAM role instead of the whole node |

### Subnet types used

| Subnet | CIDRs | Used for | Special tag |
|--------|-------|----------|-------------|
| Public | 10.0.1-3.0/24 | Internet-facing load balancers | `kubernetes.io/role/elb` |
| Private | 10.0.4-6.0/24 | Worker nodes | `kubernetes.io/role/internal-elb` |
| Intra | 10.0.7-9.0/24 | Control plane network interfaces (no internet) | none |

The tags tell Kubernetes which subnets it may place load balancers in.

---

## 📘 3. EKS Add-ons

Add-ons are system software AWS installs and keeps updated for the cluster.

| Add-on | What it does |
|--------|--------------|
| `coredns` | DNS inside the cluster (service names resolve to IPs) |
| `kube-proxy` | Network rules so Services reach pods |
| `vpc-cni` | Gives every pod a real VPC IP address |
| `eks-pod-identity-agent` | Lets pods get their own IAM role |
| `aws-ebs-csi-driver` | Lets pods use EBS disks (MySQL, Ollama) |
| `metrics-server` | Powers `kubectl top` and the HPA |

> 💡 Because of vpc-cni, a `t3.medium` can hold about 17 pods; the limit comes from how many network interfaces and IPs an instance type allows.

---

## 📘 4. Terraform Layout for EKS

**Terraform** = write infrastructure as code, then create it with a command.

| File | Purpose |
|------|---------|
| `provider.tf` | Configures AWS and Helm providers and local values |
| `variables.tf` | Declares inputs |
| `terraform.tfvars` | Gives the inputs their values |
| `vpc.tf` | VPC, 3 AZs, 9 subnets, NAT gateway, internet gateway (uses `terraform-aws-modules/vpc/aws`) |
| `eks.tf` | Cluster, managed node group, add-ons, IRSA for EBS CSI (uses `terraform-aws-modules/eks/aws` ~> 21.0) |
| `argocd.tf` | Installs ArgoCD with Helm, exposed as a LoadBalancer |
| `outputs.tf` | Prints handy commands (kubeconfig, ArgoCD password) |

### Default values

```hcl
aws_region         = "us-west-2"
cluster_name       = "bankapp-eks"
cluster_version    = "1.35"
node_instance_type = "t3.medium"   # 2 vCPU, 4 GB RAM
node_desired_count = 3
node_max_count     = 5
```

Other facts: nodes use Amazon Linux 2023 (AL2023); the API endpoint is both public and private; ArgoCD waits until the cluster exists.

---

## 📘 5. Provision and Connect

### Prerequisites
```bash
terraform --version     # 1.0 or newer
aws --version           # AWS CLI v2
kubectl version --client
helm version
```

### Credentials
```bash
aws configure                  # key id, secret, region, output format
aws sts get-caller-identity    # confirms who you are logged in as
```

### Create the cluster
```bash
git clone -b feat/gitops https://github.com/TrainWithShubham/AI-BankApp-DevOps.git
cd AI-BankApp-DevOps/terraform
terraform init      # downloads providers and modules
terraform plan      # preview, creates nothing
terraform apply     # builds it (15-20 min)
terraform output    # shows helper outputs
```

What gets created: VPC + 9 subnets + NAT + IGW, EKS cluster, 1 node group (3x t3.medium), 6 add-ons, IAM roles, ArgoCD.

> 💡 If apply fails halfway, run it again. Terraform is idempotent and continues.

### Connect kubectl
```bash
aws eks update-kubeconfig --name bankapp-eks --region us-west-2
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide          # expect 3 Ready nodes in 3 AZs
```

### Explore
```bash
kubectl get pods -n kube-system
kubectl get daemonsets -n kube-system
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-ebs-csi-driver
kubectl top nodes
```

### ArgoCD access
```bash
kubectl get pods -n argocd
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
kubectl get svc -n argocd argocd-server -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```
Log in as `admin` with the printed password.

**Word by word on the password command:**
- `-n argocd` use the argocd namespace
- `get secret argocd-initial-admin-secret` fetch that secret
- `-o jsonpath="{.data.password}"` print only the password field
- `| base64 -d` secrets are stored base64 encoded, so decode it

---

## 📘 6. Deploying the App Manually

Apply in this order so dependencies exist first:

```bash
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/pv.yml
kubectl apply -f k8s/pvc.yml
kubectl apply -f k8s/configmap.yml
kubectl apply -f k8s/secrets.yml
kubectl apply -f k8s/mysql-deployment.yml
kubectl apply -f k8s/service.yml
kubectl apply -f k8s/ollama-deployment.yml
kubectl apply -f k8s/bankapp-deployment.yml
kubectl apply -f k8s/hpa.yml
kubectl get pods -n bankapp -w
```

### Startup order
1. MySQL healthy (15-30 s)
2. Ollama pulls the TinyLlama model (2-5 min)
3. BankApp **init containers** wait for both, then the app starts (30-60 s)

### Quick access without a load balancer
```bash
kubectl port-forward svc/bankapp-service -n bankapp 8080:8080
# open http://localhost:8080
```

| Term | Meaning |
|------|---------|
| Init container | A helper that must finish before the main container starts (used to wait for dependencies) |
| PostStart hook | A command run right after a container starts (Ollama uses it to pull the model) |
| ConfigMap | Non-secret settings |
| Secret | Passwords and keys |

---

## 📘 7. Gateway API vs Ingress

**Ingress** is the older way to send outside HTTP traffic into the cluster. **Gateway API** is the newer, more powerful replacement (GA since Kubernetes 1.26).

| Feature | Ingress | Gateway API |
|---------|---------|-------------|
| Maturity | Stable but limited | GA, the future standard |
| Traffic splitting | Not supported | Built in (weighted backends) |
| Header matching | Via annotations | Native HTTPRoute rules |
| Role separation | One resource | GatewayClass (infra team) -> Gateway (ops) -> HTTPRoute (developers) |
| TLS | Annotations | Native in Gateway listeners |
| Session affinity | Not standard | Implementation policy (BackendTrafficPolicy in Envoy) |

---

## 📘 8. Envoy Gateway and Gateway Resources

**Envoy Gateway** is one implementation of Gateway API. When you create a Gateway it automatically builds an **AWS Network Load Balancer (NLB)**.

### Traffic path
```
Internet
   |
AWS NLB  (created by Envoy Gateway)
   |
Gateway: bankapp-gateway  (listener HTTP 80, listener HTTPS 443)
   |
HTTPRoute: bankapp-route
   |
Service: bankapp-service:8080
   |
Pods: bankapp x2-4  (cookie session affinity)
```

### Install
```bash
helm install envoy-gateway oci://docker.io/envoyproxy/gateway-helm \
  --version v1.4.0 -n envoy-gateway-system --create-namespace --wait

kubectl get pods -n envoy-gateway-system
kubectl get gatewayclass

# Gateway API CRDs if missing
kubectl get crd gateways.gateway.networking.k8s.io 2>/dev/null || \
  kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.1/standard-install.yaml
```

Helm flags: `oci://...` chart stored in a container registry; `--version` pin the chart; `-n` namespace; `--create-namespace` make it if missing; `--wait` block until ready.

### The four resources

| Resource | Role | Key idea |
|----------|------|----------|
| **GatewayClass** | Says which controller handles Gateways | `controllerName: gateway.envoyproxy.io/gatewayclass-controller` |
| **Gateway** | The actual entry point with listeners | Ports 80 (HTTP) and 443 (HTTPS, `tls.mode: Terminate`, cert from Secret `bankapp-tls`) |
| **HTTPRoute** | Rules that map paths to Services | `PathPrefix /` -> `bankapp-service:8080` |
| **BackendTrafficPolicy** | Envoy-specific traffic behavior | Cookie-based consistent hash for stickiness |

```yaml
# Session stickiness
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: BackendTrafficPolicy
metadata:
  name: bankapp-session
  namespace: bankapp
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      name: bankapp-route
  loadBalancer:
    type: ConsistentHash
    consistentHash:
      type: Cookie
      cookie:
        name: BANKAPP_AFFINITY
        ttl: 3600s
```

> 💡 **Why sticky sessions?** The app uses Spring Security form login that keeps the session on one pod. If requests bounce between pods, the user appears logged out. The cookie pins a user to one pod.

### Apply and test
```bash
kubectl apply -f k8s/gateway.yml
kubectl get gateway -n bankapp -w
export GATEWAY_IP=$(kubectl get gateway bankapp-gateway -n bankapp -o jsonpath='{.status.addresses[0].value}')
curl http://$GATEWAY_IP
```

---

## 📘 9. TLS with cert-manager

**cert-manager** asks Let's Encrypt for HTTPS certificates and renews them automatically.

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  -n cert-manager --create-namespace --set crds.enabled=true --wait
kubectl get pods -n cert-manager
```

A **ClusterIssuer** (cluster-wide certificate source) named `letsencrypt-prod` uses the ACME protocol with an `http01` solver that works through the Gateway.

### How certificate issuing works
1. cert-manager requests a certificate from Let's Encrypt
2. Let's Encrypt sends an HTTP-01 challenge
3. cert-manager creates a temporary HTTPRoute that answers it
4. Let's Encrypt verifies and issues the certificate
5. cert-manager saves it in Secret `bankapp-tls`
6. The Gateway uses that Secret to terminate HTTPS

### Hostname trick
You need a name, not just an IP. **nip.io** is wildcard DNS: `1.2.3.4.nip.io` resolves to `1.2.3.4`.
```bash
export HOSTNAME="${GATEWAY_IP}.nip.io"
```
Note: the NLB may give a hostname instead of an IP; nip.io needs an IP. For learning you can skip TLS and use HTTP.

---

## 📘 10. Storage: EBS CSI

### Flow
```
StorageClass (gp3) -> PVC (request) -> PV (volume object) -> EBS Volume (real disk) -> Pod
```

| Term | Meaning |
|------|---------|
| **EBS** | AWS block disk attached to one EC2 instance |
| **CSI** | Container Storage Interface, the plug-in standard for storage drivers |
| **StorageClass** | A recipe: what type of disk to make |
| **PVC** | PersistentVolumeClaim, a pod's request for storage |
| **PV** | PersistentVolume, the actual volume Kubernetes tracks |
| **gp3** | Newer SSD type, 3000 IOPS baseline, cheaper than gp2 |

### Important settings

| Setting | Why it matters |
|---------|----------------|
| `WaitForFirstConsumer` | Delay creating the disk until the pod is scheduled, so it lands in the same AZ |
| `ReadWriteOnce` | Mounted by one node at a time |
| `allowVolumeExpansion: true` | Grow disks later without rebuilding |
| `Recreate` strategy | Old pod must stop before the new one starts, since EBS cannot attach to two nodes |

> ⚠️ EBS disks are locked to one AZ; a disk cannot follow a pod into another AZ.

### Sizes in this project
MySQL 5Gi, Ollama 10Gi (15Gi total).

### Inspect
```bash
kubectl get storageclass gp3
kubectl get pvc -n bankapp
kubectl get pv
aws ec2 describe-volumes \
  --filters "Name=tag:kubernetes.io/created-by,Values=ebs.csi.aws.com" \
  --query "Volumes[*].{ID:VolumeId,Size:Size,AZ:AvailabilityZone,State:State}" \
  --output table --region us-west-2
```

### Prove persistence
```bash
kubectl exec -n bankapp deploy/mysql -- mysql -uroot -pTest@123 -e "SHOW DATABASES;"
kubectl delete pod -n bankapp -l app=mysql
kubectl get pods -n bankapp -l app=mysql -w
kubectl exec -n bankapp deploy/mysql -- mysql -uroot -pTest@123 -e "SHOW DATABASES;"   # data still there
```
The disk outlives the pod, so data survives.

---

## 📘 11. Autoscaling and Capacity

**HPA (Horizontal Pod Autoscaler)** adds or removes pods based on CPU. BankApp scales between **2 and 4** pods. It needs `metrics-server`.

```bash
kubectl get hpa -n bankapp
kubectl top nodes
kubectl top pods -n bankapp
```

### Resource budget (3x t3.medium)

| Component | CPU request | Memory request | Count |
|-----------|-------------|----------------|-------|
| BankApp | 250m | 256Mi | 2-4 pods |
| MySQL | 250m | 256Mi | 1 |
| Ollama | 900m | 2Gi | 1 |
| Init containers | 50m | 32Mi | temporary |
| System pods | ~500m | ~500Mi | per node |
| **Cluster total** | **6000m** | **12Gi** | 3 nodes |

`250m` means 0.25 of a CPU core. Ollama is the heaviest, so watch it when scaling.

---

## 📘 12. Monitoring (Prometheus + Grafana)

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  --set grafana.adminPassword=admin123 \
  --set prometheus.prometheusSpec.retention=3d \
  --set prometheus.prometheusSpec.resources.requests.memory=256Mi \
  --set prometheus.prometheusSpec.resources.requests.cpu=100m \
  --wait --timeout 600s
```

> ⚠️ `admin123` is for the lab only; use a real secret in production.

### Access
```bash
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
kubectl port-forward svc/monitoring-kube-prometheus-prometheus -n monitoring 9090:9090
```

### ServiceMonitor
A **ServiceMonitor** tells Prometheus what to scrape. The app exposes metrics at `/actuator/prometheus` (Spring Boot Actuator + Micrometer).

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: bankapp-monitor
  namespace: monitoring
  labels:
    release: monitoring      # must match the Helm release so Prometheus picks it up
spec:
  namespaceSelector:
    matchNames: [bankapp]
  selector:
    matchLabels:
      app: bankapp
  endpoints:
    - port: "8080"
      path: /actuator/prometheus
      interval: 15s
```

### PromQL queries
```promql
jvm_memory_used_bytes{namespace="bankapp"}
rate(http_server_requests_seconds_count{namespace="bankapp"}[5m])
histogram_quantile(0.95, rate(http_server_requests_seconds_bucket{namespace="bankapp"}[5m]))
```
Meaning: JVM memory in use; requests per second over 5 minutes; 95th percentile latency.

Useful Grafana dashboards: *Compute Resources / Namespace (Pods)*, *Compute Resources / Pod*, *Node Exporter / Nodes*.

---

## 📘 13. Production Deployment Flow

```bash
# 1. Namespace + storage
kubectl apply -f k8s/namespace.yml -f k8s/pv.yml -f k8s/pvc.yml
# 2. Config
kubectl apply -f k8s/configmap.yml -f k8s/secrets.yml
# 3. Database + AI
kubectl apply -f k8s/mysql-deployment.yml -f k8s/service.yml -f k8s/ollama-deployment.yml
# 4. Wait for dependencies
kubectl wait --for=condition=ready pod -l app=mysql  -n bankapp --timeout=120s
kubectl wait --for=condition=ready pod -l app=ollama -n bankapp --timeout=600s
# 5. App + autoscaler
kubectl apply -f k8s/bankapp-deployment.yml -f k8s/hpa.yml
kubectl wait --for=condition=ready pod -l app=bankapp -n bankapp --timeout=300s
# 6. Routing
kubectl apply -f k8s/gateway.yml
export APP_URL=$(kubectl get gateway bankapp-gateway -n bankapp -o jsonpath='{.status.addresses[0].value}')
curl -s http://$APP_URL/actuator/health
```

Expected: MySQL 1 pod + 5Gi PVC, Ollama 1 pod + 10Gi PVC, BankApp 2-4 pods, 3 ClusterIP services.

### Full architecture
```
Internet -> NLB -> Gateway -> HTTPRoute -> Service -> BankApp pods -> MySQL (EBS 5Gi)
                                                              \-> Ollama (EBS 10Gi)
All inside: VPC (3 AZs) -> EKS control plane + managed nodes (private subnets)
Plus: ArgoCD, cert-manager, Prometheus/Grafana
```

### What a real production setup would add
Route 53 + ExternalDNS, Network Policies, Pod Disruption Budgets, External Secrets Operator (AWS Secrets Manager), automated DB backups to S3, log aggregation (Loki), separate dev and prod clusters.

---

## 📘 14. Validation Checklist

| Layer | Check | Command |
|-------|-------|---------|
| App | Pods ready | `kubectl get pods -n bankapp` |
| App | Health OK | `curl -s http://$APP_URL/actuator/health` |
| App | HPA active | `kubectl get hpa -n bankapp` |
| App | Metrics endpoint | `curl -s http://$APP_URL/actuator/prometheus \| head -10` |
| Data | MySQL alive | `kubectl exec -n bankapp deploy/mysql -- mysqladmin ping -h localhost -uroot -pTest@123` |
| Data | PVCs bound | `kubectl get pvc -n bankapp` |
| Data | Model loaded | `kubectl exec -n bankapp deploy/ollama -- ollama list` |
| Infra | Nodes healthy | `kubectl get nodes` / `kubectl top nodes` |
| Infra | Gateway serving | `kubectl get gateway -n bankapp` |
| Infra | Monitoring up | `kubectl get pods -n monitoring` |
| Security | Non-root user | `kubectl exec -n bankapp deploy/bankapp -- whoami` |
| Security | Secret present, not in plain env | `kubectl get secret bankapp-secret -n bankapp -o yaml` |

---

## 📘 15. Costs

| Item | Approx cost |
|------|-------------|
| EKS control plane | $0.10/hr (~$73/mo) |
| 3x t3.medium nodes | ~$0.042/hr each (~$91/mo total) |
| NAT Gateway | ~$0.045/hr + data (~$33/mo) |
| EBS 15Gi | ~$1.50/mo |
| LoadBalancer (ArgoCD) | ~$0.025/hr (~$18/mo) |
| **Total** | **~$220/mo (~$7/day)** |

A 3-day lab costs roughly $15-25.

> 💡 **Why is NAT Gateway pricey?** It bills every hour it exists whether or not it is used, plus a charge per GB processed. Many people forget it.

**Rule: never leave the cluster running when idle.**

---

## 📘 16. Teardown

Order matters: remove Kubernetes-created cloud resources first (load balancers, EBS), then Terraform.

```bash
helm uninstall monitoring -n monitoring
kubectl delete -f k8s/gateway.yml            # releases the NLB
kubectl delete -f k8s/hpa.yml
kubectl delete -f k8s/bankapp-deployment.yml
kubectl delete -f k8s/ollama-deployment.yml
kubectl delete -f k8s/mysql-deployment.yml
kubectl delete -f k8s/service.yml
kubectl delete -f k8s/secrets.yml
kubectl delete -f k8s/configmap.yml
kubectl delete -f k8s/pvc.yml
kubectl delete -f k8s/pv.yml
kubectl delete -f k8s/namespace.yml
helm uninstall envoy-gateway -n envoy-gateway-system
helm uninstall cert-manager -n cert-manager
kubectl delete namespace monitoring envoy-gateway-system cert-manager

kubectl get svc -A | grep LoadBalancer      # none should remain
kubectl get pvc -A                          # none should remain

cd terraform && terraform destroy           # 10-15 min
```

Then verify in the console: no EKS clusters, EC2 instances, load balancers, EBS volumes, the `bankapp-eks` VPC, or CloudFormation stacks. Check the Billing dashboard.

---

## 📘 17. Troubleshooting and Gotchas

| Problem | Fix |
|---------|-----|
| kubectl cannot connect after apply | Re-run `aws eks update-kubeconfig ...` |
| `terraform apply` failed midway | Run it again, it resumes |
| `terraform destroy` fails | Delete orphan load balancers or EBS volumes by hand, retry |
| Pod stuck Pending with a volume | Volume AZ differs from node AZ; use `WaitForFirstConsumer` |
| Users get logged out randomly | Add session affinity (cookie) |
| Ollama pod unschedulable | Needs ~2-2.5Gi RAM; check node capacity |
| cert-manager not working with Gateway | Install with `crds.enabled=true` and the Gateway API feature enabled |
| ServiceMonitor ignored | Label `release: monitoring` must match the Helm release |
| Surprise bill | Forgotten NAT, LoadBalancer, or EBS volumes |

---

## 📘 18. Glossary

| Term | Plain meaning |
|------|---------------|
| AZ | One data center group inside an AWS region |
| NLB | AWS Network Load Balancer (layer 4) |
| ENI | Virtual network card |
| CNI | Container Network Interface plug-in |
| CRD | Custom Resource Definition; adds new object types to Kubernetes |
| Helm | Package manager for Kubernetes |
| ArgoCD | GitOps tool that syncs the cluster with a Git repo |
| ClusterIP | Service reachable only inside the cluster |
| Namespace | Logical folder that groups resources |
| TLS termination | Gateway decrypts HTTPS, then forwards plain traffic inside |
| Idempotent | Running again gives the same result without duplicates |
