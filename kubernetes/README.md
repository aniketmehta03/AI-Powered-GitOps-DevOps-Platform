# 🐳 Phase 03: Kubernetes Deployment

**Purpose:** Deploy applications to Kubernetes cluster using manifest files.

## What is Kubernetes (K8s)?

Kubernetes is a **container orchestrator** - it manages running containers at scale.

**Without K8s:** You manually manage each container
```
Server 1: Run auth service
Server 2: Run order service
Server 3: Run product service
(If one dies, nobody notices)
```

**With K8s:** You describe what you want, K8s handles the rest
```
"I want 3 copies of auth service running"
"If one dies, automatically restart it"
"If load increases, spin up more copies"
"Load balance traffic between copies"
```

## Key Kubernetes Concepts

| Concept | What | Example |
|---------|------|---------|
| **Pod** | Smallest unit (one or more containers) | One auth service container |
| **Deployment** | Manages pods (create, update, restart) | "Run 3 copies of auth" |
| **Service** | Network access to pods | "Route traffic to auth pods" |
| **ConfigMap** | Configuration files | Database connection string |
| **Secret** | Sensitive data (encrypted) | API keys, passwords |
| **StatefulSet** | Pods with persistent storage | Database (needs data to survive) |
| **Namespace** | Logical grouping | production, staging, testing |

## File Structure

```
03-kubernetes/
├── backend/                    # Microservices
│   ├── auth.yml               # Auth service deployment
│   ├── gateway.yml            # API gateway
│   ├── order-service.yml      # Order processing
│   ├── product-service.yml    # Product catalog
│   ├── user-service.yml       # User management
│   ├── orders.yml             # Order database
│   └── service-monitor.yml    # Prometheus monitoring
├── frontend/                   # React app
│   └── deployment.yml         # Frontend deployment
├── database/                   # PostgreSQL
│   ├── statefulset.yml        # Database pod (persistent storage)
│   ├── service.yml            # Database access
│   ├── configmap.yml          # Database config
│   └── restore-job.yml        # Data restoration
├── grafana-dashboard.yml      # Monitoring dashboards
└── namespace.yml              # Cluster namespaces
```

## Quick Start

### 1. Connect kubectl to Your Cluster

```bash
# If using local Docker
kubectl config use-context docker-desktop

# If using AWS EKS
aws eks update-kubeconfig --name boutique-app-cluster --region us-east-1

# Verify connection
kubectl cluster-info
```

### 2. Deploy Everything

```bash
# Create namespace
kubectl apply -f namespace.yml

# Deploy database
kubectl apply -f database/

# Deploy services
kubectl apply -f backend/

# Deploy frontend
kubectl apply -f frontend/

# Deploy monitoring
kubectl apply -f grafana-dashboard.yml
```

### 3. Verify Everything

```bash
# Check all pods are running
kubectl get pods -n production

# Expected output:
# NAME                            READY   STATUS
# auth-5db7b4d4c9-xyz           1/1     Running
# order-service-7c9f8b-abc      1/1     Running
# product-service-4d2e1a-def    1/1     Running
# ...
```

## Understanding Manifest Files

### Deployment Example (auth.yml)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: auth-service
  namespace: production

spec:
  replicas: 3              # Run 3 copies
  
  selector:
    matchLabels:
      app: auth            # Find pods with label app=auth
  
  template:                # Pod template
    metadata:
      labels:
        app: auth
    spec:
      containers:
      - name: auth
        image: my-ecr-repo/auth:1.0    # Docker image
        ports:
        - containerPort: 3000
        resources:
          requests:
            memory: "256Mi"              # Minimum memory
            cpu: "100m"                  # Minimum CPU
          limits:
            memory: "512Mi"              # Maximum memory
            cpu: "500m"                  # Maximum CPU
        env:                             # Environment variables
        - name: DB_URL
          valueFrom:
            configMapKeyRef:
              name: db-config
              key: url
        livenessProbe:                   # Health check
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
```

### Service Example (exposes deployment)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: auth-service
  namespace: production

spec:
  selector:
    app: auth              # Route to pods with this label
  
  type: ClusterIP          # Internal only (not exposed to internet)
  
  ports:
  - protocol: TCP
    port: 80               # Service port
    targetPort: 3000       # Pod port
```

