# Architecture Overview

## System Design

This DevOps project demonstrates a complete cloud-native architecture with containerization, orchestration, infrastructure automation, and AI-powered operations.

## High-Level Flow

```
GitHub Repository
    ↓
GitHub Actions (CI/CD)
    ├─ Run tests
    ├─ Build Docker images
    └─ Push to AWS ECR
    ↓
AWS ECR (Container Registry)
    ↓
AWS EKS (Kubernetes Cluster)
    ├─ Frontend (React)
    ├─ API Gateway
    ├─ Microservices (Auth, User, Product, Order)
    ├─ PostgreSQL Database
    ├─ Prometheus (Metrics)
    └─ Grafana (Dashboards)
    ↓
ArgoCD (GitOps)
    └─ Monitors Git for changes
    └─ Auto-deploys to EKS
    ↓
AWS Lambda + Claude (AI Operations)
    └─ Health checks
    └─ Log analysis
    └─ Metrics insights
```

## Component Details

### 1. Frontend (React)
- **Location:** `/frontend`
- **Port:** 3000
- **Purpose:** User-facing web application
- **Stack:** React, TypeScript, Nginx (production)

### 2. Microservices (Node.js/TypeScript)
- **Location:** `/backend/services/`
- **Services:**
  - `auth/` - User authentication (port 8001)
  - `gateway/` - API Gateway routing (port 8000)
  - `user-service/` - User management (port 8002)
  - `product-service/` - Product catalog (port 8004)
  - `order-service/` - Order processing (port 8003)
  - `orders/` - Order database service
  
**Communication:** Services communicate via HTTP REST API through the gateway

### 3. Database Layer
- **Type:** PostgreSQL 15
- **Location:** `/database`
- **Port:** 5432
- **Deployment:** Kubernetes StatefulSet (persistent storage)
- **Schema:** 
  - Users table (authentication, profiles)
  - Products table (catalog)
  - Orders table (transactions)
  - Order items (line items)

### 4. Observability Stack

#### Prometheus
- **Location:** `/prometheus`
- **Port:** 9090
- **Purpose:** Metrics collection and time-series database
- **Scrapes:** Service health endpoints every 15 seconds

#### Grafana
- **Location:** `/grafana`
- **Port:** 3001
- **Purpose:** Visualization and dashboards
- **Datasource:** Prometheus

### 5. Infrastructure as Code (Terraform)
- **Location:** `/infrastructure`
- **Modules:**
  - `vpc/` - AWS VPC networking
  - `eks/` - Kubernetes cluster
  - `ecr/` - Container registry
  - `argocd/` - GitOps setup
- **State:** Stored in Terraform (configure backend for production)

### 6. Kubernetes Manifests
- **Location:** `/kubernetes`
- **Contents:**
  - Service definitions (expose ports)
  - Deployments (pod management)
  - StatefulSet (persistent database)
  - ConfigMaps (environment config)
  - Secrets (credentials)

### 7. GitOps (ArgoCD)
- **Location:** `/gitops`
- **Purpose:** Declarative continuous deployment
- **Workflow:**
  1. Update Kubernetes manifests in Git
  2. ArgoCD detects changes
  3. ArgoCD syncs state to cluster
  4. Zero-downtime updates

### 8. Lambda + AI Operations
- **Location:** `/lambda`
- **Functions:**
  - `fetch_health/` - Query service health
  - `fetch_logs/` - Retrieve application logs
  - `fetch_metrics/` - Pull Prometheus metrics
- **AI Integration:** Claude (via Bedrock) calls these Lambda functions
- **Schemas:** Tool calling schemas in `/schemas`

## Data Flow

### Deployment Flow
```
Developer commits code
    ↓
GitHub Actions triggered
    ├─ Run tests
    ├─ Build Docker image (FROM node:20)
    ├─ Tag image (ECR URL)
    └─ Push to AWS ECR
    ↓
Image available in ECR
    ↓
Update Kubernetes deployment manifest (image version)
    ↓
Commit to Git (gitops branch)
    ↓
ArgoCD detects Git change
    ↓
ArgoCD updates EKS deployment
    ↓
Kubernetes pulls image from ECR
    ↓
Containers start on worker nodes
    ↓
Service is live
```

