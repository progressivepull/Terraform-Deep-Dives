# Terraform: Deploying Environments — Summary

## 1. Overview

After converting the blog infrastructure into a reusable Terraform module, the next step is to deploy a separate **QA environment** alongside development. The lesson uses a new Terraform Cloud workspace, the same GitHub repository, and environment-specific configuration to provision another copy of the infrastructure.

**Learning objectives:**
- Create a Terraform Cloud workspace for QA.
- Configure AWS credentials for the new workspace.
- Avoid AWS resource naming conflicts between environments.
- Reuse the blog module with different environment and network settings.
- Expose and verify the QA load balancer URL.

## 2. Create the QA workspace in Terraform Cloud

1. Open **Workspaces** and choose **New → Workspace**.
2. Select the default project and a **Version Control Workflow**.
3. Choose the **GitHub App** and the existing repository.
4. Set the workspace name to `blog-qa`.
5. Under **Advanced Options**, set the working directory to `environments/qa`.
6. Create the workspace.

The new workspace uses the same source repository but executes Terraform from the QA directory. Each workspace maintains its own state and configuration variables.

## 3. Configure AWS credentials

The new workspace does **not** automatically inherit variables configured in the development workspace. In its variables settings, the instructor adds:

| Environment variable | Purpose | Sensitive setting |
|---|---|---|
| `AWS_ACCESS_KEY_ID` | AWS access key identifier | Not marked sensitive in the lesson |
| `AWS_SECRET_ACCESS_KEY` | AWS secret access key | Marked sensitive |

The instructor also mentions **variable sets** for sharing variables across workspaces, but does not configure them.

> **Security note (additional guidance):** For production use, prefer Terraform Cloud/HCP Terraform dynamic AWS credentials with short-lived identity federation rather than long-lived AWS access keys. Treat both credentials as secrets even if the lesson leaves the access key ID visible.

## 4. Make resource names unique across environments

The existing blog module uses some fixed names, such as `blog`, which can conflict when multiple environments are deployed. Prefix resource names with the environment name:

```hcl
name = "${var.environment.name}-blog"
```

Apply environment-specific naming where appropriate, including the security group, ALB, target group, Auto Scaling Group, and launch template. The VPC already uses the environment name.

The instructor also updates the traffic source attachment configuration to match the environment naming pattern. Its key is a Terraform map key, so it does not necessarily need to be globally unique in AWS.

**Important:** Renaming existing development resources can cause replacement. Review the `blog-dev` workspace plan before applying shared module changes; the lesson primarily demonstrates the QA deployment.

## 5. Add the QA environment directory

The repository structure becomes:

```text
terraform-repository/
├── modules/
│   └── blog/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── environments/
    ├── dev/
    │   ├── main.tf
    │   └── providers.tf
    └── qa/
        ├── main.tf
        ├── providers.tf
        └── outputs.tf
```

Copy the development environment's `main.tf` and `providers.tf` as starting points, then customize the QA module inputs.

## 6. Configure the QA module

Create `environments/qa/main.tf`:

```hcl
module "qa" {
  source = "../../modules/blog"

  environment = {
    name           = "qa"
    network_prefix = "10.1"
  }

  min_size = 1
  max_size = 1
}
```

**Explanation:**
- `source` points to the shared blog module.
- `environment.name` identifies QA and helps distinguish its AWS resources.
- `network_prefix = "10.1"` separates QA's network ranges from development's `10.0` prefix.
- `min_size = 1` and `max_size = 1` configure the Auto Scaling Group to maintain one instance.

The instructor notes that both scaling values can be set to `0` to avoid launching EC2 instances during testing, though other infrastructure may still incur charges.

## 7. Expose the QA application URL

The shared blog module already exposes the ALB DNS name:

```hcl
# modules/blog/outputs.tf
output "environment_url" {
  value = module.blog_alb.dns_name
}
```

Pass that output through from the QA root configuration:

```hcl
# environments/qa/outputs.tf
output "environment_url" {
  value = module.qa.environment_url
}
```

This makes the ALB's DNS name visible in the QA workspace outputs. The same pattern can be added to the development environment.

## 8. Commit, plan, and deploy

1. Commit and push the module naming updates and QA configuration (for example, `Deploy QA`).
2. Open the `blog-qa` workspace in Terraform Cloud.
3. Wait for the VCS-triggered plan; if the first plan does not start, use **New Run**.
4. Investigate and correct any configuration errors, then commit and push again.
5. Review the plan. In the instructor's example, Terraform proposes creating **42 resources**.
6. Select **Confirm and Apply**.
7. When deployment finishes, find `environment_url` under workspace outputs.
8. Open the URL and confirm the default Apache Tomcat page loads from QA.

The instructor encounters a configuration error while setting up the Auto Scaling Group and fixes the syntax before the successful plan. The transcript does not provide enough exact code to reproduce that correction reliably.

## 9. Development vs. QA

| Setting | Development | QA |
|---|---|---|
| Terraform Cloud workspace | `blog-dev` | `blog-qa` |
| Working directory | `environments/dev` | `environments/qa` |
| Shared module | `../../modules/blog` | `../../modules/blog` |
| Environment name | `dev` | `qa` |
| Network prefix | `10.0` | `10.1` |
| Auto Scaling Group size | Existing development settings | Minimum 1, maximum 1 |
| Terraform state | Separate | Separate |

## 10. Key takeaways

- **One reusable module can provision multiple environments** with different input values.
- **Separate Terraform Cloud workspaces** isolate state and workspace settings.
- **Environment-specific resource names** prevent conflicts between deployments.
- **Different network prefixes** keep the example environments on distinct CIDR ranges.
- **Workspace credentials must be configured** for each new workspace or shared through an appropriate mechanism.
- **Outputs make deployments easier to verify**, especially the ALB DNS name.
- The same pattern can be extended to a **production** environment.

**Main lesson:** By separating reusable infrastructure into a module and keeping small environment-specific root configurations, Terraform makes it straightforward to deploy development, QA, and production infrastructure from one repository.
