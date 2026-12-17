# Terraform – First Terraform Run

## Overview
This lesson demonstrates how to apply a Terraform plan, deploy an AWS EC2 instance, verify it in the AWS Console, and detect infrastructure drift after manually deleting the instance.

## 1. Apply the Terraform Plan
1. Open the planned run in Terraform Cloud (HCP Terraform).
2. Select **Confirm and Apply**.
3. Optionally add a comment describing the reason for the change.
4. Select **Confirm Plan** and wait for the apply to finish.

Terraform Cloud records run history and can provide an audit trail. There may be a brief opportunity to cancel a run before changes begin.

## 2. Understand AWS Costs
The instructor estimates the example EC2 instance costs around **$5 per month**. Actual charges vary by region, instance type, storage, and runtime. Applying a plan may create billable resources.

## 3. Verify the Instance in AWS
1. Sign in to the AWS Management Console.
2. Open **EC2 → Instances**.
3. Select the region **US West (Oregon), `us-west-2`**, used by the course configuration.
4. Find the provisioned instance and inspect its status, public IP address, and public DNS name.

The instance may have a public IP and DNS name without being accessible from a browser: required inbound ports have not yet been opened.

## 4. Manually Terminate the Instance
1. In **EC2 → Instances**, select the instance.
2. Choose **Terminate instance** and confirm.
3. In this example, the associated EBS root volume is also deleted because its delete-on-termination setting is enabled.
4. Wait for the instance to finish terminating.

**Caution:** Avoid changing Terraform-managed infrastructure manually in production. Such changes can cause drift.

## 5. Detect Infrastructure Drift
**Drift** is a difference between the actual infrastructure and the configuration/state Terraform expects.

In the lesson, Terraform created an EC2 instance, the instructor deleted it in AWS, and a new Terraform plan detected that the instance was missing. Terraform then proposed creating it again to match the desired configuration.

## 6. Start Another Run
1. Return to the Terraform Cloud workspace and open **Runs**.
2. Select **Actions → Start New Run**.
3. Review the plan after Terraform refreshes its understanding of AWS resources.
4. Choose **Confirm and Apply** to recreate the EC2 instance, or **Discard Run** to abandon the proposed changes.

Discarding the run does **not** remove the Terraform code or its declared desired infrastructure.

## 7. Plan vs. Apply

| Operation | Purpose | Changes AWS infrastructure? |
|---|---|---|
| `terraform plan` | Preview proposed changes | No |
| `terraform apply` | Execute approved changes | Yes |
| Discard run | Cancel the proposed run | No |

## 8. Workflow

```text
Terraform Plan
      ↓
Confirm and Apply
      ↓
EC2 Instance Created
      ↓
Manually Terminate Instance in AWS
      ↓
Start New Terraform Run
      ↓
Terraform Detects Missing Instance
      ↓
Apply to Recreate / Discard Run
```

## 9. Key Takeaways
- Applying Terraform plans can incur AWS charges.
- Terraform Cloud records runs and supports comments.
- Check the AWS region when looking for resources.
- Public IP and DNS alone do not guarantee browser access.
- Manual AWS changes can cause Terraform drift.
- A new plan can detect missing resources and propose replacements.
- Applying the new plan recreates the missing instance; discarding it does not.

## Final Summary
Terraform can provision AWS resources and detect when those resources no longer match the declared configuration. This lesson demonstrates creating an EC2 instance, deleting it outside Terraform, and using a subsequent run to propose restoring it.

**Source:** [LinkedIn Learning – First Terraform Run](https://www.linkedin.com/learning/learning-terraform-15575129/first-terraform-run)
