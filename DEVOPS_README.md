# Complete DevOps & AWS Hosting Guide (From Scratch)

This guide walks through hosting the **Al-Letter (`templatz`)** Next.js + Gemini AI application from scratch using **GitHub, Jenkins, Docker/DockerHub, Terraform, AWS (VPC, EKS, ELB, Route 53, IAM), Kubernetes, NGINX Ingress, Cert-Manager, ExternalDNS, Prometheus, and Grafana**.

---

## Architecture & How All Tools Connect

### 1. CI/CD Deployment Flow
```text
Developer (git push)
   │
   ▼
GitHub (main branch)
   │  (cloned by Jenkins)
   ▼
Jenkins (Linux or Windows Service)
   ├─► npm install & npm run build
   ├─► docker build (Dockerfile + .dockerignore)
   ├─► DockerHub (push <user>/templatz:<BUILD_NUMBER> & :latest)  [cred: dockerhub]
   └─► kubectl apply & rollout  [creds: kubeconfig + AWScredentials]
          │
          ▼
AWS EKS Cluster (al-letter-cluster, us-east-1)
   └─► EC2 Worker Nodes pull image from DockerHub via VPC NAT Gateway
```

### 2. Live User Traffic Flow
```text
User Browser (https://arun.run.place)
   │
   ▼
AWS Route 53 Public Hosted Zone (synced automatically by ExternalDNS)
   │
   ▼
AWS Load Balancer (provisioned by ingress-nginx LoadBalancer Service)
   │
   ▼
NGINX Ingress Controller (namespace: ingress-nginx, TLS from secret: templatz-tls)
   │
   ▼
Kubernetes Service: templatz-service (ClusterIP port 80 -> 3000)
   │
   ▼
Next.js Pods: templatz (2 replicas in namespace: templatz-prod)
   │  (reads NEXT_GEN_AI_API_KEY from Kubernetes Secret: templatz-secrets)
   ▼
Google Gemini API (gemini-2.5-flash)
```

---

## Prerequisites

Install and verify these tools on your local machine (and on the Jenkins agent):

