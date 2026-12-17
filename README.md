# Terraform-Deep-Dives

# Tutorials
* [Learning Terraform](/Learning_Terraform/context.md)

# Table of Contents

* [Terraform Common Files And Their Purpose](./Table_of_Contents/Terraform_Common_Files_And_Their_Purpose/Terraform_Common_Files_And_Their_Purpose.md)

# Introduction to Terraform

## 1. What Is Terraform?

**Terraform** is an Infrastructure as Code (IaC) tool developed by
HashiCorp. It allows you to define, provision, and manage infrastructure
using configuration files instead of manually creating resources through
web consoles or command-line tools.

Terraform configurations describe the desired infrastructure. Terraform
compares that configuration with the resources it currently manages,
then creates a plan to make the real environment match the desired
state.

Terraform can manage infrastructure across many providers, including: -
Amazon Web Services (AWS) - Microsoft Azure - Google Cloud Platform
(GCP) - Kubernetes - VMware - GitHub - Docker - Other services supported
by Terraform providers

## 2. Why Use Terraform?

Traditionally, infrastructure is created manually through cloud
dashboards or command-line commands. This can be difficult to reproduce,
audit, and maintain.

Terraform helps by making infrastructure:

-   **Repeatable:** Use the same configuration to create similar
    environments.
-   **Version-controlled:** Store infrastructure definitions in Git.
-   **Automated:** Create, update, and manage resources with commands.
-   **Consistent:** Reduce differences between development, testing, and
    production.
-   **Reviewable:** Inspect a plan before applying changes.
-   **Reusable:** Build modules that can be shared across projects.

## 3. Infrastructure as Code (IaC)

Infrastructure as Code means describing infrastructure in files that can
be maintained and executed like software.

Instead of manually creating a virtual machine, network, and storage
resources, you define them in Terraform configuration.

``` text
Terraform Configuration
       |
       v
   terraform plan
       |
       v
 Review Proposed Changes
       |
       v
  terraform apply
       |
       v
 Infrastructure Created
```

The configuration becomes a documented, repeatable description of the
infrastructure.

## 4. How Terraform Works

Terraform typically follows this workflow:

``` text
+-------------------------+
| Terraform Configuration |
|       main.tf           |
+------------+------------+
             |
             v
+-------------------------+
| terraform init          |
| Initialize providers    |
+------------+------------+
             |
             v
+-------------------------+
| terraform plan          |
| Preview changes         |
+------------+------------+
             |
             v
+-------------------------+
| terraform apply         |
| Create or update        |
| infrastructure          |
+------------+------------+
             |
             v
+-------------------------+
| Cloud / Platform        |
| Resources provisioned   |
+-------------------------+
```

Terraform uses configuration files, providers, state, and a dependency
graph to determine and execute infrastructure changes.

## 5. Terraform Configuration Language (HCL)

Terraform configurations are commonly written in **HashiCorp
Configuration Language (HCL)**.

HCL is designed to be readable and expressive.

Example:

``` hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  tags = {
    Name = "Terraform-Web-Server"
  }
}
```

This example declares an AWS EC2 instance. The AMI value is only a
placeholder; use a valid AMI ID for your selected region and account.

### Main HCL elements

  -----------------------------------------------------------------------
  Element                             Purpose
  ----------------------------------- -----------------------------------
  `terraform`                         Defines Terraform settings and
                                      required providers

  `provider`                          Configures a platform or service
                                      Terraform communicates with

  `resource`                          Declares infrastructure Terraform
                                      should manage

  `data`                              Reads information about existing
                                      resources

  `variable`                          Defines configurable input values

  `output`                            Exposes useful values after
                                      operations

  `locals`                            Defines reusable local expressions

  `module`                            Groups reusable Terraform
                                      configuration
  -----------------------------------------------------------------------

## 6. Terraform Providers

A **provider** is a plugin that allows Terraform to communicate with a
particular platform or service.

Examples include: - AWS provider - Azure provider - Google Cloud
provider - Kubernetes provider - Docker provider

Terraform uses providers to create, read, update, and delete supported
resources.

Example provider configuration:

``` hcl
provider "aws" {
  region = "us-east-1"
}
```

