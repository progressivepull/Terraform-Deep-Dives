# Terraform Registry: Modules — Summary

## 1. Overview

The **Terraform Registry** provides reusable modules that simplify infrastructure provisioning. Instead of manually defining every AWS resource and configuration, you can use prebuilt modules to reduce code complexity.

In this lesson, we use the **AWS Security Group module** to replace a manually configured security group.

### Key benefits

- **Reusability:** Use existing infrastructure configurations.
- **Simplification:** Reduce Terraform code.
- **Consistency:** Standardize resource configurations.
- **Maintainability:** Make infrastructure easier to update.
- **Abstraction:** Hide complex resource definitions behind simple inputs.

## 2. Finding modules in the Terraform Registry

Visit https://registry.terraform.io/.

1. Select **Browse Modules**.
2. Filter by the **AWS** provider.
3. Search for `security-group`.
4. Open `terraform-aws-modules/security-group/aws`.
5. Review the documentation, examples, inputs, and outputs.

| Section | Purpose |
|---|---|
| Source | Identifies where Terraform downloads the module |
| Inputs | Parameters used to configure the module |
| Outputs | Values returned by the module |
| Examples | Sample Terraform configurations |
| Named Rules | Predefined security group rules |
| Submodules | Additional components provided by the module |

## 3. Creating an AWS Security Group with a module

Add a module block in `main.tf` instead of manually defining `aws_security_group`:

```hcl
module "blog_sg" {
  source  = "terraform-aws-modules/security-group/aws"
  version = "~> 5.0"

  name   = "blog_new"
  vpc_id = data.aws_vpc.default.id

  ingress_rules = [
    "http-80-tcp",
    "https-443-tcp"
  ]
  ingress_cidr_blocks = ["0.0.0.0/0"]

  egress_rules       = ["all-all"]
  egress_cidr_blocks = ["0.0.0.0/0"]
}
```

> **Version note:** `~> 5.0` is an illustrative constraint for the 5.x module series. Check Registry documentation for a compatible current version.

- `module "blog_sg"`: Local module name.
- `source`: Registry module location.
- `version`: Module version constraint.
- `name`: AWS security group name.
- `vpc_id`: VPC containing the security group.
- `ingress_rules`: Allowed inbound traffic.
- `ingress_cidr_blocks`: Allowed inbound IPv4 ranges.
- `egress_rules`: Allowed outbound traffic.
- `egress_cidr_blocks`: Allowed outbound IPv4 destinations.

## 4. Named security group rules

| Named rule | Port | Purpose |
|---|---|---|
| `http-80-tcp` | TCP 80 | Allow HTTP |
| `https-443-tcp` | TCP 443 | Allow HTTPS |
| `all-all` | All | Allow all protocols and ports |

`0.0.0.0/0` means all IPv4 addresses. Public HTTP/HTTPS access can suit a public web server, but production environments should limit access and egress according to application requirements.

## 5. Referencing module outputs

The module exposes the security group ID:

```hcl
module.blog_sg.security_group_id
```

Attach it to an EC2 instance:

```hcl
resource "aws_instance" "blog" {
  # Other instance settings...

  vpc_security_group_ids = [
    module.blog_sg.security_group_id
  ]
}
```

General syntax: `module.<MODULE_NAME>.<OUTPUT_NAME>`.

## 6. Deploying the module

1. Commit the changes (for example, `Use module for security group`).
2. Run a Terraform plan in Terraform Cloud.
3. Review proposed changes.
4. Apply the changes.
5. Check the new security group in the AWS Console.
6. Verify the EC2 instance remains accessible.
7. Remove the old security group code only after the replacement works.
8. Commit and apply the cleanup.

> **Important:** Removing a managed resource from configuration can cause Terraform to destroy it. Ensure the old security group is no longer needed or attached to other resources.

## 7. Modules versus manual resources

| Manual security group | Security group module |
|---|---|
| Defines individual ingress and egress blocks | Uses predefined named rules |
| Requires more configuration code | Uses shorter configuration |
| Manages resources directly | Manages resources through module inputs |
| References `aws_security_group.blog.id` | References `module.blog_sg.security_group_id` |
| Gives direct control over definitions | Provides reusable abstractions |

## 8. Key takeaways

- Modules package reusable infrastructure configurations.
- The Terraform Registry provides modules for AWS and other providers.
- **Inputs** configure modules; **outputs** expose values.
- Named rules simplify security group configuration.
- Modules reduce repetitive Terraform code.
- Review plans before applying changes.
- Verify replacements before removing old resources.

**Main lesson:** Terraform modules let you build and maintain infrastructure with less code by reusing existing configurations instead of manually defining every resource.
