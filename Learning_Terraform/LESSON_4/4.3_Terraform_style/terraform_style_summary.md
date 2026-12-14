# Terraform Style – Lesson Summary

## 1. Overview

This lesson introduces Terraform coding conventions that improve readability and maintainability. The main focus is consistent indentation, grouping arguments, using blank lines, and understanding meta-arguments.

## 2. Recommended Formatting

| Convention | Recommendation |
|---|---|
| Indentation | Use two spaces per level, not tabs. |
| Arguments | Group related single-line arguments together. |
| Alignment | Align `=` signs within each logical group. |
| Blank lines | Separate distinct groups and nested blocks. |
| Nested blocks | Generally place after simple arguments. |
| Meta-argument blocks | Generally place toward the end of a resource block. |
| Overall goal | Prioritize consistency and readability. |

## 3. Example

```hcl
resource "aws_instance" "web" {
  count = 2

  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index}"
  }

  lifecycle {
    create_before_destroy = true
  }
}
```

This example uses two-space indentation, logically grouped arguments, aligned equal signs, and a lifecycle meta-argument block.

## 4. Standard Arguments and Meta-Arguments

**Standard arguments** specify settings for the provider-managed resource, such as `ami` and `instance_type`.

**Meta-arguments** influence Terraform's management of resources:

- `count` creates multiple instances of a resource.
- `for_each` creates instances based on a collection.
- `depends_on` specifies an explicit dependency when Terraform cannot infer it from references.
- `lifecycle` customizes certain replacement and lifecycle behaviors.

For example, `count = 2` creates `aws_instance.web[0]` and `aws_instance.web[1]`.

## 5. Lifecycle Example

```hcl
lifecycle {
  create_before_destroy = true
}
```

This instructs Terraform to attempt creating a replacement before destroying the old resource, subject to resource and provider constraints. It does not guarantee zero downtime.

## 6. Automatic Formatting

Terraform includes a built-in formatter:

```bash
terraform fmt
terraform fmt -recursive
terraform fmt -check
```

The first formats files in the current directory, the second formats recursively, and the third checks formatting without rewriting files.

## 7. Key Takeaways

1. Indent Terraform code with two spaces.
2. Align assignment operators within logical groups.
3. Use blank lines to separate arguments and blocks.
4. Keep related arguments together for readability.
5. Distinguish resource settings from Terraform meta-arguments.
6. Use `count`, `depends_on`, and `lifecycle` intentionally.
7. Run `terraform fmt` to maintain consistent formatting.

## Final Summary

Terraform style conventions help keep infrastructure code readable, predictable, and easier to maintain. Consistent indentation, logical grouping, and formatting tools are especially valuable as configurations grow.

**Course reference:** [LinkedIn Learning – Terraform Style](https://www.linkedin.com/learning/learning-terraform-15575129/terraform-style)