Providers are downloaded and initialized using:

``` bash
terraform init
```

Provider versions can be constrained in the Terraform configuration to
help maintain consistent behavior across environments.

## 7. Terraform Resources

A **resource** represents an infrastructure object Terraform manages.

Examples: - Virtual machines - Cloud networks - Storage volumes -
Kubernetes deployments - DNS records - Databases

Example:

``` hcl
resource "aws_instance" "web" {
  ami           = "ami-example"
  instance_type = "t3.micro"
}
```

The resource block has two labels:

``` hcl
resource "RESOURCE_TYPE" "LOCAL_NAME" {
  # Configuration arguments
}
```

-   `RESOURCE_TYPE`: The resource type provided by a provider.
-   `LOCAL_NAME`: A name used to reference the resource inside Terraform
    configuration.

## 8. Terraform Variables

Variables allow you to customize configuration without editing the main
resource definitions.

Example:

``` hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}
```

Use the variable in a resource:

``` hcl
resource "aws_instance" "web" {
  ami           = "ami-example"
  instance_type = var.instance_type
}
```

Variables can be supplied through: - Default values - `terraform.tfvars`
files - Command-line options - Environment variables using the `TF_VAR_`
prefix

Example:

``` bash
terraform apply -var="instance_type=t3.small"
```

Avoid placing passwords, API keys, or other sensitive values directly
into configuration or committed variable files.

## 9. Terraform Outputs

Outputs display useful information about resources Terraform manages.

Example:

``` hcl
output "instance_id" {
  description = "ID of the EC2 instance"
  value       = aws_instance.web.id
}
```

After applying the configuration:

``` bash
terraform output
```

Outputs can expose values such as: - Resource IDs - IP addresses - DNS
names - Network information

Be careful: outputs marked sensitive are hidden in some display
contexts, but their values may still be stored in state.

## 10. Terraform State

Terraform maintains a **state file** that records information about
resources it manages and maps configuration objects to real
infrastructure.

The default local state file is:

``` text
terraform.tfstate
```

State helps Terraform: - Track managed resources - Determine what
changed - Associate configuration with real resources - Calculate
proposed infrastructure updates

### Important state practices

-   Do not manually edit state unless you understand the consequences.
-   Do not commit state files containing sensitive information to public
    repositories.
-   Back up state before performing risky operations.
-   Use remote state and locking for appropriate team workflows.
-   Protect state with access controls and encryption where supported.

Terraform state can contain sensitive infrastructure details and secret
values.

## 11. Terraform Commands

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `terraform version`                 Display Terraform version

  `terraform init`                    Initialize a working directory and
                                      install providers

  `terraform fmt`                     Format Terraform configuration
                                      files

  `terraform validate`                Check configuration syntax and
                                      internal consistency

  `terraform plan`                    Preview proposed changes

  `terraform apply`                   Execute planned infrastructure
                                      changes

  `terraform destroy`                 Destroy resources managed by the
                                      configuration

  `terraform show`                    Display current state or a saved
                                      plan

  `terraform output`                  Display output values

  `terraform state list`              List resource addresses tracked in
                                      state
  -----------------------------------------------------------------------

### Typical workflow

``` bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Terraform normally asks for confirmation before applying a plan unless
automatic approval is specified.

## 12. Terraform Plan

`terraform plan` previews what Terraform intends to do.

Typical symbols in plan output:

  Symbol   Meaning
  -------- ---------------------------------
  `+`      Create a resource
  `-`      Destroy a resource
  `~`      Update a resource in place
  `-/+`    Destroy and recreate a resource

Example:

``` text
+ aws_instance.web
```

This indicates Terraform plans to create the resource.

Always review a plan before applying changes, especially in production
environments.

## 13. Terraform Modules

A **module** is a collection of Terraform configuration files that work
together to manage a set of resources.

Modules help organize and reuse infrastructure definitions.

Example project structure:

``` text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── versions.tf
├── terraform.tfvars
└── modules/
    └── web-server/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

The root module is the directory where Terraform commands are run. Child
modules can be called from the root module or from other modules.

Modules can be used to standardize infrastructure patterns such as: -
Network configuration - Web server environments - Kubernetes clusters -
Database infrastructure

