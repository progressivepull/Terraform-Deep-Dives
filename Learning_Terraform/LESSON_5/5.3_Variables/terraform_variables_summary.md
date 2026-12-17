# Terraform: Variables — Summary

## 1. Overview

Terraform variables help make infrastructure configurations flexible, reusable, and maintainable. Rather than hardcoding frequently changing values, define them once and reference them in resource configurations.

The lesson introduces **input variables** and **data sources**.

## 2. Defining input variables

Define a variable in `variables.tf`:

```hcl
variable "ami_id" {
  description = "AMI ID for the EC2 instance"
  type        = string
  default     = "ami-0123456789abcdef0"
}
```

The `default` is used if no other value is supplied. The AMI ID here is illustrative, not a verified deployable image.

Reference it in `main.tf`:

```hcl
resource "aws_instance" "blog" {
  ami           = var.ami_id
  instance_type = "t3.nano"
}
```

Variables are useful for AMI IDs and security group IP allowlists, among other settings that may change.

## 3. Overriding variable values

Variables can be overridden in Terraform Cloud or with the command-line `-var` option:

```bash
terraform apply -var="ami_id=ami-0abcdef1234567890"
```

Command-line overrides can help with learning and QA, but repeatedly supplying values manually may be less maintainable than managing configuration declaratively.

## 4. Data sources

Data sources query existing information from providers such as AWS or other Terraform configurations. For example, the following looks for the newest AMI owned by the current AWS account with matching tags:

```hcl
data "aws_ami" "web_server" {
  most_recent = true
  owners      = ["self"]

  filter {
    name   = "tag:Name"
    values = ["web server"]
  }

  filter {
    name   = "tag:deploy"
    values = ["true"]
  }
}
```

Use the result in an instance:

```hcl
resource "aws_instance" "blog" {
  ami           = data.aws_ami.web_server.id
  instance_type = "t3.nano"
}
```

The `filter` blocks narrow the search. This example selects an AMI owned by **self**; it does not by itself select an official Ubuntu AMI. A different owner and appropriate filters would be needed for that use case.

## 5. Variables versus data sources

| Feature | Input variables | Data sources |
|---|---|---|
| Purpose | Accept configurable values | Look up existing information |
| Source | Default or caller-supplied value | Provider or external Terraform data |
| Example | AMI ID | Most recent matching AWS AMI |
| Reference | `var.ami_id` | `data.aws_ami.web_server.id` |
| Benefit | Centralized configuration | Dynamic discovery |

## 6. Balancing simplicity and scalability

- Keep Terraform code readable as documentation of your infrastructure.
- Avoid overly clever abstractions before they are needed.
- Avoid hardcoding every detail as resource counts grow.
- Design for the **next order of magnitude**: a small hobby setup might be organized to support a small startup's infrastructure, while a startup can consider more reusable modules as it grows.

## 7. Key takeaways

1. Input variables let you configure resources without rewriting their definitions.
2. Defaults provide a baseline that can be overridden.
3. Data sources retrieve existing information dynamically.
4. Filters make data source queries more specific.
5. Balance abstraction and readability so Terraform remains useful infrastructure documentation.

**Main lesson:** Use variables and data sources where they simplify maintenance and support growth, without making the configuration unnecessarily complex.
