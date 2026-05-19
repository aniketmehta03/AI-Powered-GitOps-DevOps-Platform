# DevOps + AIOps Project

A complete end-to-end DevOps project featuring microservices, Kubernetes orchestration, GitOps automation, and AI-powered operations.

## 🎯 Project Overview

This repository contains a production-ready DevOps system with:
- **7 Microservices** - Node.js/TypeScript services with independent scaling
- **Docker Containerization** - Containerized application stack
- **Kubernetes Orchestration** - Auto-scaling, self-healing deployments
- **Infrastructure as Code** - AWS provisioning with Terraform
- **GitOps Automation** - ArgoCD-driven continuous deployments
- **AIOps Integration** - AI-powered operational insights using Bedrock + Claude

## 📊 Architecture

```
┌─────────────────┐
│     GitHub      │
│   (Source)      │
└────────┬────────┘
         │
         ├─→ GitHub Actions (CI: test, build)
         │
         ├─→ AWS ECR (Store Docker images)
         │
         ├─→ AWS EKS (Kubernetes cluster)
         │   ├─ Auth Service
         │   ├─ API Gateway
         │   ├─ Order Service
         │   ├─ Product Service
         │   ├─ User Service
         │   ├─ PostgreSQL Database
         │   └─ Monitoring (Prometheus/Grafana)
         │
         ├─→ ArgoCD (GitOps: auto-deploy on changes)
         │
         └─→ AWS Lambda + Claude (AIOps: AI operations)
```

## 📁 Project Structure

```
├── backend/                 # Microservices (TypeScript/Node.js)
│   ├── services/
│   │   ├── auth/           # Authentication
│   │   ├── gateway/        # API Gateway
│   │   ├── order-service/  # Order processing
│   │   ├── product-service/# Product catalog
│   │   ├── user-service/   # User management
│   │   └── orders/         # Order database
│   └── shared/             # Shared types
│
├── frontend/               # React application
│   ├── src/
│   ├── public/
│   ├── Dockerfile
│   └── package.json
│
├── infrastructure/         # AWS Terraform
│   ├── main.tf            # AWS resources
│   ├── provider.tf        # AWS provider
│   ├── variables.tf       # Input variables
│   └── modules/           # VPC, EKS, ECR, ArgoCD
│
├── kubernetes/            # K8s manifests
│   ├── backend/           # Service deployments
│   ├── frontend/          # Frontend deployment
│   └── database/          # PostgreSQL StatefulSet
│
├── gitops/                # ArgoCD configuration
│   ├── argo-cd.yml        # Application definition
│   └── kustomization.yml  # K8s customization
│
├── lambda/                # AWS Lambda functions
│   ├── fetch_health/      # Service health check
│   ├── fetch_logs/        # Log retrieval
│   └── fetch_metrics/     # Metrics collection
│
├── schemas/               # AI tool schemas
│   ├── fetch_health.json
│   ├── fetch_logs.json
│   └── fetch_metrics.json
│
├── docs/                  # Documentation
│   ├── ARCHITECTURE.md
│   ├── SETUP.md
│   └── API.md
│
├── database/              # PostgreSQL setup
│   ├── boutique_full.sql
│   └── setup.sh
│
├── docker-compose.yml     # Local development
├── health-check.sh        # Verify services
├── app.py                 # Kira AI assistant (Flask)
└── requirements.txt       # Python dependencies
```

## 🚀 Quick Start

### Local Development

```bash
# Prerequisites: Docker & Docker Compose

# Start all services locally
docker-compose up

# Verify services are healthy
bash health-check.sh

# Access application
# Frontend: http://localhost:3000
# API Gateway: http://localhost:8000
```

### AWS Deployment

```bash
# Prerequisites: AWS CLI, Terraform, kubectl

# 1. Create cloud infrastructure
cd infrastructure/
terraform init
terraform plan
terraform apply

# 2. Configure kubectl
aws eks update-kubeconfig --name boutique-app-cluster --region us-east-1

# 3. Deploy to Kubernetes
cd ../kubernetes/
kubectl apply -f .

# 4. Setup GitOps (ArgoCD)
cd ../gitops/
kubectl apply -f argo-cd.yml

# 5. Deploy AI operations
cd ../lambda/
# Deploy Lambda functions (see lambda/README.md for details)
```

## 📋 Services

| Service | Port | Purpose |
|---------|------|---------|
| Frontend | 3000 | React web application |
| API Gateway | 8000 | Routes requests to services |
| Auth | 8001 | User authentication |
| User Service | 8002 | User management |
| Order Service | 8003 | Order processing |
| Product Service | 8004 | Product catalog |
| PostgreSQL | 5432 | Database |
| Prometheus | 9090 | Metrics collection |
| Grafana | 3001 | Monitoring dashboards |

## 🛠️ Technology Stack