## 14. Terraform Dependency Graph

Terraform builds a dependency graph to determine the order in which
resources should be created, updated, or destroyed.

For example:

``` text
       Virtual Network
             |
             v
       Subnet Created
             |
             v
      Virtual Machine
             |
             v
       Security Rules
```

Terraform can infer many dependencies from resource references.

An explicit dependency can be declared with `depends_on` when Terraform
cannot infer the required ordering.

Terraform may execute independent operations in parallel.

## 15. Terraform and Cloud Infrastructure

Terraform can provision and manage cloud resources such as:

``` text
                Terraform
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
       AWS        Azure        GCP
        |           |           |
        v           v           v
    EC2 / VPC   VMs / VNet   Compute / VPC
    S3 / RDS    Storage      Storage / DB
```

The same Infrastructure as Code approach can be applied across different
providers, but each provider has its own resource types, APIs, and
configuration requirements.

## 16. Terraform and Kubernetes

Terraform and Kubernetes serve different purposes and can be used
together.

  -----------------------------------------------------------------------
  Terraform                           Kubernetes
  ----------------------------------- -----------------------------------
  Provisions infrastructure           Runs and manages containerized
                                      applications

  Creates networks, clusters, and     Creates Pods, Deployments,
  supporting services                 Services, and other cluster objects

  Manages infrastructure lifecycle    Manages application workload
                                      lifecycle

  Uses HCL configuration              Uses Kubernetes manifests, commonly
                                      YAML
  -----------------------------------------------------------------------

Example workflow:

``` text
Terraform
   |
   v
Provision Cloud Infrastructure
   |
   v
Create Kubernetes Cluster
   |
   v
Configure Kubernetes Provider
   |
   v
Deploy Kubernetes Resources
   |
   v
Run Containerized Applications
```

Terraform can manage Kubernetes resources through its Kubernetes
providers. For application delivery, teams may also use
Kubernetes-native tools such as Helm or GitOps systems.

## 17. Terraform Best Practices

1.  Store configuration in version control.
2.  Run `terraform fmt` and `terraform validate`.
3.  Review `terraform plan` before applying.
4.  Use variables instead of hardcoding environment-specific values.
5.  Pin provider versions when appropriate.
6.  Use modules to organize reusable infrastructure.
7.  Protect state files and sensitive information.
8.  Use remote state and state locking for team environments when
    supported.
9.  Avoid making unmanaged manual changes to Terraform-controlled
    resources.
10. Separate development, testing, and production environments
    carefully.
11. Use least-privilege credentials for cloud access.
12. Do not run `terraform destroy` without checking which resources will
    be removed.

## 18. Terraform Project Example

A simple local project can start with:

``` text
terraform-lab/
├── main.tf
├── variables.tf
├── outputs.tf
└── README.md
```

Create a `main.tf` file:

``` hcl
terraform {
  required_version = ">= 1.0.0"
}

resource "local_file" "hello" {
  filename = "${path.module}/hello.txt"
  content  = "Hello from Terraform!"
}
```

This example uses the `local` provider to create a file on the machine
running Terraform. The provider must be initialized first, and the local
provider can be declared explicitly in `required_providers` for a
complete project.

Run:

``` bash
terraform init
terraform plan
terraform apply
```

Terraform creates the file after the apply operation is approved.

This is a useful introductory exercise because it demonstrates
Terraform's workflow without requiring a cloud account.

## 19. Summary

Terraform is an Infrastructure as Code tool that makes infrastructure
easier to define, provision, maintain, and reproduce.

Important concepts: - **HCL:** Language used to describe
infrastructure. - **Provider:** Plugin that connects Terraform to a
platform or service. - **Resource:** Infrastructure object Terraform
manages. - **Variable:** Configurable input value. - **Output:** Value
Terraform exposes after operations. - **State:** Record of resources
Terraform manages. - **Module:** Reusable collection of Terraform
configuration. - **Plan:** Preview of proposed changes. - **Apply:**
Executes infrastructure changes.

Terraform is widely used in cloud engineering, DevOps, platform
engineering, and Kubernetes infrastructure automation.
