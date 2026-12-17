# Terraform Common Files and Their Purpose

## Overview

Terraform is an **Infrastructure as Code (IaC)** tool for defining, provisioning, and managing infrastructure. Terraform configuration files typically use **HashiCorp Configuration Language (HCL)** and the `.tf` extension.

This guide describes common Terraform files, a recommended project layout, AWS examples, the execution workflow, and Git repository practices.

## 1. Common Terraform Files

| File | Purpose |
|---|---|
| `main.tf` | Defines infrastructure resources such as EC2 instances, S3 buckets, and VPCs. |
| `providers.tf` | Configures providers such as AWS, Azure, or Google Cloud. |
| `variables.tf` | Declares reusable input variables. |
| `terraform.tfvars` | Supplies values for input variables. |
| `outputs.tf` | Defines values to display or expose after deployment. |
| `versions.tf` | Declares Terraform and provider version requirements. |
| `backend.tf` | Configures where Terraform state is stored. |
| `locals.tf` | Defines reusable local values and expressions. |
| `data.tf` | Looks up information about existing infrastructure. |
| `terraform.tfstate` | Records Terraform's state of managed infrastructure. |
| `terraform.tfstate.backup` | Backs up an earlier local state snapshot. |
| `.terraform.lock.hcl` | Records provider selections and checksums. |
| `.terraform/` | Holds downloaded providers, modules, and initialization metadata. |
| `.gitignore` | Excludes sensitive or generated files from Git. |
| `README.md` | Documents setup, configuration, and deployment steps. |

> **Note:** Filenames such as `main.tf`, `variables.tf`, and `outputs.tf` are organizational conventions. Terraform loads the `.tf` files within a module directory together.

## 2. Recommended Terraform Project Structure

<img src="Terraform_Common_Files_And_Their_Purpose_media/media/image1.png" style="width:6.5in;height:5.0in" />

This is an example layout, not a required structure. Each environment directory acts as a separate root module when Terraform is run from that directory. In practice, environment root modules need appropriate provider and module configuration as well.

## 3. Terraform File Examples

### 3.1 `main.tf` — Infrastructure Resources

Defines the AWS resources Terraform should create.

```hcl
resource "aws_instance" "web_server" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = "Terraform-Web-Server"
  }
}
```

### 3.2 `providers.tf` — Provider Configuration

Configures the AWS provider and deployment region.

```hcl
provider "aws" {
  region = var.aws_region
}
```

### 3.3 `variables.tf` — Input Variables

Declares values that can change between environments.

```hcl
variable "aws_region" {
  description = "AWS deployment region"
  type        = string
  default     = "us-west-2"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "ami_id" {
  description = "AMI for the EC2 instance"
  type        = string
}
```

### 3.4 `terraform.tfvars` — Variable Values

Supplies values for the declared input variables.

```hcl
aws_region    = "us-west-2"
instance_type = "t3.micro"
ami_id        = "ami-xxxxxxxxxxxxxxxxx"
```

> Replace the placeholder AMI ID with an actual AMI available in the selected AWS region. Avoid committing secret values to Git.

### 3.5 `outputs.tf` — Output Values

Exposes information about resources after deployment.

```hcl
output "instance_id" {
  description = "EC2 instance ID"
  value       = aws_instance.web_server.id
}

output "public_ip" {
  description = "EC2 public IP address"
  value       = aws_instance.web_server.public_ip
}
```

### 3.6 `versions.tf` — Version Requirements

Declares compatible Terraform and provider versions.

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

> This example constrains the AWS provider to the 5.x series. Choose a supported version compatible with your project and its features.

### 3.7 `backend.tf` — Remote State Storage

Configures an S3 backend for Terraform state.

```hcl
terraform {
  backend "s3" {
    bucket       = "my-terraform-state-bucket"
    key          = "dev/terraform.tfstate"
    region       = "us-west-2"
    use_lockfile = true
    encrypt      = true
  }
}
```

> The S3 bucket must exist before initialization, the backend needs appropriate permissions, and `use_lockfile` requires a compatible Terraform version. When using HCP Terraform-managed state, a `cloud` block is commonly used instead. Do not configure competing state backends in the same root module.

### 3.8 `locals.tf` — Reusable Local Values

Defines values reused within a module.

```hcl
locals {
  environment = "dev"
  project     = "terraform-demo"

  common_tags = {
    Environment = local.environment
    Project     = local.project
  }
}
```

### 3.9 `data.tf` — Existing Infrastructure Data

Looks up resources that already exist.

```hcl
data "aws_vpc" "default" {
  default = true
}
```

> The default VPC lookup succeeds only if the selected AWS region has a default VPC.

## 4. Terraform Execution Workflow

<img src="Terraform_Common_Files_And_Their_Purpose_media/media/image1.png" style="width:7.0in;height:6.0in" />

**Important:** `terraform plan` previews changes without applying them. `terraform apply` can create, modify, or delete infrastructure, so review the proposed changes before approval.

## 5. Files to Commit to GitHub

| File | Commit to Git? | Reason |
|---|---|---|
| `*.tf` | Yes | Infrastructure configuration. |
| `terraform.tfvars` | Depends | Commit only when it contains no secrets and repository policy permits it. |
| `.terraform.lock.hcl` | Yes | Reproducible provider selections. |
| `.gitignore` | Yes | Repository protection rules. |
| `README.md` | Yes | Project documentation. |
| `terraform.tfstate` | No | May contain sensitive information. |
| `terraform.tfstate.backup` | No | May contain sensitive information. |
| `.terraform/` | No | Generated initialization files. |
| `*.tfplan` | No | Saved plans may contain sensitive information. |

### Example `.gitignore`

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
*.tfvars
*.tfvars.json
crash.log
crash.*.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

If you intentionally track a non-sensitive `.tfvars` example, use a `.tfvars.example` file or add an explicit Git ignore exception.

## 6. Common Terraform CLI Commands

| Command | Purpose |
|---|---|
| `terraform init` | Initialize the project. |
| `terraform fmt` | Format Terraform configuration files. |
| `terraform validate` | Check configuration validity. |
| `terraform plan` | Preview infrastructure changes. |
| `terraform apply` | Create, modify, or delete infrastructure as planned. |
| `terraform destroy` | Destroy managed infrastructure. |
| `terraform output` | Display output values. |
| `terraform state list` | List resources tracked in state. |
| `terraform providers` | Display provider requirements. |
| `terraform graph` | Generate a dependency graph in DOT format. |

## 7. Key Takeaway

For a beginner AWS Terraform project, start with these six files:

1. `main.tf`
2. `providers.tf`
3. `variables.tf`
4. `terraform.tfvars`
5. `outputs.tf`
6. `versions.tf`

As the project grows, add `backend.tf`, `locals.tf`, `data.tf`, reusable modules, and environment-specific root modules.

**Official documentation:** [HashiCorp Terraform Configuration Language](https://developer.hashicorp.com/terraform/language)
