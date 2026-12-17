# Terraform: Modularize — Summary

## Overview

This lesson converts an existing Terraform configuration into a reusable **blog module** and establishes a separate **development environment** without replacing the existing AWS infrastructure.

## Learning objectives

- Expose the Application Load Balancer (ALB) DNS name as a Terraform output.
- Move shared infrastructure into `modules/blog`.
- Create an environment-specific configuration in `environments/dev`.
- Update the Terraform Cloud workspace working directory.
- Use `moved` blocks to migrate Terraform resource addresses safely.
- Confirm a **no changes** plan and apply the state migration.

## 1. Add an ALB output

In `outputs.tf`, expose the DNS name supplied by the Terraform Registry ALB module:

```hcl
output "environment_url" {
  value = module.blog_alb.dns_name
}
```

The output provides a convenient address for accessing the deployed blog application.

## 2. Reorganize the repository

Move the existing Terraform configuration into this structure:

```text
terraform-repository/
├── modules/
│   └── blog/
│       ├── main.tf
│       ├── outputs.tf
│       └── variables.tf
└── environments/
    └── dev/
        ├── main.tf
        ├── providers.tf
        └── moved.tf      # temporary migration file
```

The `modules/blog` folder holds reusable infrastructure definitions. The `environments/dev` folder calls the module and holds the provider configuration for the development deployment. Keeping both in one repository can simplify coordinated changes.

## 3. Call the local module

Create `environments/dev/main.tf`:

```hcl
module "dev" {
  source = "../../modules/blog"
}
```

The module's existing variable defaults already correspond to development, so no input overrides are required in this lesson.

## 4. Update Terraform Cloud

Change the existing workspace settings:

| Setting | Value |
|---|---|
| Workspace name | `blog-dev` |
| Terraform working directory | `environments/dev` |
| Repository | Existing GitHub repository |

The working directory must match the new folder path, using `/` between directory names.

## 5. Preserve infrastructure with moved blocks

After moving code into `module.dev`, Terraform sees new resource addresses. Without migration information, it might plan to delete and recreate resources, potentially encountering ALB deletion protection.

Create `environments/dev/moved.tf` with the five moves shown in the lesson:

```hcl
moved {
  from = module.blog_vpc
  to   = module.dev.module.blog_vpc
}

moved {
  from = module.blog_sg
  to   = module.dev.module.blog_sg
}

moved {
  from = module.blog_alb
  to   = module.dev.module.blog_alb
}

moved {
  from = aws_lb_target_group.blog
  to   = module.dev.aws_lb_target_group.blog
}

moved {
  from = module.blog_autoscaling
  to   = module.dev.module.blog_autoscaling
}
```

**How it works:** `from` identifies the resource's previous address in Terraform state; `to` identifies its new address after nesting inside `module.dev`. A module-level move also covers resources within that child module.

## 6. Commit, plan, and apply

1. Commit and push the refactor (example message: `deploy dev environment`).
2. Open the run in Terraform Cloud.
3. Review the plan: the expected infrastructure result is **No changes**.
4. Select **Confirm and Apply**, even when the plan proposes no AWS changes, so Terraform persists the new state addresses.
5. After the migration has been applied successfully, the instructor deletes the temporary `moved.tf` file and commits a cleanup.
6. Verify that the cleanup run also reports **No changes**.

**Important qualification:** In a shared module or multi-workspace setup, keep `moved` blocks until every relevant workspace has applied the migration; deleting them too early can cause unexpected replacement plans.

## 7. Why this matters

| Concept | Purpose |
|---|---|
| Module | Reuse the blog infrastructure definition |
| Environment directory | Hold deployment-specific entry-point configuration |
| Output | Expose the ALB DNS name |
| Terraform Cloud working directory | Point runs to the new environment configuration |
| `moved` block | Readdress existing state without recreating AWS resources |
| No-change plan | Validate that the refactor preserves deployed infrastructure |

## Key takeaways

- Keep reusable infrastructure in `modules/` and environment entry points in `environments/`.
- Call local modules using a relative `source` path.
- Update Terraform Cloud to run from the new environment directory.
- Use `moved` blocks when refactoring existing resources into modules.
- **Review and apply** the no-change migration plan to persist the state updates.
- The result is a reusable blog module ready to support additional environments such as staging and production.

**Main lesson:** Terraform modules improve reuse, and `moved` blocks let you reorganize configuration without unnecessarily destroying and recreating existing infrastructure.
