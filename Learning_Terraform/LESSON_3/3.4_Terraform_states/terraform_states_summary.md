# Terraform States – Lesson Summary

## 1. Overview

Terraform uses a **state file** to track infrastructure resources it manages. State maps Terraform configuration to actual cloud resources and helps Terraform plan subsequent changes.

## 2. What Is Terraform State?

Terraform state is JSON-formatted data that records managed resources and attributes, such as resource IDs, AMI IDs, provider references, and other metadata. With the default local backend, the file is called `terraform.tfstate`.

## 3. Where Is State Stored?

| Environment | State location |
|---|---|
| Terraform CLI (default local backend) | Local `terraform.tfstate` file |
| Terraform Cloud / HCP Terraform | Remotely managed state |
| Terraform with an S3 backend | Configured Amazon S3 bucket |
| Other remote backends | Their configured remote storage |

## 4. Viewing State in Terraform Cloud

1. Open the Terraform Cloud workspace.
2. Select **States**.
3. Open a state version.
4. Inspect managed resource details, including provider and AMI information.
5. Compare previous versions to understand changes between runs.

## 5. How Terraform Uses State

Terraform records the mapping between resources in `.tf` configuration files and actual infrastructure. During planning, it can refresh information using provider APIs, compare the observed infrastructure to the desired configuration, and propose changes.

For example, a configuration might declare an `aws_instance.web` resource. After applying, the state tracks the corresponding AWS instance and its attributes.

## 6. State History and Troubleshooting

Terraform Cloud retains state versions. Reviewing past versions and differences helps investigate unexpected changes, identify when resource attributes changed, and understand the effects of a particular run.

## 7. Configuration vs. State

| Terraform configuration | Terraform state |
|---|---|
| Describes desired infrastructure | Records managed resource identities and attributes |
| Usually written in `.tf` files | JSON-formatted data |
| Edited by developers | Maintained by Terraform |
| Often versioned in Git | Must be stored securely, typically outside Git |

## 8. Security Best Practices

- Restrict access to state and protect it with encryption where supported.
- Use remote state management and versioning when appropriate.
- Do not commit `terraform.tfstate` to public or shared source repositories.
- Avoid manual edits to state JSON.
- Remember that state can contain sensitive values even when Terraform marks outputs or variables as sensitive.

## 9. Key Takeaways

1. State helps Terraform track resources it manages.
2. State data is JSON formatted.
3. Terraform Cloud provides a convenient interface for state history.
4. Terraform uses state and refreshed provider data to plan changes.
5. State versions are useful for troubleshooting.
6. State must be treated as potentially sensitive information.

## Final Summary

**Terraform state connects your desired infrastructure configuration to the real resources Terraform manages.** It enables change planning, resource tracking, and historical troubleshooting.

**Course reference:** https://www.linkedin.com/learning/learning-terraform-15575129/terraform-states
