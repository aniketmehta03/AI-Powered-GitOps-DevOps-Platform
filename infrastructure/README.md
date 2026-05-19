# ☁️ Phase 02: Infrastructure (AWS with Terraform)

**Purpose:** Create cloud resources on AWS using Infrastructure as Code (Terraform).

## What is Terraform?

Instead of clicking in the AWS console, Terraform lets you **describe resources in code**:

```
Click: Login → Services → EC2 → Create Instance → Select type → Configure...
Code:  terraform apply
```

**Benefits:**
- Reproducible (same result every time)
- Version controlled (track changes)
- Easy to share (send .tf files)
- Easy to destroy (clean up without missing resources)

## What Gets Created?

| Resource | Purpose | Cost |
|----------|---------|------|
| **VPC** | Virtual network (your isolated network) | ~$0 |
| **EKS Cluster** | Kubernetes on AWS | ~$0.10/hour |
| **EC2 Nodes** | Machines running containers | ~$0.10/hour each |
| **RDS Database** | PostgreSQL in AWS | ~$0.17/hour |
| **ECR Repository** | Docker image storage | ~$0.10/GB |
| **Total** | Full production setup | ~$50-100/month |

## Prerequisites

```bash
# 1. Install Terraform
brew install terraform    # macOS
# OR
sudo apt install terraform # Linux

# 2. Install AWS CLI
brew install awscli
# OR
pip install awscli

# 3. Configure AWS credentials
aws configure
# You'll need AWS Access Key ID and Secret Access Key
```

## File Structure

```
02-infrastructure/
├── main.tf              # Primary resource definitions
├── provider.tf          # AWS configuration
├── variables.tf         # Input variables (customizable)
├── terraform.tfvars     # Variable values
├── outputs.tf           # What gets created (display after apply)
└── modules/             # Reusable components
    ├── vpc/             # Network setup
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── eks/             # Kubernetes cluster
    ├── ecr/             # Container registry
    └── argocd/          # GitOps setup
```

## Common Terraform Concepts

| Term | Meaning | Example |
|------|---------|---------|
| **Resource** | Something to create | aws_eks_cluster |
| **Variable** | Input value | cluster_name, node_count |
| **Output** | What you get back | kubernetes_endpoint |
| **Module** | Reusable code | vpc (network code) |
| **State** | Track what exists | terraform.tfstate |

## Step-by-Step Deployment

### Step 1: Initialize Terraform
```bash
cd 02-infrastructure/

terraform init
# Downloads AWS provider plugin
# Creates terraform.tfstate file (tracks resources)
```

### Step 2: Preview Changes
```bash
terraform plan
# Shows EXACTLY what will be created
# Review before making any changes!
```

Output will show:
```
+ aws_vpc.main
+ aws_eks_cluster.main
+ aws_rds_instance.main
...
Plan: 15 to add, 0 to change, 0 to destroy
```

### Step 3: Create Everything
```bash
terraform apply
# Review the plan shown
# Type 'yes' to confirm
# Wait 15-20 minutes...
# Your AWS infrastructure is created!
```

### Step 4: Verify
```bash
# See what was created
terraform output

# Connect to Kubernetes
aws eks update-kubeconfig --name boutique-app-cluster --region us-east-1
kubectl get nodes
```

## Important Files Explained

### `variables.tf` - Customize these
```hcl
variable "cluster_name" {
  default = "boutique-app-cluster"
}

variable "node_count" {
  default = 3  # Number of machines
}

variable "node_type" {
  default = "t3.medium"  # Machine size
}
```

### `terraform.tfvars` - Values for variables
```hcl
cluster_name = "my-awesome-app"
aws_region   = "us-east-1"
node_count   = 3
```

### `main.tf` - Main resource definitions
```hcl
# Create VPC (virtual network)
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

# Create EKS Cluster (Kubernetes)
resource "aws_eks_cluster" "main" {
  name            = var.cluster_name
  role_arn        = aws_iam_role.eks.arn
  vpc_config {
    subnet_ids = [aws_subnet.private.*.id]
  }
}
```

## Useful Commands

```bash
# Check current state
terraform state list

# Show specific resource details
terraform state show aws_eks_cluster.main

# Destroy everything (careful!)
terraform destroy

# Destroy specific resource
terraform destroy -target=aws_rds_instance.main

# Format code nicely
terraform fmt

# Validate syntax
terraform validate
```

## Understanding terraform.tfstate

**IMPORTANT:** This file tracks what exists in AWS. Don't edit it manually!

```bash
# Back it up (in case you mess up)
cp terraform.tfstate terraform.tfstate.backup

# See state in human-readable format
terraform state show

# Remove resource from state (but not from AWS!)
terraform state rm aws_instance.web
```

## Costs & Cleanup

### Cost Estimation
```bash
# Estimate monthly cost
terraform plan -json | jq '.resource_changes[] | select(.type=="aws_") | .type'
```

### Save Money: Use Spot Instances
```bash
# In variables.tf, change to cheaper machines
variable "spot_price" {
  default = "0.05"  # ~$0.05/hour instead of $0.10
}
```

### Destroy When Done (Stop Paying!)
```bash
# Remove everything
terraform destroy

# Confirm by typing 'yes'
# Wait 10 minutes for cleanup
# Bills stop accruing ✅
```

## Troubleshooting

**Problem:** "AWS credentials not configured"
```bash
aws configure
# Add your Access Key ID and Secret Access Key
```

**Problem:** "State is locked"
```bash
# Terraform is running elsewhere
# Wait for other process to finish OR:
terraform force-unlock <lock-id>
```

**Problem:** "Insufficient capacity in availability zone"
```bash
# Change region in terraform.tfvars
aws_region = "us-west-2"  # Try different region
terraform apply
```

## Next Steps

1. ✅ Run `terraform init` to initialize
2. ✅ Run `terraform plan` to preview
3. ✅ Run `terraform apply` to create resources
4. ✅ Wait 15-20 minutes for everything to be created
5. ✅ Move to Phase 03: Deploy Kubernetes manifests

## Monitoring Terraform Progress

```bash
# In another terminal, watch creation progress
watch terraform state list

# or check AWS console directly
# Services → EKS → Clusters → boutique-app-cluster
```

## Key Outputs After Apply

```bash
terraform output

# Will show:
# kubernetes_cluster_name = boutique-app-cluster
# kubernetes_cluster_host = [IP]
# eks_cluster_id = arn:aws:eks:...
```

Use these values to connect kubectl to your cluster!

---

*Once infrastructure is created, proceed to Phase 03: Kubernetes Deployment*
