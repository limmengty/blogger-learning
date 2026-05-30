# 4. Terraform Infrastructure as Code

## Overview

Terraform is a declarative infrastructure provisioning tool. You describe the desired state of your cloud resources in HCL (HashiCorp Configuration Language), and Terraform determines what to create, update, or destroy to reach that state.

**Why Terraform:**
- Cloud-agnostic — AWS, GCP, Azure, Kubernetes, and 100+ providers
- State management — tracks what it created vs what you defined
- Execution plans — preview changes before applying
- Modular infrastructure — reusable components via modules
- Drift detection — can detect when infrastructure diverges from code

---

## Core Concepts

### Key Objects

| Object | Description |
|--------|-------------|
| **Provider** | A plugin for interacting with a specific platform (AWS, GCP, etc.) |
| **Resource** | A specific piece of infrastructure (EC2 instance, S3 bucket, VPC) |
| **Data Source** | Read-only information from existing infrastructure |
| **Variable** | Input parameters for Terraform configuration |
| **Output** | Values Terraform prints after apply |
| **Module** | A reusable collection of resources |
| **State** | File tracking deployed resources |
| **Backend** | Where state is stored (local, S3, GCS) |

### Terraform Workflow

```
terraform init    → Download providers, initialize backend
terraform plan     → Preview changes (create/update/destroy)
terraform apply   → Execute planned changes
terraform destroy → Tear down all managed resources
```

---

## Basic Project Structure

```
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars  # Environment variables (never commit this)
└── modules/
    └── eks-cluster/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

### Provider Configuration

```hcl
# main.tf
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.20"
    }
  }

  backend "s3" {
    bucket = "my-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
    encrypt = true
    dynamodb_table = "terraform-locks"
  }
}

provider "aws" {
  region = var.aws_region
}

provider "kubernetes" {
  cluster_ca_certificate = data.aws_eks_cluster.cluster.certificate_authority.0.data
  host = data.aws_eks_cluster.cluster.endpoint
  token = data.aws_eks_cluster_cluster_auth.cluster_auth.token
}
```

### Variable Definitions

```hcl
# variables.tf
variable "aws_region" {
  description = "AWS region for resources"
  type        = string
  default     = "us-east-1"
}

variable "environment" {
  description = "Environment name (dev, staging, prod)"
  type        = string
}

variable "vpc_cidr" {
  description = "CIDR block for VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "cluster_name" {
  description = "EKS cluster name"
  type        = string
}

variable "kubernetes_version" {
  description = "Kubernetes version"
  type        = string
  default     = "1.29"
}
```

### Outputs

```hcl
# outputs.tf
output "cluster_endpoint" {
  description = "EKS cluster endpoint"
  value       = aws_eks_cluster.main.endpoint
}

output "cluster_name" {
  description = "EKS cluster name"
  value       = aws_eks_cluster.main.name
}

output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.main.id
}
```

---

## Starter AWS Infrastructure

### VPC with Public and Private Subnets

```hcl
# Network setup
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "${var.environment}-vpc"
    Environment = var.environment
  }
}

resource "aws_subnet" "public" {
  count = 2
  cidr_block              = cidrsubnet(var.vpc_cidr, 8, count.index)
  vpc_id                  = aws_vpc.main.id
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.environment}-public-subnet-${count.index + 1}"
    Type = "public"
  }
}

resource "aws_subnet" "private" {
  count = 2
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index + 100)
  vpc_id            = aws_vpc.main.id
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name = "${var.environment}-private-subnet-${count.index + 1}"
    Type = "private"
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.environment}-igw"
  }
}

resource "aws_nat_gateway" "main" {
  count = 2
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id

  tags = {
    Name = "${var.environment}-nat-${count.index + 1}"
  }
}

resource "aws_route_table" "private" {
  count = 2
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main[count.index].id
  }

  tags = {
    Name = "${var.environment}-private-rt-${count.index + 1}"
  }
}
```

### EKS Cluster

```hcl
# EKS cluster
resource "aws_eks_cluster" "main" {
  name     = "${var.cluster_name}-${var.environment}"
  role_arn = aws_iam_role.eks_cluster.arn
  version  = var.kubernetes_version

  vpc_config {
    subnet_ids              = concat(aws_subnet.public[*].id, aws_subnet.private[*].id)
    endpoint_private_access = true
    endpoint_public_access  = true
  }

  depends_on = [
    aws_iam_role_policy_attachment.eks_cluster_policy
  ]
}

# Node group
resource "aws_eks_node_group" "main" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "${var.cluster_name}-nodes-${var.environment}"
  node_role_arn   = aws_iam_role.node.arn
  subnet_ids      = aws_subnet.private[*].id

  scaling_config {
    desired_size = 3
    max_size     = 10
    min_size     = 2
  }

  ami_type       = "AL2023_x86_64"
  instance_types = ["m6i.xlarge"]

  disk_size = 50

  tags = {
    Environment = var.environment
  }
}
```

### IAM Roles for EKS

```hcl
# Cluster role
resource "aws_iam_role" "eks_cluster" {
  name = "${var.cluster_name}-cluster-${var.environment}"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = { Service = "eks.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "eks_cluster_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
  role      = aws_iam_role.eks_cluster.name
}

# Node role
resource "aws_iam_role" "eks_node" {
  name = "${var.cluster_name}-node-${var.environment}"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "eks_worker_node_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
  role       = aws_iam_role.eks_node.name
}

resource "aws_iam_role_policy_attachment" "eks_cni_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
  role       = aws_iam_role.eks_node.name
}

