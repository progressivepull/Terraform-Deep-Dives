# Terraform – Updating Code, Variables, and Outputs

## 1. Overview

This lesson demonstrates editing Terraform files in a GitHub repository, committing several changes together, and observing how the GitHub integration automatically triggers a Terraform Cloud run. It introduces input variables and output values.

## 2. Edit the Repository with github.dev

1. Open the course GitHub repository.
2. Open `variables.tf` and choose **Open in github.dev** from the editor dropdown.
3. Use the browser-based editor to change several files before committing.
4. Open the Source Control panel, enter a commit message, and commit all changes together.

**Why use github.dev?** Editing each file separately in GitHub's basic editor can create multiple commits, potentially triggering a Terraform Cloud run for each commit. A single commit keeps the history and run queue cleaner.

## 3. Define an Input Variable in `variables.tf`

Uncomment the existing variable block, which sets the default EC2 instance type to `t3.nano`:

```hcl
variable "instance_type" {
  default = "t3.nano"
}
```

Input variables let Terraform configurations accept values without hard-coding them in every resource.

## 4. Reference the Variable in `main.tf`

Replace the EC2 instance's hard-coded instance type with a variable reference:

```hcl
resource "aws_instance" "web" {
  # Other settings are defined elsewhere in the course code.
  instance_type = var.instance_type
}
```

The syntax `var.instance_type` reads the input variable named `instance_type`. The github.dev editor can suggest variable names with autocomplete.

## 5. Enable Outputs in `outputs.tf`

Uncomment the provided output blocks in `outputs.tf`. The course's outputs expose:

- The **AMI ID** used for the instance.
- The **instance ARN** (Amazon Resource Name), an AWS resource identifier.

Illustrative Terraform output syntax:

```hcl
output "instance_ami" {
  value = aws_instance.web.ami
}

output "instance_arn" {
  value = aws_instance.web.arn
}
```

The exact output names in the course repository may differ. Outputs make selected resource attributes available after a run.

## 6. Commit the Changes

In github.dev:

1. Open **Source Control**.
2. Review changes to `variables.tf`, `outputs.tf`, and `main.tf`.
3. Enter a commit message such as `initial commit`.
4. Commit the changes to the repository branch used by Terraform Cloud.
5. Return to the regular GitHub repository view.

## 7. GitHub Triggers Terraform Cloud

Because the workspace uses a version-control workflow, committing changes to the connected branch triggers a Terraform Cloud run. GitHub may show a pending Terraform Cloud check. Select **Details** to open the corresponding run.

The run shows the branch, commit message, proposed infrastructure changes, and output values.

## 8. Review the Plan and Apply

In the instructor's example, the previously terminated EC2 instance is missing, so Terraform proposes recreating it. Review that:

- The EC2 instance uses the `t3.nano` value from `var.instance_type`.
- The output blocks expose the AMI ID and instance ARN (some values may remain unknown until apply).
- The plan matches the changes you intend to make.

Then choose **Confirm & Apply** to recreate the instance. Applying may incur AWS charges.

## 9. Troubleshooting Queued Runs

If the new run is not visible or is waiting, inspect the Terraform Cloud **Runs** list. A previous run may be blocking the queue. Review the older run and discard it if it is no longer needed; do not discard a run without checking its purpose.

## 10. Key Takeaways

1. `github.dev` enables multi-file edits in a browser.
2. Grouping changes into one commit avoids unnecessary Terraform Cloud runs.
3. `variables.tf` defines reusable input values.
4. `var.instance_type` references the configured instance type.
5. `outputs.tf` exposes useful infrastructure attributes.
6. GitHub commits can automatically trigger Terraform Cloud plans.
7. GitHub checks link back to the associated Terraform Cloud run.
8. Review the plan before applying, especially when Terraform proposes recreating resources.

## Final Summary

**This lesson connects Terraform code changes to automated infrastructure planning.** By defining an input variable, using it in an EC2 resource, enabling outputs, and committing the changes through github.dev, the instructor demonstrates how GitHub and Terraform Cloud work together to plan and apply infrastructure changes.
