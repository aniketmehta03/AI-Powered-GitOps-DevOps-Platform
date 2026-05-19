# Setup & Deployment Guide

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Local Development](#local-development)
3. [AWS Deployment](#aws-deployment)
4. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### For Local Development
- Docker Desktop (includes Docker & Docker Compose)
- Node.js 20+
- npm or yarn
- Git

### For AWS Deployment
- AWS Account with credentials configured
- AWS CLI v2
- Terraform 1.5+
- kubectl 1.28+
- Helm (optional, for package management)

### Tools Installation

#### macOS
```bash
# Homebrew
brew install docker docker-compose node terraform kubectl awscli

# Or manually download Docker Desktop from https://www.docker.com/products/docker-desktop
```

#### Linux (Ubuntu/Debian)
```bash
# Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Node.js
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Terraform
wget https://releases.hashicorp.com/terraform/1.5.0/terraform_1.5.0_linux_amd64.zip
unzip terraform_1.5.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/

# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

#### Windows
```bash
# Using Chocolatey
choco install docker-desktop nodejs terraform kubectl awscli

# Or download installers manually from official websites
```

---

## Local Development

### 1. Clone Repository
```bash
git clone <repository-url>
cd devops-ai-playbook
```

### 2. Create Environment File
```bash
cat > .env << EOF
# Database
POSTGRES_USER=postgres
POSTGRES_PASSWORD=devpassword
POSTGRES_DB=boutique

# Services
NODE_ENV=development
API_PORT=8000

# AI/Bedrock (optional for local)
AWS_REGION=us-east-1
BEDROCK_MODEL_ID=claude-3-5-sonnet-20241022
EOF
```

### 3. Start Services
```bash
# Start all services with docker-compose
docker-compose up -d

# Follow logs
docker-compose logs -f
```

### 4. Verify Services Are Running
```bash
# Run health check script
bash health-check.sh

# You should see all services as HEALTHY
```

### 5. Access Applications

| Application | URL | Purpose |
|-------------|-----|---------|
| Frontend | http://localhost:3000 | React web app |
| API Gateway | http://localhost:8000 | REST API |
| Prometheus | http://localhost:9090 | Metrics |
| Grafana | http://localhost:3001 | Dashboards |
| Kira AI Assistant | http://localhost:5000 | AI operations |

### 6. Stop Services
```bash
docker-compose down

# Remove volumes (delete data)
docker-compose down -v
```

### 7. View Service Logs
```bash
# All services
docker-compose logs

# Specific service
docker-compose logs auth
docker-compose logs product-service
docker-compose logs postgres

# Follow in real-time
docker-compose logs -f gateway
```

---

## AWS Deployment

### Phase 1: AWS Account Setup

#### 1.1 Configure AWS Credentials
```bash
aws configure
# Enter: AWS Access Key ID
# Enter: AWS Secret Access Key
# Enter: Default region (us-east-1)
# Enter: Default output (json)
```

Verify configuration:
```bash
aws sts get-caller-identity
```

#### 1.2 Create S3 Bucket for Terraform State (Production)
```bash
# For production, store Terraform state in S3
aws s3api create-bucket \
  --bucket your-company-terraform-state \
  --region us-east-1

# Enable versioning
aws s3api put-bucket-versioning \
  --bucket your-company-terraform-state \
  --versioning-configuration Status=Enabled
```

### Phase 2: Infrastructure Provisioning

#### 2.1 Review Terraform Configuration
```bash
cd infrastructure/

# Check what will be created
cat variables.tf

# Available variables:
# - cluster_name: EKS cluster name
# - region: AWS region
# - instance_type: EC2 instance type
# - desired_capacity: Number of worker nodes
```

#### 2.2 Initialize Terraform
```bash
terraform init

# Output should show Terraform initialized
# If using S3 backend, configure in main.tf first
```

#### 2.3 Plan Infrastructure Changes
```bash
terraform plan

# Review output for:
# - Number of resources to create
# - Resource names and types
# - Any warnings or errors
```

#### 2.4 Apply Terraform Configuration
```bash
terraform apply

# Review the plan output
# Type 'yes' to confirm

# This will take 15-20 minutes:
# - VPC creation
# - EKS cluster
# - EC2 worker nodes
# - RDS database
# - ECR registry
```

#### 2.5 Get Kubeconfig
```bash
# Configure kubectl to access your cluster
aws eks update-kubeconfig \
  --name boutique-app-cluster \
  --region us-east-1

# Verify kubectl access
kubectl cluster-info
kubectl get nodes
```

### Phase 3: Build and Push Docker Images

#### 3.1 Login to AWS ECR
```bash
# Get ECR login credentials
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com
```

#### 3.2 Build Docker Images
```bash
# Build frontend
docker build -t boutique-frontend:latest frontend/

# Build backend services
docker build -t boutique-auth:latest backend/services/auth/
docker build -t boutique-gateway:latest backend/services/gateway/
docker build -t boutique-product:latest backend/services/product-service/
docker build -t boutique-order:latest backend/services/order-service/
docker build -t boutique-user:latest backend/services/user-service/
```

#### 3.3 Tag for ECR
```bash
# Get your AWS account ID
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGION=us-east-1

# Tag each image
docker tag boutique-frontend:latest $ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com/boutique-frontend:latest
docker tag boutique-auth:latest $ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com/boutique-auth:latest
# ... repeat for other services
```

#### 3.4 Push to ECR
```bash
# Push to ECR
docker push $ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com/boutique-frontend:latest
docker push $ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com/boutique-auth:latest
# ... repeat for other services

# Verify images in ECR
aws ecr describe-repositories
```

### Phase 4: Deploy to Kubernetes

#### 4.1 Update Kubernetes Manifests
Edit manifest files with your ECR image URLs:
```bash
# Update backend/service.yml
# Replace <ACCOUNT_ID> with your AWS account ID
sed -i 's/<ACCOUNT_ID>/123456789012/g' kubernetes/backend/deployment.yml

# Update frontend
sed -i 's/<ACCOUNT_ID>/123456789012/g' kubernetes/frontend/deployment.yml
```

#### 4.2 Apply Kubernetes Manifests
```bash
# Create namespace
kubectl create namespace production

# Apply configurations
kubectl apply -f kubernetes/

# Verify deployments
kubectl get deployments
kubectl get pods
kubectl get services
```

#### 4.3 Wait for Deployment
```bash
# Watch pod status
kubectl get pods -w

# Should see pods moving from Pending → Running

# Once all pods are Running, get service IPs
kubectl get svc

# Access application via LoadBalancer IP
```

### Phase 5: Setup GitOps (ArgoCD)

#### 5.1 Install ArgoCD
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f gitops/argo-cd.yml

# Wait for ArgoCD to start
kubectl wait --for=condition=ready pod \
  -l app.kubernetes.io/name=argocd-server \
  -n argocd \
  --timeout=300s
```

#### 5.2 Access ArgoCD UI
```bash
# Port-forward to ArgoCD UI
kubectl port-forward -n argocd svc/argocd-server 8080:443

# Get initial password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d

# Open browser: https://localhost:8080
# Username: admin
# Password: <from above>
```

#### 5.3 Connect Git Repository
1. In ArgoCD UI: Settings → Repositories → Connect Repo
2. Choose HTTPS
3. Enter repository URL: `https://github.com/yourname/yourrepo.git`
4. Enter credentials if private

#### 5.4 Create ArgoCD Application
```bash
# Edit gitops/argo-application.yml
# Update repository and path to match your setup

# Apply
kubectl apply -f gitops/argo-application.yml

# Watch sync
kubectl get applications -n argocd -w
```

### Phase 6: Setup Monitoring

#### 6.1 Deploy Prometheus
```bash
kubectl apply -f kubernetes/monitoring/prometheus/

# Wait for Prometheus pod
kubectl get pod -l app=prometheus -w
```

#### 6.2 Deploy Grafana
```bash
kubectl apply -f kubernetes/monitoring/grafana/

# Access Grafana
kubectl port-forward svc/grafana 3001:80 -n default

# Open http://localhost:3001
# Default credentials: admin/admin
```

### Phase 7: Deploy AI Operations (Lambda)

#### 7.1 Package Lambda Functions
```bash
cd lambda/

# Package each function
zip -r fetch_health.zip fetch_health/
zip -r fetch_logs.zip fetch_logs/
zip -r fetch_metrics.zip fetch_metrics/
```

#### 7.2 Deploy to AWS Lambda
```bash
# Create IAM role for Lambda
aws iam create-role \
  --role-name lambda-execution-role \
  --assume-role-policy-document file://trust-policy.json

# Attach policy
aws iam attach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

# Create functions
aws lambda create-function \
  --function-name fetch-health \
  --runtime python3.11 \
  --role arn:aws:iam::<account-id>:role/lambda-execution-role \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://fetch_health.zip

# Repeat for other functions
```

#### 7.3 Configure Bedrock Integration
```bash
# Verify Claude model is available in Bedrock
aws bedrock list-foundation-models

# Set environment variables for app.py
export BEDROCK_MODEL_ID="claude-3-5-sonnet-20241022"
export AWS_REGION="us-east-1"

# Deploy Kira AI assistant
python app.py
```

---

## Verification Checklist

After deployment, verify each component:

```bash
# 1. EKS Cluster
kubectl cluster-info
kubectl get nodes

# 2. Services
kubectl get services
# Should see LoadBalancer with external IP

# 3. Pods
kubectl get pods
# All should be Running

# 4. Database
kubectl exec -it postgres-0 -- psql -U postgres -d boutique -c "SELECT COUNT(*) FROM users;"

# 5. Prometheus
kubectl port-forward svc/prometheus 9090:9090
# Visit http://localhost:9090/targets

# 6. Grafana
kubectl port-forward svc/grafana 3001:80
# Visit http://localhost:3001

# 7. ArgoCD
kubectl get applications -n argocd
# Should show Application in Synced state

# 8. API
curl http://<LoadBalancer-IP>:8000/health
# Should return 200 OK
```

---

## Troubleshooting

### Services Won't Start Locally
```bash
# Check docker is running
docker ps

# Check logs
docker-compose logs --tail 50 service-name

# Rebuild images
docker-compose build --no-cache

# Try again
docker-compose up
```

### kubectl: connection refused
```bash
# Verify AWS credentials
aws sts get-caller-identity

# Verify kubeconfig
kubectl config view

# Recreate kubeconfig
aws eks update-kubeconfig --name boutique-app-cluster --region us-east-1
```

### Pods stuck in Pending
```bash
# Check events
kubectl describe pod <pod-name>

# Check node resources
kubectl top nodes

# Check logs
kubectl logs <pod-name>

# May need to scale nodes
terraform apply -var="desired_capacity=5"
```

### High costs on AWS
```bash
# Identify expensive resources
aws ce get-cost-and-usage \
  --time-period Start=2024-05-01,End=2024-05-31 \
  --granularity DAILY \
  --metrics "BlendedCost"

# Consider stopping cluster when not in use
terraform destroy  # Warning: removes all resources
```

---

## Cleanup

### Remove All AWS Resources
```bash
# CAUTION: This deletes everything!
cd infrastructure/
terraform destroy

# Confirm by typing 'yes'
```

### Remove Kubernetes Resources
```bash
kubectl delete namespace production
kubectl delete namespace argocd
```

### Stop Local Services
```bash
docker-compose down -v
```

---

## Next Steps

1. **Monitor:** Check Grafana dashboards regularly
2. **Scale:** Adjust replica counts and instance types based on load
3. **Backup:** Configure automated database backups
4. **CI/CD:** Setup GitHub Actions for automated deployments
5. **Security:** Implement Network Policies and RBAC