resource "aws_iam_role_policy_attachment" "container_registry_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
  role       = aws_iam_role.eks_node.name
}
```

---

## State Management

### Why Remote State Matters

- **Collaboration** — multiple engineers can run Terraform without conflicting
- **Locking** — DynamoDB table prevents concurrent `terraform apply`
- **Durability** — state survived even if laptop is lost
- **Encryption** — S3 encrypts state at rest

### S3 Backend with DynamoDB Locking

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state-prod"
    key            = "services/auth-service/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

### State Locking Table

```hcl
# Create DynamoDB table for state locking
resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
```

---

## Modules

Modules encapsulate reusable infrastructure patterns.

### eks-cluster Module

```hcl
# modules/eks-cluster/main.tf
variable "cluster_name" { type = string }
variable "environment" { type = string }
variable "vpc_id" { type = string }
variable "subnet_ids" { type = list(string) }
variable "desired_size" { type = number }
variable "max_size" { type = number }
variable "min_size" { type = number }
variable "instance_types" { type = list(string) }
variable "kubernetes_version" { type = string }

resource "aws_eks_cluster" "cluster" {
  name     = var.cluster_name
  role_arn = aws_iam_role.cluster.arn
  version  = var.kubernetes_version

  vpc_config {
    subnet_ids              = var.subnet_ids
    endpoint_private_access = true
    endpoint_public_access = true
  }
}

resource "aws_iam_role" "cluster" {
  name = "${var.cluster_name}-cluster"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = { Service = "eks.amazonaws.com" }
    }]
  })
}
```

### Using the Module

```hcl
# main.tf
module "eks" {
  source = "./modules/eks-cluster"

  cluster_name        = "production-cluster"
  environment         = "production"
  vpc_id              = aws_vpc.main.id
  subnet_ids          = aws_subnet.private[*].id
  desired_size        = 3
  max_size           = 10
  min_size           = 2
  instance_types     = ["m6i.xlarge"]
  kubernetes_version = "1.29"
}
```

---

## Terraform Workflow in CI/CD

### GitLab CI with Terraform

```yaml
# .gitlab-ci.yml
variables:
  TF_STATE: production
  TF_BUCKET: my-terraform-state
  AWS_DEFAULT_REGION: us-east-1

terraform:
  image: hashicorp/terraform:1.6
  stage: build
  script:
    - terraform init -backend-config="bucket=$TF_BUCKET" -backend-config="key=env:$TF_STATE/terraform.tfstate"
    - terraform validate
    - terraform plan -out=tfplan
    - terraform apply tfplan
  artifacts:
    paths:
      - terraform.tfstate
```

---

## Best Practices

### 1. Use Workspaces for Environment Separation

```bash
terraform workspace new production
terraform workspace select production
terraform workspace list
```

### 2. Pin Versions

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

### 3. Never Commit terraform.tfstate

```bash
# .gitignore
.terraform/
*.tfstate
*.tfstate.backup
*.tfstate.d/
```

### 4. Use `-var-file` for Environment Variables

```bash
# production.tfvars
aws_region        = "us-east-1"
environment      = "production"
vpc_cidr         = "10.0.0.0/16"
cluster_name     = "prod-cluster"
kubernetes_version = "1.29"

# staging.tfvars
aws_region        = "us-east-1"
environment      = "staging"
vpc_cidr         = "10.1.0.0/16"
cluster_name     = "staging-cluster"
kubernetes_version = "1.29"
```

Apply with:
```bash
terraform apply -var-file=production.tfvars
```

### 5. Prevent Concurrent Runs

The S3 backend with DynamoDB locking automatically prevents this when `dynamodb_table` is specified.

---

## Common Patterns

### Pattern 1: Provisioning Base Infrastructure First

```hcl
# First: VPC and networking
resource "aws_vpc" "main" { ... }
resource "aws_subnet" "private" { ... }
resource "aws_subnet" "public" { ... }

# Then: EKS cluster (depends on networking)
resource "aws_eks_cluster" "main" {
  # ...
  vpc_config {
    subnet_ids = aws_subnet.private[*].id
  }
}
```

### Pattern 2: Auto-Scaling Node Groups

```hcl
resource "aws_eks_node_group" "cluster_nodes" {
  # ...
  scaling_config {
    desired_size = 3
    max_size     = 20
    min_size     = 3
  }
}
```

---

## Next Steps

- **[→ Kubernetes](../kubernetes/)** — to learn deploying applications on the infrastructure Terraform provisions
- **[→ Ansible](../iac/)** — for server-level configuration after Terraform provisions infrastructure
- **[→ Argo CD](../gitops/)** — to implement GitOps on the Kubernetes cluster Terraform creates
