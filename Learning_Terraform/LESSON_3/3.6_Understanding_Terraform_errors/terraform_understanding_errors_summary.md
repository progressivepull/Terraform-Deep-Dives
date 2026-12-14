# Terraform – Understanding Terraform Errors

## Overview
This lesson shows how Terraform reports configuration errors and how to correct them through GitHub commits and Terraform Cloud runs.

## 1. Rename an EC2 resource
In `main.tf`, the instructor changes the Terraform resource's local name from `web` to `blog`:

```hcl
resource "aws_instance" "blog" {
  # Existing EC2 configuration
}
```

This changes the Terraform resource address, not the machine's operating-system hostname.

## 2. Reference to undeclared resource
The next Terraform Cloud run fails because `outputs.tf` still refers to `aws_instance.web`.

```text
Error: Reference to undeclared resource
```

**Fix:** Update both output references to the new resource address:

```hcl
output "instance_ami" {
  value = aws_instance.blog.ami
}

output "instance_arn" {
  value = aws_instance.blog.arn
}
```

Commit the changes to the `main` branch. Terraform Cloud starts another run and generates a new plan.

## 3. Unclosed configuration block
The instructor then removes a closing curly brace from `outputs.tf` to demonstrate a syntax error.

Incorrect:

```hcl
output "instance_arn" {
  value = aws_instance.blog.arn
```

Terraform reports **Unclosed configuration block**, identifies the file and line, and explains that a closing brace is missing or braces may be incorrectly nested.

Correct:

```hcl
output "instance_arn" {
  value = aws_instance.blog.arn
}
```

Syntax errors may be detected before provider initialization or infrastructure planning.

## 4. Reading Terraform diagnostics
Look for:

- Error type and description
- Filename and line number
- Offending configuration expression
- Suggested troubleshooting steps

Terraform Cloud displays diagnostics in the run interface; the Terraform CLI reports similar errors in the terminal.

## 5. Why a resource rename can trigger replacement
After the references are fixed, the instructor's plan proposes deleting the old `aws_instance.web` and creating `aws_instance.blog`. Terraform treats these as different resource addresses unless a migration is declared.

**Production note:** A Terraform `moved` block can preserve the mapping to the existing resource when renaming, avoiding unnecessary destruction and recreation when the provider permits it.

## 6. Troubleshooting workflow
1. Open the failed Terraform Cloud run.
2. Read the diagnostic message, filename, and line number.
3. Fix the resource reference or syntax problem.
4. Commit the correction to GitHub.
5. Inspect the new Terraform plan for unexpected changes.
6. Confirm and apply only when the proposed changes are acceptable.

## Key takeaways
- Terraform reports actionable configuration errors.
- Resource references must use the correct Terraform address.
- Missing braces produce syntax validation errors.
- Fixes committed to GitHub trigger new runs in the configured VCS workflow.
- Renaming a resource can lead to replacement unless its state mapping is preserved.
- Always inspect the plan before applying changes.

## Final summary
Terraform error messages help identify mistakes quickly. This lesson demonstrates fixing an undeclared resource reference and an unclosed block, then reviewing the resulting plan before deployment.

**Course reference:** [Understanding Terraform Errors – LinkedIn Learning](https://www.linkedin.com/learning/learning-terraform-15575129/understanding-terraform-errors)
