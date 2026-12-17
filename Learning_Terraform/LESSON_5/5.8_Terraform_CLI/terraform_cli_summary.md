# Terraform CLI — Lesson Summary

## Overview

Terraform Cloud handled initialization, remote state, collaboration, and running plans throughout the course. The open-source **Terraform CLI** can perform nearly all the same infrastructure operations from a terminal, but you must decide how to manage shared state and team coordination.

## 1. Terraform backends and collaboration

A **backend** determines where Terraform stores state and how operations interact with it.

- **Local backend:** Default option; suitable for individual experimentation, but does not coordinate a team working on the same state.
- **Consul backend:** Uses HashiCorp Consul for state management.
- **Amazon S3 backend:** Stores Terraform state in S3; requires appropriate AWS permissions and configuration.
- **Terraform Cloud integration:** The CLI can also work with Terraform Cloud's managed state and workflows.

**Key point:** When several people work on the same infrastructure, a shared backend and appropriate locking/coordination are important to avoid conflicting changes.

## 2. Getting help in the terminal

```bash
terraform -help | less
terraform plan -help
```

The CLI provides both high-level command listings and detailed help for individual commands. The `less` command makes lengthy output easier to navigate on systems where it is installed.

## 3. Common Terraform CLI commands

| Command | Purpose |
|---|---|
| `terraform init` | Initialize the working directory, backend, providers, and modules. |
| `terraform validate` | Check configuration syntax and internal consistency. |
| `terraform plan` | Preview proposed infrastructure changes. |
| `terraform apply` | Apply planned infrastructure changes. |
| `terraform destroy` | Plan and remove managed infrastructure. |
| `terraform graph` | Generate a resource dependency graph. |
| `terraform state list` | List resource addresses tracked in Terraform state. |
| `terraform state show ADDRESS` | Display detailed state for one tracked resource. |

Example workflow:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

**Caution:** Review plans before applying, especially for replacements or deletions. Destroying resources can be irreversible.

## 4. Viewing plans

Run:

```bash
terraform plan
```

The terminal shows the same kinds of proposed additions, updates, and deletions seen in Terraform Cloud, although the output may be harder to scan. In the lesson, the example plan adds a security group.

To save a plan for later application, a standard CLI option is:

```bash
terraform plan -out=tfplan
terraform apply tfplan
```

This is an additional practical example; the instructor only discusses saving plan output briefly.

## 5. Visualizing dependencies with `terraform graph`

```bash
terraform graph > graph.dot
```

Terraform emits a graph in DOT format. Open it in a compatible visualization tool to inspect relationships between resources and providers.

A graph helps explain why resources must be created in a particular order. For example, an EC2 instance referencing a VPC or subnet depends on that networking configuration. It can also help diagnose missing or unexpected dependencies. Some ordering issues require explicit dependencies in the configuration.

## 6. Inspecting Terraform state

State records Terraform's understanding of managed infrastructure.

List tracked resources:

```bash
terraform state list
```

Inspect one resource:

```bash
terraform state show aws_instance.blog
```

The output may include instance details such as subnet information and IP addresses.

**Important distinction:** State is Terraform's recorded view of resources, not a guarantee that every resource is currently healthy or unchanged outside Terraform.

## 7. Importing existing resources

The instructor describes importing an AWS resource that was created manually so Terraform can begin tracking it.

An import adds a resource to state, but you also need matching Terraform configuration to manage it properly. Otherwise, a subsequent plan may propose removing the resource from management or destroying it, depending on the configuration and workflow.

Always review the plan before applying changes to imported resources.

## 8. Recreating a malfunctioning resource

The lesson demonstrates the older `taint` workflow. Tainting marks a tracked resource for replacement even when Terraform otherwise believes its configuration is correct.

```bash
terraform taint aws_instance.blog
terraform plan
terraform apply
```

In the demonstration, Terraform proposes one resource to destroy and one to add, then recreates the EC2 instance. The instructor also mentions `terraform untaint` to remove the tainted status if replacement is unnecessary.

**Current-practice note:** `terraform taint` is deprecated in modern Terraform. Prefer the explicit replacement option:

```bash
terraform plan -replace="aws_instance.blog"
terraform apply -replace="aws_instance.blog"
```

This makes the intended replacement visible as part of the plan/apply operation.

## 9. Terraform CLI versus Terraform Cloud

| Topic | Terraform CLI | Terraform Cloud |
|---|---|---|
| Interface | Terminal | Web interface and managed workflows |
| Initialization | Run `terraform init` | Handled by the managed run workflow |
| Plans and applies | Run commands locally or in automation | Managed runs and approvals |
| State | Local or configured backend | Managed remote state |
| Collaboration | Depends on backend and workflow | Built-in collaboration features |
| Dependency graph | `terraform graph` | Not the main focus of the course's Cloud workflow |
| State inspection | `terraform state` subcommands | State information in the web interface |

## 10. Key takeaways

1. Terraform CLI can perform nearly all the infrastructure tasks demonstrated using Terraform Cloud.
2. A suitable backend is essential for reliable team collaboration.
3. Built-in `-help` documentation is useful for exploring commands and options.
4. `init`, `validate`, `plan`, `apply`, and `destroy` form the core CLI workflow.
5. `terraform graph` reveals dependency relationships.
6. `terraform state list` and `terraform state show` help investigate tracked resources.
7. Importing a resource requires corresponding configuration and careful plan review.
8. A resource can be deliberately replaced when it is unhealthy even if its state appears correct.

**Main lesson:** The Terraform CLI offers powerful direct control over provisioning, state inspection, dependencies, and resource replacement. Terraform Cloud adds convenience by managing collaboration and backend operations.