1. **Git** (`git --version`)
2. **Node.js 20+ & npm** (`node -v`, `npm -v`)
3. **Docker** (`docker version`) + a **DockerHub** account
4. **AWS CLI v2** (`aws --version`)
5. **Terraform >= 1.0** (`terraform -version`)
6. **kubectl** (`kubectl version --client`)
7. **Jenkins** with the **Kubernetes CLI** plugin installed
8. **AWS Route 53 Public Hosted Zone** for your domain (with your domain registrar's NS records pointing to AWS Route 53)
9. **Google Gemini API Key** (`NEXT_GEN_AI_API_KEY` from Google AI Studio)

---

## Step 1: Prepare the Repository & Configuration

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Arunjadhav0101/Al-Letter.git
   cd Al-Letter
   ```

2. **Check/update your values in the repo** (if using your own GitHub repo, DockerHub username, or domain):
   - `terraform/variables.tf`: Update `aws_region` (default `us-east-1`), `cluster_name` (default `al-letter-cluster`), and `domain_name` (default `arun.run.place`).
   - `k8s/ingress.yaml`: Update `email` under `ClusterIssuer` (`letsencrypt-prod`) and update the domain host (`arun.run.place`) under annotations, `tls.hosts`, and `rules.host`. Keep `spec.ingressClassName: nginx`.
   - `k8s/deployment.yaml`: Update `image` (default `arunjadhav16/templatz:latest`) and keep `envFrom.secretRef.name: templatz-secrets` so pods receive `NEXT_GEN_AI_API_KEY`.
   - `Jenkinsfile`: Update `IMAGE_NAME` and the Git repository URL in `Clone Repository`.
   - Ensure `.dockerignore` exists so `node_modules`, `.next`, `.git`, `.env`, and `terraform/` are excluded from Docker build contexts.
   - Never commit `.env`, `terraform/.terraform/`, `terraform/*.tfstate*`, or kubeconfig files (`config`) to Git.

---

## Step 2: Configure AWS CLI & Verify Route 53

1. **Configure AWS credentials** (IAM user/role with permissions for VPC, EC2, EKS, IAM, and Route 53):
   ```bash
   aws configure
   # Region: us-east-1
   aws sts get-caller-identity
   ```

2. **Verify your Route 53 Public Hosted Zone exists** in the same AWS account:
   ```bash
   aws route53 list-hosted-zones
   ```
   Confirm your domain (e.g., `arun.run.place.`) is listed with `"PrivateZone": false`.

---

## Step 3: Build & Push Initial Docker Image

Test the Docker build locally and push to DockerHub:

```bash
docker login
docker build -t arunjadhav16/templatz:latest .
docker push arunjadhav16/templatz:latest
```
*(Replace `arunjadhav16/templatz` with your DockerHub repository if using your own.)*

---

## Step 4: Provision AWS Infrastructure with Terraform

The `terraform/` directory provisions:
- **VPC** (`10.0.0.0/16`, 3 public + 3 private subnets, 1 NAT Gateway) — `terraform/vpc.tf`
- **EKS Cluster** (`al-letter-cluster`, Kubernetes `1.32`, 2× `t3.medium` nodes) — `terraform/eks.tf`
- **NGINX Ingress Controller**, **Cert-Manager**, and **ExternalDNS** (with `AmazonRoute53FullAccess` attached to the node role) — `terraform/ingress-dns.tf`
- **Prometheus & Grafana** (`kube-prometheus-stack` in namespace `monitoring`) — `terraform/monitoring.tf`

Run:
```bash
cd terraform
terraform init
terraform plan
terraform apply -auto-approve
```

- Provisioning takes **15–20 minutes**.
- *Tip:* If a Helm release fails on the first run while the EKS API is still stabilizing, run `terraform apply -auto-approve` a second time.

Return to the repo root when finished:
```bash
cd ..
```

---

## Step 5: Connect `kubectl` & Create the App Secret

1. **Generate/update your local kubeconfig:**
   ```bash
   aws eks update-kubeconfig --region us-east-1 --name al-letter-cluster
   ```

2. **Verify cluster nodes and infrastructure pods:**
   ```bash
   kubectl get nodes
   kubectl get pods -A
   ```
   Confirm nodes are `Ready` and pods in `ingress-nginx`, `cert-manager`, `kube-system` (`external-dns`), and `monitoring` are `Running`.

3. **Create the namespace and Gemini API key secret:**
   ```bash
   kubectl apply -f k8s/namespace.yaml
   kubectl create secret generic templatz-secrets \
     --from-literal=NEXT_GEN_AI_API_KEY="YOUR_GEMINI_API_KEY" \
     -n templatz-prod
   kubectl get secrets -n templatz-prod
   ```
   *(On Windows PowerShell, put the entire command on one line or use `` ` `` instead of `\` for line continuation.)*

---

## Step 6: Configure Jenkins CI/CD Pipeline

The `Jenkinsfile` supports both **Linux (`sh`)** and **Windows (`bat`/`powershell`)** Jenkins agents automatically using `isUnix()`.

### 1. Ensure Required Tools Exist on the Jenkins Machine
The Jenkins agent needs `git`, `node` (v20+), `npm`, `docker`, `kubectl`, and `aws` CLI v2 on the system `PATH`.

### 2. Install Jenkins Plugin
1. Go to **Manage Jenkins → Plugins → Available plugins**.
2. Install **Kubernetes CLI**.

### 3. Add the 3 Jenkins Credentials
Go to **Manage Jenkins → Credentials → System → Global credentials → Add Credentials** and create:

1. **DockerHub (`dockerhub`)**
   - **Kind:** `Username with password`
   - **Username:** your DockerHub username (e.g., `arunjadhav16`)
   - **Password:** your DockerHub password or Access Token
   - **ID:** `dockerhub`

2. **Kubernetes Config (`kubeconfig`)**
   - **Kind:** `Secret file`
   - **File:** upload your updated `~/.kube/config` (on Windows: `C:\Users\<YourUser>\.kube\config`) generated in **Step 5**
   - **ID:** `kubeconfig`

3. **AWS IAM Credentials (`AWScredentials`)**
   *(Required because EKS `kubeconfig` runs `aws eks get-token` under the hood, and a Jenkins service running as `Local System` on Windows or an isolated agent needs AWS keys.)*
   - **Kind:** `Username with password`
   - **Username:** your AWS Access Key ID
   - **Password:** your AWS Secret Access Key
   - **ID:** `AWScredentials`

### 4. Create & Run the Pipeline Job
1. **New Item** → name it (e.g., `al-letter`) → select **Pipeline** → **OK**.
2. Under **Pipeline**:
   - **Definition:** `Pipeline script from SCM`
   - **SCM:** `Git`
   - **Repository URL:** `https://github.com/Arunjadhav0101/Al-Letter.git` (or your fork)
   - **Branch Specifier:** `*/main`
   - **Script Path:** `Jenkinsfile`
3. Click **Save**, then click **Build Now**.

*(You can also deploy manually without Jenkins using `kubectl apply -f k8s/`.)*

---

## Step 7: Verify Live Application, DNS, & SSL Certificate

1. Check all Kubernetes resources in `templatz-prod`:
   ```bash
   kubectl get pods,svc,ingress,certificate -n templatz-prod
   ```
   Wait 2–10 minutes on the first deployment for:
   - **ExternalDNS** to create the Route 53 record pointing your domain to the AWS Load Balancer.
   - **Cert-Manager** (`letsencrypt-prod`) to complete the HTTP-01 challenge and set `certificate/templatz-tls` to `READY = True`.

2. Open **`https://arun.run.place`** (or your configured domain) in your browser and test generating a letter.

3. Check application logs if needed:
   ```bash
   kubectl logs -l app=templatz -n templatz-prod
   ```

---

## Step 8: Access Monitoring (Grafana & Prometheus)

1. **Grafana** (default username `admin`, password `admin` — configurable in `terraform/monitoring.tf`):
   ```bash
   kubectl port-forward svc/kube-prometheus-stack-grafana 8080:80 -n monitoring
   ```
   Open [http://localhost:8080](http://localhost:8080).

2. **Prometheus:**
   ```bash
   kubectl port-forward svc/kube-prometheus-stack-prometheus 9090:9090 -n monitoring
   ```
   Open [http://localhost:9090](http://localhost:9090).

---

## Troubleshooting Common Issues

| Symptom | Cause | Fix |
|---|---|---|
| `WSL_E_LOCAL_SYSTEM_NOT_SUPPORTED` in Jenkins | Old `sh` step on Windows `Local System` | Ensure you pushed the updated `Jenkinsfile` (`isUnix()` uses `bat` on Windows) |
| `dial tcp: lookup ...eks.amazonaws.com: no such host` | Jenkins `kubeconfig` credential points to an old deleted cluster | Run `aws eks update-kubeconfig`, re-upload `~/.kube/config` to Jenkins credential `kubeconfig` |
| `Unable to locate credentials` in `Deploy to EKS` | `aws eks get-token` has no AWS credentials | Verify Jenkins credential `AWScredentials` exists with valid IAM keys for the cluster creator |
| Pods stuck in `CreateContainerConfigError` | Missing `templatz-secrets` in `templatz-prod` | Run `kubectl create secret generic templatz-secrets --from-literal=NEXT_GEN_AI_API_KEY=... -n templatz-prod` |
| Certificate stays `READY = False` | Route 53 NS mismatch or DNS not propagated yet | Check `kubectl describe certificate templatz-tls -n templatz-prod` and `kubectl logs -n kube-system -l app.kubernetes.io/name=external-dns` |

---

## Step 9: Cleanup (Stop AWS Charges)

Delete Kubernetes Ingress/Services first so the AWS Load Balancer is removed cleanly before Terraform destroys the VPC:

```bash
kubectl delete -f k8s/
cd terraform
terraform destroy -auto-approve
```