## Common kubectl Commands

```bash
# Get resources
kubectl get pods              # List all pods
kubectl get deployments       # List all deployments
kubectl get services          # List all services
kubectl get all               # Everything

# Describe (detailed info)
kubectl describe pod auth-5db7b4d4c9-xyz

# Logs
kubectl logs auth-5db7b4d4c9-xyz              # View logs
kubectl logs -f auth-5db7b4d4c9-xyz          # Follow logs (streaming)
kubectl logs --tail=50 auth-5db7b4d4c9-xyz   # Last 50 lines

# Execute commands in pod
kubectl exec -it auth-5db7b4d4c9-xyz -- bash

# Port forwarding (access service locally)
kubectl port-forward svc/auth-service 3000:80
# Now access at http://localhost:3000

# Apply changes
kubectl apply -f backend/auth.yml

# Delete resources
kubectl delete -f backend/
```

## Useful Scenarios

### Scale a deployment to more replicas

```bash
# Increase copies of order service to 5
kubectl scale deployment order-service --replicas=5

# Verify
kubectl get deployment order-service
# DESIRED: 5, CURRENT: 5, READY: 5
```

### Update deployment image

```bash
# Kubernetes automatically rolling update (one pod at a time)
kubectl set image deployment/auth-service \
  auth=my-ecr-repo/auth:2.0 --record
```

### View resource usage

```bash
# CPU and memory per pod
kubectl top nodes
kubectl top pods
```

### Get pod logs from all pods of a deployment

```bash
kubectl logs -l app=auth --all-containers=true
```

## Troubleshooting

**Problem:** Pod in "CrashLoopBackOff" state
```bash
# Check why it's crashing
kubectl describe pod auth-5db7b4d4c9-xyz
kubectl logs auth-5db7b4d4c9-xyz

# Common causes:
# - Wrong image name
# - Missing database connection
# - Port already in use
```

**Problem:** Service can't connect to pod
```bash
# Check labels match
kubectl get pods --show-labels
kubectl get service auth-service -o yaml | grep selector

# Labels in deployment must match service selector
```

**Problem:** Pod stuck in "Pending"
```bash
# Check if resources available
kubectl describe pod stuck-pod-name
kubectl top nodes  # Check CPU/memory

# May need more resources or fix resource limits
```

**Problem:** Database pod loses data after restart
```bash
# Check PersistentVolume is configured
kubectl get pv
kubectl get pvc

# StatefulSet should have volumeClaimTemplate
```

## Namespaces (Organize Workloads)

```bash
# Create namespace
kubectl create namespace production

# Deploy to specific namespace
kubectl apply -f backend/ -n production

# Switch default namespace
kubectl config set-context --current --namespace=production

# See namespaces
kubectl get namespaces
```

## Monitoring

### View real-time pod activity

```bash
# Watch pod status change
watch kubectl get pods

# View events
kubectl get events --sort-by='.lastTimestamp'
```

### Check service endpoints

```bash
# Where traffic goes
kubectl get endpoints auth-service
# Shows: 10.0.1.5:3000, 10.0.1.6:3000, 10.0.1.7:3000
```

## Advanced: StatefulSet for Database

Unlike Deployment (replicas are interchangeable), StatefulSet is for apps needing:
- Persistent storage
- Network identity
- Ordered deployment

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres

spec:
  serviceName: postgres        # Headless service
  replicas: 1                  # Usually 1 for database
  
  volumeClaimTemplates:        # Persistent storage
  - metadata:
      name: data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 100Gi
```

## Next Steps

1. ✅ Deploy all manifests: `kubectl apply -f .`
2. ✅ Verify all pods running: `kubectl get pods`
3. ✅ Port forward to test: `kubectl port-forward svc/frontend 3000:80`
4. ✅ Check logs for errors
5. ✅ Move to Phase 04: GitOps (automatic deployments)

## Key Takeaways

- **Deployment** = How many copies and which image to run
- **Service** = Network access to your pods
- **ConfigMap** = Configuration (non-sensitive)
- **Secret** = Sensitive data (encrypted)
- **Namespace** = Organization/isolation
- **StatefulSet** = For databases/persistent state

---

*Once comfortable with kubectl, proceed to Phase 04: GitOps Automation*
