# 🔄 Phase 04: GitOps Deployment (ArgoCD)

**Purpose:** Automate deployments - whenever code changes in Git, automatically deploy to Kubernetes.

## What is GitOps?

**Traditional Deployment:**
```
Developer makes change
  ↓
Manual commands: kubectl apply -f manifest.yml
  ↓
Hope you remember the right command
  ↓
No audit trail (who deployed? when?)
```

**GitOps Deployment:**
```
Developer makes change + pushes to Git
  ↓
GitHub Actions builds Docker image
  ↓
Pushes image to AWS ECR
  ↓
Updates Kubernetes manifests in Git
  ↓
ArgoCD sees the change in Git
  ↓
ArgoCD automatically applies it to K8s cluster
  ↓
New version is live! ✅ Everything tracked in Git
```

## Key Principles

✅ **Git is Source of Truth** - K8s always matches what's in Git  
✅ **Declarative** - Describe desired state, not steps  
✅ **Automated** - No manual deployments  
✅ **Auditable** - Every change tracked in Git history  
✅ **Rollback** - Revert commit to rollback deployment  

## File Structure

```
04-gitops/
├── argo-cd.yml              # ArgoCD Application definitions
├── kustomization.yml        # Kubernetes customization
├── namespace.yml            # Namespaces
└── secrets.yml              # Encrypted secrets
```

## What is ArgoCD?

ArgoCD is a **GitOps controller** that:

```
┌─────────────────────────────┐
│  Your Git Repository        │
│  ├── backend/               │
│  │   └── deployment.yml     │
│  ├── frontend/              │
│  │   └── deployment.yml     │
│  └── kustomization.yml      │
└──────────────┬──────────────┘
               │ (polls every 3 minutes)
               ↓
┌─────────────────────────────┐
│  ArgoCD (In K8s cluster)    │
│  - Watches Git repo         │
│  - Compares with cluster    │
│  - Syncs if different       │
└──────────────┬──────────────┘
               ↓
┌─────────────────────────────┐
│  Your EKS Cluster           │
│  - Pods run what Git says   │
└─────────────────────────────┘
```

## Understanding ArgoCD Manifests

### argo-cd.yml - Application Definition

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: boutique-app
  namespace: argocd

spec:
  project: default

  source:
    repoURL: https://github.com/YOUR-ORG/devops-ai-playbook
    targetRevision: main           # Track main branch
    path: 03-kubernetes            # Path in repo to K8s manifests

  destination:
    server: https://kubernetes.default.svc   # This cluster
    namespace: production           # Deploy to this namespace

  syncPolicy:
    automated:
      prune: true                 # Delete removed resources
      selfHeal: true              # Fix drift (if someone manually changes)
    syncOptions:
    - CreateNamespace=true        # Create namespace if missing
```

## Installation & Setup

### Step 1: Install ArgoCD

```bash
# Create argocd namespace and install
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for pods to start
kubectl get pods -n argocd
```

### Step 2: Access ArgoCD UI

```bash
# Port forward to access UI
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Access at https://localhost:8080
# Default credentials: admin / <password from secret>

# Get initial password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

### Step 3: Add Your Git Repository

```bash
# Via UI:
# Settings → Repositories → Connect Repo
# - Type: git
# - Repository URL: https://github.com/YOUR-ORG/devops-ai-playbook
# - Username: your-github-username
# - Password: your-github-token
```

### Step 4: Create Application

```bash
# Via UI:
# Applications → New App
# - Application Name: boutique-app
# - Project: default
# - Repository URL: (your repo)
# - Path: 03-kubernetes
# - Cluster: https://kubernetes.default.svc
# - Namespace: production
# - Click Create

# OR via kubectl
kubectl apply -f argo-cd.yml -n argocd
```

## Understanding Kustomization

Kustomization lets you **customize K8s manifests** without editing YAML:

```yaml
# kustomization.yml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

# Base manifests to use
resources:
- ../03-kubernetes/backend
- ../03-kubernetes/frontend
- ../03-kubernetes/database

# Customize them
namespace: production

namePrefix: prod-

replicas:
- name: auth-service
  count: 3

# Patch values
patchesStrategicMerge:
- |-
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: auth-service
  spec:
    replicas: 5
```

**Before kustomization:**
```yaml
replicas: 1
image: auth:1.0
```

**After kustomization (production):**
```yaml
replicas: 5
image: prod-auth:1.0
```

## The Complete GitOps Flow

### 1. Developer Makes Change

```bash
# Edit backend code
vim backend/services/auth/index.ts

# Commit
git add .
git commit -m "Fix auth bug"
git push origin main
```

### 2. GitHub Actions Builds Image

