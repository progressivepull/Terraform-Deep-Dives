# Terraform: Expanding Your Installation — Summary

## Overview
This lesson expands a Terraform-managed blog application from one EC2 instance to an Application Load Balancer (ALB) and an Auto Scaling Group (ASG). The ASG is configured for manual scaling, not automatic scaling based on load.

## Architecture
HTTP clients → Application Load Balancer → Target Group → EC2 instances managed by Auto Scaling Group.

## 1. Create the Application Load Balancer
- Find the `terraform-aws-modules/alb/aws` module in the Terraform Registry.
- Name the module `blog_alb` and the load balancer `blog`.
- Set `vpc_id = module.blog_vpc.vpc_id` and `subnets = module.blog_vpc.public_subnets`.
- Reuse the existing security group with a list of security group IDs.
- Remove unnecessary access logging and HTTPS redirect examples for this exercise.
- Configure an HTTP listener on port 80 to forward traffic to a target group.
- Set the environment tag to `dev`.

**Note:** The lesson uses HTTP for simplicity. Production applications generally should use HTTPS.

## 2. Create a Target Group
The target group receives traffic forwarded by the ALB. The lesson creates it as a standalone AWS resource, rather than using module-managed target groups.

```hcl
resource "aws_lb_target_group" "blog" {
  name     = "blog"
  port     = 80
  protocol = "HTTP"
  vpc_id   = module.blog_vpc.vpc_id
}
```

The ALB listener references `aws_lb_target_group.blog.arn`. ARN means **Amazon Resource Name**, the identifier used to reference an AWS resource.

## 3. Attach the Initial EC2 Instance
Before creating the ASG, attach the existing blog EC2 instance to the target group:

```hcl
resource "aws_lb_target_group_attachment" "blog" {
  target_group_arn = aws_lb_target_group.blog.arn
  target_id        = aws_instance.blog.id
  port             = 80
}
```

Commit and push the changes, review the Terraform Cloud plan, apply, and confirm that the ALB DNS name opens the application page (Apache Tomcat in the lesson).

## 4. Create an Auto Scaling Group
Find the `terraform-aws-modules/autoscaling/aws` module. The instructor builds a minimal configuration rather than copying the full example.

| Setting | Lesson value | Meaning |
|---|---|---|
| Module name | `blog_autoscaling` | Terraform reference name |
| `name` | `blog` | AWS ASG name |
| `min_size` | `1` | Minimum instance count |
| `max_size` | `2` | Maximum instance count |
| `vpc_zone_identifier` | `module.blog_vpc.public_subnets` | Subnets for launched instances |
| `launch_template_name` | `blog` | Launch template name |
| `instance_type` | Existing EC2 instance type | Instance size |
| `image_id` | Existing EC2 AMI | Machine image |
| `security_groups` | Existing security group ID in a list | Instance network rules |

The instructor does not configure desired capacity explicitly or any load-based scaling policies. Setting `max_size = 1` avoids allowing a second running instance during the exercise.

## 5. Connect the ASG to the Target Group
The ASG manages registration with the target group through its traffic source attachment. A representative module configuration is:

```hcl
traffic_source_attachments = {
  blog = {
    traffic_source_identifier = aws_lb_target_group.blog.arn
    traffic_source_type       = "elbv2"
  }
}
```

Check the input schema of the module version in use; module configuration can change between versions.

## 6. Replace the Standalone Instance
- Copy the AMI, instance type, and security group configuration into the ASG module.
- Remove the original standalone `aws_instance.blog` definition.
- Remove outputs that still reference the deleted standalone instance.
- **Remove `aws_lb_target_group_attachment.blog`**, because the ASG now manages attachment to the target group.
- Commit and push the changes, then review the Terraform Cloud plan and apply.

In the lesson, the first plan fails because the old target group attachment still references the removed EC2 instance. Deleting that attachment and committing the fix resolves the issue.

## 7. Verify in AWS
- Open the ALB DNS address and verify the application still loads.
- In the EC2 console, open **Auto Scaling Groups**.
- Verify the new group, launch template, AMI, and instance configuration.
- The ASG-generated name may contain an AWS-added suffix.

## Key Takeaways
1. **ALB** routes application traffic to healthy targets.
2. **Target groups** connect the ALB to backend instances.
3. **ASG** manages the instance fleet and its target registration.
4. **Launch templates** specify how new EC2 instances are created.
5. **Terraform modules** reduce repeated infrastructure code.
6. **Manual scaling is not load-based automatic scaling**; policies would be needed for automatic scaling in response to load.
7. **Review Terraform plans carefully** when replacing existing resources, because the transition may remove and recreate instances.

**Main lesson:** An ALB and ASG provide the foundation for scaling a Terraform-managed AWS blog beyond one standalone EC2 instance.
