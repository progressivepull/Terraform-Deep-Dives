# Terraform: Get Ready to Scale — Summary

## Overview

This lesson prepares a Terraform-managed blog application for future scaling and multiple environments. The immediate goal is to move the existing EC2 instance and security group from the default VPC into a dedicated **development VPC** created with a reusable Terraform Registry module.

Future lessons can add multiple instances, load-based scaling, and separate testing and production environments.

## 1. Why create a dedicated VPC?

- **Environment isolation:** Keep development infrastructure separate from other environments.
- **Network control:** Define subnets, availability zones, and routing explicitly.
- **Scalability:** Establish a network foundation for multiple EC2 instances.
- **Repeatability:** Use Terraform modules to provision consistent infrastructure.

## 2. Find the AWS VPC module

1. Open [Terraform Registry](https://registry.terraform.io/).
2. Search for **VPC**.
3. Choose the **terraform-aws-modules/vpc/aws** module.
4. Review its examples, input variables, outputs, and version requirements.
5. Copy an example into `main.tf` and customize it.

Module documentation: <https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest>

## 3. Define the development VPC

The following is an **illustrative configuration**. Select a module version compatible with your Terraform and AWS provider versions; the exact version used in the lesson is not specified.

```hcl
module "blog_vpc" {
  source = "terraform-aws-modules/vpc/aws"
  # Pin a compatible module version for your project.

  name = "dev"
  cidr = "10.0.0.0/16"

  azs = [
    "us-west-2a",
    "us-west-2b",
    "us-west-2c"
  ]

  private_subnets = [
    "10.0.1.0/24",
    "10.0.2.0/24",
    "10.0.3.0/24"
  ]

  public_subnets = [
    "10.0.101.0/24",
    "10.0.102.0/24",
    "10.0.103.0/24"
  ]

  enable_nat_gateway = true

  tags = {
    Terraform   = "true"
    Environment = "dev"
  }
}
```

**Notes:** The transcript specifies keeping the example CIDR and subnet ranges, but does not recite their values. The ranges above are common example values, not a verified transcription of the instructor's copied block. Change availability zones to match your AWS region and account. NAT gateways incur AWS charges.

### Key settings

| Setting | Purpose |
|---|---|
| `module "blog_vpc"` | Local Terraform name used to reference this VPC module. |
| `source` | Location of the reusable module in Terraform Registry. |
| `name = "dev"` | AWS-visible name identifying the development VPC. |
| `cidr` | Address range allocated to the VPC. |
| `azs` | Availability zones in the selected AWS region. |
| `private_subnets` | Subnets intended for resources without direct public internet exposure. |
| `public_subnets` | Subnets with a route to an internet gateway. |
| `enable_nat_gateway` | Enables outbound internet connectivity for private subnets when routing is configured. |
| `tags` | Identifies infrastructure managed by Terraform and its environment. |

The instructor removes the optional VPN gateway setting because this example does not need it.

## 4. Stop using the default VPC data source

The previous configuration looked up the account's default VPC. Remove that lookup when no longer needed:

```hcl
# Previous lookup, no longer needed:
# data "aws_vpc" "default" {
#   default = true
# }
```

**Important:** Removing a `data` block does **not** delete the actual default VPC in AWS. It only removes that lookup from Terraform configuration.

## 5. Place the EC2 instance in a new public subnet

Update the blog EC2 instance to use the first public subnet exposed by the module:

```hcl
resource "aws_instance" "blog" {
  # Keep the existing AMI, instance type, and other settings.

  subnet_id = module.blog_vpc.public_subnets[0]

  # Keep the existing security group association:
  vpc_security_group_ids = [module.blog_sg.security_group_id]
}
```

- `module.blog_vpc.public_subnets` is a list of subnet IDs returned by the module.
- `[0]` selects the first subnet in the list.
- This change moves the instance to the new VPC, which generally requires **replacing the EC2 instance**.

**Connectivity check:** For direct internet access, a public subnet alone is insufficient. The instance also needs an appropriate public IP or Elastic IP, routing, and security group rules.

## 6. Update the security group to use the new VPC

In the existing security group module, replace the default VPC reference with the VPC module output:

```hcl
module "blog_sg" {
  source = "terraform-aws-modules/security-group/aws"
  # Keep the compatible module version and existing rule settings.

  name   = "blog"
  vpc_id = module.blog_vpc.vpc_id

  ingress_rules       = ["http-80-tcp", "https-443-tcp"]
  ingress_cidr_blocks = ["0.0.0.0/0"]

  egress_rules       = ["all-all"]
  egress_cidr_blocks = ["0.0.0.0/0"]
}
```

The important expression is:

```hcl
module.blog_vpc.vpc_id
```

It obtains the VPC ID from the VPC module's outputs. A security group is associated with a specific VPC, so moving to a new VPC generally requires a replacement security group.

## 7. Commit changes and run Terraform Cloud

1. Edit `main.tf` in GitHub or `github.dev`.
2. Commit and push with a message such as **Create a new dev VPC**.
3. In Terraform Cloud, open the workspace connected to the repository.
4. Wait for the VCS-triggered plan.
5. **Review the plan carefully** before confirming and applying.
6. Monitor the apply until it finishes.
7. Verify the new VPC, subnets, security group, and blog instance in AWS.

The instructor commits directly to `main` for simplicity, but recommends a separate branch and merge workflow for real projects.

## 8. Why does Terraform recreate so many resources?

Moving the application to a different VPC changes the underlying network identity of its resources.

| Resource | Likely result |
|---|---|
| New VPC | Created |
| Public and private subnets | Created |
| Route tables and networking resources | Created |
| NAT gateway | Created when enabled |
| Security group | Replaced in the new VPC |
| EC2 instance | Replaced to use a subnet in the new VPC |
| Default VPC | Not deleted merely because the data source was removed |

**Production warning:** Replacing an EC2 instance may cause downtime or data loss if important state lives only on that instance. Plan migrations, backups, and traffic cutovers before applying destructive changes.

## 9. Handling Terraform errors and long applies

- Large infrastructure changes can expose dependency or timing issues.
- Inspect the error and the state of resources before retrying; rerunning may resolve transient failures, but it is not a substitute for fixing persistent dependency problems.
- Terraform normally infers dependencies from references such as `module.blog_vpc.vpc_id` and `module.blog_vpc.public_subnets[0]`.
- Use `depends_on` only when an important dependency is not captured by those references.
- Resource replacement and deletion can take several minutes. The instructor's example took roughly **four minutes**.
- Do not assume a long-running apply has failed; check the run status and logs.

## 10. Key takeaways

1. The Terraform Registry's VPC module simplifies creation of an isolated development network.
2. A VPC can span multiple availability zones and include both public and private subnets.
3. Module outputs such as `vpc_id` and `public_subnets` connect infrastructure components.
4. Moving an EC2 instance to a new VPC typically requires replacing it.
5. Removing a default VPC **data source** does not delete the default VPC itself.
6. Always review Terraform plans for replacements, cost increases, and downtime risk.
7. Validate infrastructure after applying changes, and investigate failures before retrying.
8. This lesson establishes the network foundation for later work on multiple environments and autoscaling; it does **not** configure autoscaling yet.

## Quick reference

```hcl
# VPC ID returned by the module
module.blog_vpc.vpc_id

# List of public subnet IDs
module.blog_vpc.public_subnets

# First public subnet ID
module.blog_vpc.public_subnets[0]

# Security group ID from the previous lesson
module.blog_sg.security_group_id
```

**Main lesson:** Before scaling an application, establish a dedicated, repeatable network environment and update existing resources to use it, while accounting for the replacements Terraform must perform.
