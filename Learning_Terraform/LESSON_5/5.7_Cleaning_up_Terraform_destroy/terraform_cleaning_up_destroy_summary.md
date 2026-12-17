# Terraform: Cleaning Up — Terraform Destroy

## Overview

This lesson demonstrates how to destroy the AWS resources created for the `blog-dev` and `blog-qa` Terraform Cloud workspaces after finishing the course. Cloud resources can continue to incur charges until removed. Terraform configuration remains in GitHub, so the infrastructure can be deployed again later.

## 1. Queue a destroy plan for development

1. Open the `blog-dev` workspace in Terraform Cloud.
2. Go to **Settings → Destruction and Deletion**.
3. Enable **Allow Destroy Plans**, if needed.
4. Select **Queue Destroy Plan** and type `blog-dev` to confirm.
5. If an earlier run is pending, discard it only after checking that it is safe to do so. Resolve any workspace lock from an unfinished run.
6. Review the resulting destroy plan and select **Confirm and Apply**.

In the instructor's example, the plan shows **42 resources to destroy**.

## 2. Disable load balancer deletion protection

The instructor's Application Load Balancers (ALBs) have deletion protection enabled, preventing deletion.

In the AWS Console:

1. Go to **EC2 → Load Balancers**.
2. Select the development ALB, choose **Edit load balancer attributes**, and uncheck **Deletion protection**.
3. Save the changes.
4. Repeat for the QA ALB.

The lesson changes these attributes manually before applying the destroy plans. In other setups, the protection setting may instead be managed through Terraform configuration.

## 3. Destroy the QA environment

Repeat the Terraform Cloud process in the `blog-qa` workspace:

1. Open **Settings → Destruction and Deletion**.
2. Queue a destroy plan and confirm the workspace name.
3. Review the plan and select **Confirm and Apply**.
4. Wait for the run to complete.

## 4. Verify cleanup in AWS

Use the correct AWS region (the instructor uses `us-west-2`). Check that the course resources are gone:

| Resource | Expected result |
|---|---|
| EC2 instances | Terminated |
| Application Load Balancers | Deleted |
| Auto Scaling Groups | Removed |
| Target groups | Removed |
| Development and QA VPCs | Deleted |

The lesson particularly emphasizes verifying **EC2 instances** and **load balancers**, because leaving resources running can create charges. Check other billable resources and the AWS billing console as appropriate.

## 5. Troubleshooting

- **Pending run or locked workspace:** Resolve or discard the earlier run safely before proceeding.
- **Deletion protection:** Disable ALB deletion protection before Terraform attempts deletion.
- **Long deletion times:** VPC and dependent resource cleanup can take several minutes.
- **Timeouts or dependency problems:** Review errors and retry the destroy run if appropriate.
- **Manual deletion:** The instructor notes that manually removing resources in the AWS Console can be useful for a small training stack. If you do this, reconcile Terraform state and verify that nothing billable remains.

## 6. Optional workspace deletion

After confirming that no infrastructure remains, you can optionally delete the empty `blog-dev` and `blog-qa` Terraform Cloud workspaces. This is separate from destroying AWS resources. Keep the GitHub Terraform code if you want to redeploy later.

## Key takeaways

- Terraform can destroy infrastructure without deleting the configuration code.
- A destroy plan must be reviewed and applied; queuing the plan alone does not delete resources.
- ALB deletion protection can block resource destruction.
- Cleanup can take time, especially for VPCs and dependent resources.
- Always verify cleanup in the correct AWS region to avoid unnecessary costs.
- Removing an empty Terraform Cloud workspace is optional.

**Main lesson:** Use Terraform Cloud destroy plans to clean up unused AWS environments, then verify the resources are actually gone while retaining the Terraform code for future deployments.