### Request Flow (User → Service)
```
User browser → Frontend (React)
    ↓
Browser API call → API Gateway (port 8000)
    ↓
Gateway routes request to appropriate service:
    - POST /auth → Auth Service (port 8001)
    - GET /products → Product Service (port 8004)
    - POST /orders → Order Service (port 8003)
    ↓
Service processes request
    ↓
Service queries PostgreSQL database
    ↓
Response returned through API Gateway
    ↓
Frontend renders response
```

### Monitoring Flow
```
Services emit metrics (Prometheus format)
    ↓
Prometheus scrapes endpoints every 15 seconds
    ↓
Metrics stored in Prometheus time-series DB
    ↓
Grafana queries Prometheus
    ↓
Dashboards display metrics
    ↓
Alerts triggered on thresholds
    ↓
AWS Lambda collects metrics + logs
    ↓
Claude AI analyzes data via tool-calling
    ↓
Operational insights provided
```

## Scaling Strategy

### Horizontal Scaling (add instances)
- Kubernetes Deployment replica count
- Auto-scaling based on CPU/memory metrics
- Load balancer distributes traffic

### Vertical Scaling (larger instances)
- Node instance types in EKS
- Database instance size in RDS
- Configure in Terraform variables

## High Availability

- **Multi-pod deployments:** Each service has 2-3 replicas
- **Multiple availability zones:** Spread across AZs
- **Self-healing:** Kubernetes restarts failed pods
- **Persistent storage:** StatefulSet for database
- **Health checks:** Liveness and readiness probes

## Security Considerations

1. **Network Security**
   - Kubernetes Network Policies (restrict traffic)
   - Security groups on AWS (firewall rules)
   
2. **Container Security**
   - Images scanned for vulnerabilities
   - Non-root user in containers
   - Read-only filesystems where possible

3. **Data Security**
   - Secrets stored encrypted in Kubernetes
   - Database credentials in SecretStore
   - TLS for inter-service communication (optional)

4. **Access Control**
   - RBAC (Role-Based Access Control) in Kubernetes
   - IAM roles for Lambda functions
   - Service accounts for container identity

## Cost Optimization

- **Development:** Local docker-compose (free)
- **Production:** EKS cluster (~$420/month)
- **Optimization:**
  - Right-size instances
  - Use spot instances for non-critical workloads
  - Auto-scaling reduces idle resources
  - Archive old logs to S3

## Disaster Recovery

1. **Backup Strategy**
   - Daily database snapshots (RDS)
   - GitOps Git history (rollback capability)
   - Infrastructure as Code (rebuild on demand)

2. **Recovery Options**
   - Application rollback: `git revert` + ArgoCD sync
   - Database recovery: Restore from snapshot
   - Full cluster recovery: Terraform `apply` on new AWS account

3. **RTO/RPO**
   - RTO: ~5 minutes (Kubernetes restart + ArgoCD sync)
   - RPO: ~1 hour (daily backup frequency)

## Performance Metrics

### Target Metrics
- Response time: < 200ms (p95)
- Error rate: < 0.1%
- Availability: > 99.9% (4 nines)
- CPU utilization: 40-70% (avoid over-allocation)

### Monitoring
- Use Prometheus + Grafana dashboards
- Set alerts for threshold violations
- Regular capacity planning reviews

## Troubleshooting

### Pod not starting?
```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

### High memory usage?
```bash
kubectl top pods
# Check Lambda tool for memory analysis
```

### Service unreachable?
```bash
kubectl get svc
kubectl port-forward <pod> <port>:<port>
```

### Database issues?
```bash
# Check StatefulSet status
kubectl get statefulset

# Connect to database
kubectl exec -it postgres-0 -- psql -U postgres
```

## References

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Terraform AWS](https://registry.terraform.io/providers/hashicorp/aws/latest)
- [ArgoCD](https://argo-cd.readthedocs.io/)
- [Prometheus](https://prometheus.io/docs/)
- [Docker Compose](https://docs.docker.com/compose/)
