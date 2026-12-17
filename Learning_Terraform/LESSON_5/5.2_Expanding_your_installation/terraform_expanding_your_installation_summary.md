# Terraform: Expanding Your Installation — Summary
## 1. Overview
This lesson explains how to expand a Terraform-managed AWS application from a single EC2 instance into an infrastructure setup using an Application Load Balancer (ALB) and an Auto Scaling Group (ASG).

The main objective is to prepare the blog application to support multiple EC2 instances while using reusable Terraform Registry modules.
Key learning objectives
- Create an AWS Application Load Balancer using a Terraform module.
- Configure a target group to route HTTP traffic to EC2 instances.
- Attach an existing EC2 instance to the load balancer.
- Create an Auto Scaling Group using a Terraform module.
- Configure minimum and maximum instance counts.
- Use a launch template to provision EC2 instances.
- Connect the Auto Scaling Group to the load balancer.
- Deploy and verify the infrastructure through Terraform Cloud.

## 2. Application architecture
<img src="_media/media/image1.png" style="width:4.0in;height:6.0in" />

## 3. Configuring the Application Load Balancer
The lesson uses the Terraform Registry module:

terraform-aws-modules/alb/aws

The ALB configuration includes the VPC ID, public subnets, security group, HTTP listener, and target group.

Example module configuration (illustrative; exact listener syntax depends on the module version):

```hcl
module "blog_alb" {
  source = "terraform-aws-modules/alb/aws"

  name    = "blog"
  vpc_id  = module.blog_vpc.vpc_id
  subnets = module.blog_vpc.public_subnets

  security_groups = [
    module.blog_sg.security_group_id
  ]

  listeners = {
    blog-http = {
      port     = 80
      protocol = "HTTP"

      forward = {
        target_group_key = "blog"
      }
    }
  }

  tags = {
    Environment = "dev"
  }
}
```
The instructor uses a standalone target group and references its ARN from the listener. The example above demonstrates a module-managed target group pattern; these approaches should not be mixed without adjusting the configuration.
## 4. Creating the target group
A target group identifies the backend resources receiving traffic from the load balancer.

```hcl
resource "aws_lb_target_group" "blog" {
  name     = "blog"
  port     = 80
  protocol = "HTTP"
  vpc_id   = module.blog_vpc.vpc_id
}
```

For the initial single-instance setup, the instructor attaches the existing EC2 instance:

```hcl
resource "aws_lb_target_group_attachment" "blog" {
  target_group_arn = aws_lb_target_group.blog.arn
  target_id        = aws_instance.blog.id
  port             = 80
}
```

This attachment is later removed when the Auto Scaling Group takes over target registration.

## 5. Configuring the Auto Scaling Group
The lesson uses:

terraform-aws-modules/autoscaling/aws

Important settings:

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

The instructor leaves the desired capacity unspecified and does not configure automatic scaling policies based on CPU or traffic.
## 6. Connecting the Auto Scaling Group to the ALB
The Auto Scaling Group uses a traffic source attachment to associate its instances with the target group.

```hcl
traffic_source_attachments = {
  blog = {
    traffic_source_identifier = aws_lb_target_group.blog.arn
    traffic_source_type       = "elbv2"
  }
}
```
With this configuration, the Auto Scaling Group manages target registration instead of relying on an individual EC2 attachment.

## 7. Deployment process
1. Add the ALB module and target group to main.tf.
2. Commit and push the changes to GitHub.
3. Review the Terraform Cloud plan and apply the changes.
4. Verify the ALB DNS address in the AWS Console.
5. Add the Auto Scaling Group module and its launch configuration.
6. Remove the standalone EC2 instance configuration, target attachment, and obsolete instance outputs.
7. Commit and push the updated configuration.
8. Review the new plan and apply it.
9. Confirm that the blog application remains accessible through the ALB DNS address.
The instructor initially encounters a Terraform plan error because the old target group attachment still references the removed EC2 instance. Removing that attachment resolves the problem.

## 8. Important takeaways
- An ALB distributes incoming application traffic to registered targets.
- Target groups connect the load balancer to backend EC2 instances.
- Auto Scaling Groups manage the number of running instances.
- Launch templates define how new EC2 instances are created.
- Terraform modules simplify infrastructure provisioning.
- Replacing a standalone instance with an ASG requires updating references and outputs.
- The lesson configures an ASG capable of manual scaling, not automatic load-based scaling.
Main lesson: Combining Terraform modules, an Application Load Balancer, and an Auto Scaling Group creates a foundation for expanding an AWS application beyond a single manually managed EC2 instance.