```yaml
# .github/workflows/ci.yml
name: Build & Push

on:
  push:
    branches: [main]

jobs:
  build:
    - name: Build Docker image
      run: docker build -t auth:new .
    
    - name: Push to ECR
      run: docker push $ECR_REPO/auth:new
    
    - name: Update K8s manifest
      run: |
        sed -i 's|image:.*|image: '$ECR_REPO'/auth:new|' deployment.yml
        git add deployment.yml
        git commit -m "Update auth image"
        git push
```

### 3. ArgoCD Detects Change

```
⏲️ 3 minutes later...

ArgoCD: "Git changed! Let me check what's different"
Current: image: auth:old
Git:     image: auth:new

ArgoCD: "Deploying new version..."
```

### 4. Automatic Deployment

```bash
# ArgoCD runs (behind the scenes)
kubectl set image deployment/auth auth=auth:new

# Rolling update:
# Pod 1: old → new ✅
# Pod 2: old → new ✅
# Pod 3: old → new ✅
```

### 5. Your App is Updated! ✅

```
Old version is gone
New version is live
Everything tracked in Git
Easy to rollback (git revert)
```

## Useful ArgoCD Commands

```bash
# Check application status
kubectl get applications -n argocd

# View detailed status
kubectl describe application boutique-app -n argocd

# Manual sync (without waiting for auto-sync)
kubectl patch application boutique-app -n argocd -p \
  '{"metadata":{"annotations":{"argocd.argoproj.io/sync":now}}}' \
  --type merge

# Check if synced
kubectl get application boutique-app -n argocd -o jsonpath='{.status.operationState.phase}'

# View sync history
kubectl get events -n argocd --field-selector involvedObject.name=boutique-app
```

## Troubleshooting

**Problem:** Application shows "OutOfSync"
```bash
# Manual sync
argocd app sync boutique-app

# Or via UI: Application → Sync

# Check what's different
kubectl diff -f <remote-manifest>
```

**Problem:** ArgoCD won't connect to Git repo
```bash
# Check credentials
kubectl get secret repo-credentials -n argocd -o yaml

# Verify repo URL is accessible
ssh -T git@github.com
```

**Problem:** Sync keeps failing
```bash
# Check ArgoCD logs
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-application-controller

# Common issues:
# - Wrong K8s manifest path in Git
# - Missing resources (configmap, secrets)
# - Invalid YAML syntax
```

## Rollback a Deployment

The beauty of GitOps - rollback is just a Git revert!

```bash
# View history
git log --oneline

# Find the good commit
# 123abc New feature
# 456def Fix auth bug ← We want to go back here
# 789ghi Previous version

# Rollback
git revert HEAD  # Undo most recent change
git push

# ArgoCD sees the change and deploys old version
```

## Key Files Explained

### namespace.yml
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
```
Creates isolated namespace for your app

### secrets.yml
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  password: ZWFydGg=  # base64 encoded
```
Store sensitive data (encrypted by ArgoCD)

## Best Practices

✅ **Keep Git manifests clean** - Only K8s YAML, no secrets  
✅ **Use separate branch for automation** - Don't manually edit manifests  
✅ **Require code review** - Don't auto-merge to main  
✅ **Monitor ArgoCD dashboard** - Check sync status regularly  
✅ **Set up notifications** - Slack alerts when deployment fails  

## Advanced: Multi-Environment

```
├── environments/
│   ├── dev/
│   │   ├── kustomization.yml    (replicas: 1)
│   │   └── app.yml
│   ├── staging/
│   │   ├── kustomization.yml    (replicas: 2)
│   │   └── app.yml
│   └── prod/
│       ├── kustomization.yml    (replicas: 5)
│       └── app.yml

# Create separate ArgoCD Application for each
kubectl apply -f environments/dev/argo-cd.yml
kubectl apply -f environments/prod/argo-cd.yml
```

## Next Steps

1. ✅ Install ArgoCD: `kubectl apply -n argocd -f https://...`
2. ✅ Access ArgoCD UI: `kubectl port-forward svc/argocd-server -n argocd 8080:443`
3. ✅ Add your Git repository
4. ✅ Create Application pointing to your repo
5. ✅ Make a code change and push
6. ✅ Watch ArgoCD automatically deploy it!
7. ✅ Move to Phase 05: AI Integration

## Key Takeaways

- **GitOps** = Git is source of truth for K8s state
- **ArgoCD** = Tool that syncs Git to K8s
- **Kustomization** = Customize manifests without editing YAML
- **Automated** = Push code → Auto-deploys (no manual steps)
- **Auditable** = Everything tracked in Git history
- **Rollback** = Just `git revert`

---

*Now your deployment is fully automated! Proceed to Phase 05: AI Integration*