### Application
- **Runtime:** Node.js 20
- **Language:** TypeScript
- **Frontend:** React
- **Database:** PostgreSQL 15

### DevOps & Infrastructure
- **Containerization:** Docker
- **Orchestration:** Kubernetes (AWS EKS)
- **Infrastructure:** Terraform (AWS)
- **CI/CD:** GitHub Actions
- **GitOps:** ArgoCD
- **Monitoring:** Prometheus + Grafana

### AI & Operations
- **AI Model:** Claude (AWS Bedrock)
- **Serverless:** AWS Lambda
- **Tool Calling:** Bedrock tool calling

## 📖 Documentation

- [ARCHITECTURE.md](docs/ARCHITECTURE.md) - System design and data flow
- [SETUP.md](docs/SETUP.md) - Detailed setup instructions
- [API.md](docs/API.md) - API endpoints and schemas

## 🔧 Key Features

✅ **Microservices Architecture** - Independent, scalable services  
✅ **Container Orchestration** - Kubernetes auto-scaling & self-healing  
✅ **Infrastructure as Code** - Terraform for reproducible AWS setup  
✅ **GitOps Automation** - ArgoCD for declarative deployments  
✅ **CI/CD Pipeline** - GitHub Actions for testing and building  
✅ **Monitoring** - Prometheus metrics + Grafana dashboards  
✅ **AI Operations** - Claude AI for automated insights  
✅ **High Availability** - Multi-pod deployments, persistent storage  

## 📊 Deployment Flow

```
1. Developer pushes code to GitHub
   ↓
2. GitHub Actions runs tests and builds Docker images
   ↓
3. Images pushed to AWS ECR
   ↓
4. Kubernetes manifests updated in Git
   ↓
5. ArgoCD detects changes and auto-deploys
   ↓
6. New version running on EKS cluster
   ↓
7. AWS Lambda collects health metrics
   ↓
8. Claude AI provides operational insights
```

## 💻 Prerequisites

### Local Development
- Docker Desktop
- Docker Compose
- Node.js 20+
- npm or yarn

### AWS Deployment
- AWS Account
- AWS CLI configured
- Terraform
- kubectl
- Git

## 🔐 Environment Variables

Create `.env` file for local development:

```bash
# Database
POSTGRES_USER=postgres
POSTGRES_PASSWORD=password
POSTGRES_DB=boutique

# Services
NODE_ENV=development
API_PORT=8000

# AWS (for Lambda/Bedrock)
AWS_REGION=us-east-1
BEDROCK_MODEL=claude-3-5-sonnet-20241022
```

## 📝 Database Schema

PostgreSQL schema includes:
- Users table
- Products table
- Orders table
- Order items table
- User authentication tokens

Initialize with:
```bash
bash database/setup.sh
```

## 🧪 Testing

```bash
# Run health checks
bash health-check.sh

# View service logs
docker-compose logs [service-name]

# Run specific service logs
docker-compose logs -f auth
```

## 🚢 Production Deployment

1. **Infrastructure:** Run Terraform to create AWS resources
2. **Container Registry:** Build and push images to ECR
3. **Kubernetes:** Deploy manifests to EKS
4. **GitOps:** Setup ArgoCD for continuous deployment
5. **Monitoring:** Configure Prometheus + Grafana
6. **AI Ops:** Deploy Lambda functions + Bedrock integration

## 📈 Monitoring

### Metrics
- Pod health and status
- CPU and memory utilization
- Request latency and throughput
- Error rates

### Access
- **Prometheus:** `http://localhost:9090`
- **Grafana:** `http://localhost:3001`

## 🤖 AIOps Features

Ask Kira (AI Assistant) questions:
- "Is order-service healthy?"
- "Show me the last 20 errors"
- "Why is memory so high?"

Run:
```bash
python app.py
# Visit http://localhost:5000
```

## 🔄 GitOps Workflow

1. Make code changes
2. Commit and push to Git
3. GitHub Actions builds Docker image
4. ArgoCD detects Git change
5. ArgoCD auto-deploys to Kubernetes
6. New version is live

Rollback in 1 command:
```bash
git revert HEAD
git push
# ArgoCD auto-deploys previous version
```

## 📊 Cost Estimation (AWS)

| Resource | Cost/Hour | Cost/Month |
|----------|-----------|-----------|
| EKS Cluster | ~$0.10 | ~$75 |
| EC2 Nodes (3x) | ~$0.30 | ~$220 |
| RDS Database | ~$0.17 | ~$124 |
| **Total** | **~$0.57** | **~$420** |

⚠️ Don't forget to `terraform destroy` when not in use!

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Push to branch
5. Open Pull Request


## 📚 Learn More

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Claude API](https://docs.anthropic.com/)

## 🙋 Support

For issues, questions, or suggestions:
1. Check existing issues
2. Create new issue with details
3. Submit pull request with fix

---

**Built with ❤️ for modern DevOps practices**
