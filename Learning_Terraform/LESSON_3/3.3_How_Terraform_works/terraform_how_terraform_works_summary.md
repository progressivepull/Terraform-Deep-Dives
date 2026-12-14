# Terraform – How Terraform Works

## 1. Overview

Terraform is an **Infrastructure as Code (IaC)** tool that uses declarative configuration to provision and manage cloud infrastructure. Instead of scripting every cloud API call, you describe the desired resources and Terraform determines the actions needed.

## 2. Terraform vs. Traditional Scripts

| Feature | Traditional Scripts | Terraform |
|---|---|---|
| Approach | Usually imperative | Declarative |
| Resource dependencies | Manually orchestrated | Inferred from references and explicit dependencies |
| Execution order | Programmed by developer | Computed from dependency graph |
| Change preview | Requires custom logic | `terraform plan` |
| State tracking | Must be built separately | Terraform state |

## 3. Resource Dependencies

Terraform configurations can reference attributes of resources that do not exist yet. Terraform uses these references to determine which resources must be created first.

```hcl
resource "aws_security_group" "web" {
  name = "web-security-group"
}

resource "aws_instance" "web" {
  ami                    = "ami-example" # Replace with a real AMI ID
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.web.id]
}
```

In this illustrative example, the EC2 instance depends on the security group. The example is not a complete deployable configuration.

## 4. Terraform Plan

Terraform compares the desired configuration with its state and information refreshed from infrastructure providers to propose changes.

```text
Plan: 2 to add, 0 to change, 0 to destroy.
```

Review plans before applying them. A plan is a preview, not a guarantee that an apply will succeed or be disruption-free.

## 5. Providers

Terraform providers communicate with external APIs to manage resources. Examples include AWS, Azure, Google Cloud, and Kubernetes providers.

## 6. Directed Acyclic Graph (DAG)

Terraform uses a **directed acyclic graph** to model dependencies:

- **Graph:** Nodes and connecting edges.
- **Directed:** Dependencies have direction.
- **Acyclic:** There are no circular dependency chains.

Example creation order:

```text
          VPC
         /   \
Security Group  Subnet
         \   /
       EC2 Instance
```

Terraform can work on independent resources concurrently, while creating dependent resources in the required order.

## 7. Circular Dependencies

A cycle such as `Resource A -> Resource B -> Resource A` cannot be resolved. Restructure the configuration to eliminate circular references.

## 8. Execution Workflow

1. **Configuration:** Define desired infrastructure in Terraform code.
2. **State and refresh:** Determine which managed resources exist.
3. **Dependency graph:** Identify resource relationships and ordering constraints.
4. **Plan:** Preview additions, updates, and deletions.
5. **Apply:** Use providers to perform the approved operations.

## 9. Key Takeaways

1. Terraform is declarative rather than a step-by-step API script.
2. Resource references allow automatic dependency resolution.
3. Plans reveal intended infrastructure changes before deployment.
4. Providers perform operations against external services.
5. Terraform uses a DAG to determine valid execution order.
6. Circular dependencies must be fixed.
7. Independent operations may run in parallel.

## Final Summary

**Terraform converts desired infrastructure definitions into an ordered execution plan using a dependency graph, then uses providers to make the required changes.**

Course reference: https://www.linkedin.com/learning/learning-terraform-15575129/how-terraform-works
