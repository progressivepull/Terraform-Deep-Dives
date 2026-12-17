# Terraform: Split Out Your Data — Lesson Summary

## Overview

This lesson refactors an existing Terraform configuration to replace hard-coded values with **input variables**. This prepares the blog infrastructure to become a reusable module and to support different deployment environments without duplicating code.

**Success criterion:** After the refactor, Terraform Cloud should report **No changes**, because the configuration values and resulting infrastructure remain the same.

## 1. Refactoring workflow

1. Open `main.tf` in the GitHub repository.
2. Copy its contents into `variables.tf` as a temporary editing aid.
3. Convert the values worth configuring into `variable` blocks.
4. Delete all leftover resource and module code from `variables.tf`.
5. Update `main.tf` to reference the new variables.
6. Commit and push with a message such as `refactor to use variables`.
7. Inspect the Terraform Cloud plan for **No changes**.

Copying the entire file is only an editing shortcut, **not** the final layout of `variables.tf`.

## 2. AMI filter as an object variable

The lesson groups the AMI name filter and owner into one object because both may need to change when selecting another AMI.

```hcl
variable "ami_filter" {
  description = "Name filter and owner for AMI"
  type = object({
    name  = string
    owner = string
  })

  default = {
    name  = "web server" # Replace with the original filter value
    owner = "self"       # Replace with the original owner value
  }
}
```

Update the existing AMI data source in `main.tf`:

```hcl
data "aws_ami" "web_server" {
  most_recent = true
  owners      = [var.ami_filter.owner]

  filter {
    name   = "tag:Name"
    values = [var.ami_filter.name]
  }
}
```

The transcript does not state the exact original AMI name and owner defaults, so retain the values from your own configuration. The code above illustrates the reference pattern.

## 3. Environment and network prefix

The instructor first considers separate variables but then combines the environment name and network prefix into an **object**. This keeps related settings together, allowing environments such as `dev`, `staging`, and `prod` to use different network ranges.

```hcl
variable "environment" {
  description = "Deployment environment and network prefix"
  type = object({
    name           = string
    network_prefix = string
  })

  default = {
    name           = "dev"
    network_prefix = "10.0"
  }
}
```

Example use in the VPC module:

```hcl
module "blog_vpc" {
  # Keep the existing source, version and other settings.

  name = var.environment.name
  cidr = "${var.environment.network_prefix}.0.0/16"

  private_subnets = [
    "${var.environment.network_prefix}.1.0/24",
    "${var.environment.network_prefix}.2.0/24",
    "${var.environment.network_prefix}.3.0/24"
  ]

  public_subnets = [
    "${var.environment.network_prefix}.101.0/24",
    "${var.environment.network_prefix}.102.0/24",
    "${var.environment.network_prefix}.103.0/24"
  ]

  tags = {
    Terraform   = "true"
    Environment = var.environment.name
  }
}
```

This is an **illustrative excerpt**, not a complete module block; preserve the existing `source`, availability zones, and NAT gateway settings. The instructor uses string interpolation (`${...}`) to insert the prefix into CIDR strings. Also update applicable environment tags elsewhere, including the ALB.

## 4. Auto Scaling Group size variables

The instructor uses two simple number variables instead of a combined object:

```hcl
variable "min_size" {
  description = "Minimum number of instances in the ASG"
  type        = number
  default     = 1
}

variable "max_size" {
  description = "Maximum number of instances in the ASG"
  type        = number
  default     = 2
}
```

Reference them in the existing Auto Scaling Group module:

```hcl
min_size = var.min_size
max_size = var.max_size
```

The defaults preserve the original minimum of one instance and maximum of two.

## 5. Values left unchanged

The instructor intentionally does **not** extract every value:

- Availability zones stay as they are; extracting the region is optional.
- Security group settings remain largely unchanged.
- Most ALB and target group configuration remains unchanged.
- Other static settings stay hard-coded unless there is a practical reason to parameterize them.

The objective is to make the code reusable **without adding unnecessary complexity**.

## 6. Terraform reference syntax

| Purpose | Example |
|---|---|
| Simple variable | `var.min_size` |
| Object attribute | `var.ami_filter.name` |
| Environment name | `var.environment.name` |
| Network prefix | `var.environment.network_prefix` |
| Interpolated CIDR | `"${var.environment.network_prefix}.0.0/16"` |

## 7. Verify the refactor in Terraform Cloud

After committing and pushing the changes, Terraform Cloud starts a plan from the GitHub commit. Since only the source of the configuration values changed, the plan should show:

```text
No changes. Your infrastructure matches the configuration.
```

If the plan proposes resource changes, compare the new variable defaults with the original hard-coded values and check all references for typos or missing replacements. A no-change plan verifies the refactor did not alter the planned infrastructure.

## Key takeaways

- Move frequently changed configuration values into `variables.tf`.
- Use **object variables** when settings belong together, such as AMI filters or environment/network pairs.
- Use **simple variables** for independent values such as ASG minimum and maximum sizes.
- Reference values with `var.<name>` or `var.<object>.<attribute>`.
- Use interpolation to construct subnet CIDRs from a shared network prefix.
- Remove temporary copied code from `variables.tf` before committing.
- A successful refactor should produce **No changes** in the Terraform Cloud plan.

**Main lesson:** Parameterize the settings that need to vary between environments while preserving the existing infrastructure. This makes the Terraform code easier to turn into a reusable module.
