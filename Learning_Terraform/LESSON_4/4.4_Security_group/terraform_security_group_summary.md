# Terraform – Security Group (Lesson Summary)

## 1. Overview

This lesson creates an AWS security group with Terraform, attaches it to an EC2 blog instance, and verifies web access. A security group is a stateful virtual firewall.

## 2. Retrieve the Default VPC

```hcl
data "aws_vpc" "default" {
  default = true
}
```

`data.aws_vpc.default.id` references an existing default VPC; it does not create one. A default VPC may not exist if it has been deleted.

## 3. Create the Security Group

```hcl
resource "aws_security_group" "blog" {
  name        = "blog"
  description = "Allow HTTP and HTTPS in, allow everything out"
  vpc_id      = data.aws_vpc.default.id
}
```

The Terraform logical name is `blog`, while the `name` argument sets the name visible in AWS.

## 4. Configure Firewall Rules

| Rule | Direction | Protocol | Port | IPv4 range |
|---|---|---|---|---|
| HTTP | Inbound | TCP | 80 | `0.0.0.0/0` |
| HTTPS | Inbound | TCP | 443 | `0.0.0.0/0` |
| All outbound | Outbound | All | All | `0.0.0.0/0` |

The instructor uses `aws_security_group_rule`. The following examples use newer dedicated rule resources, generally preferred for new configurations.

```hcl
resource "aws_vpc_security_group_ingress_rule" "blog_http_in" {
  security_group_id = aws_security_group.blog.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_ingress_rule" "blog_https_in" {
  security_group_id = aws_security_group.blog.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 443
  to_port           = 443
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "blog_everything_out" {
  security_group_id = aws_security_group.blog.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}
```

`0.0.0.0/0` means all IPv4 addresses. `-1` means all protocols. Public HTTP/HTTPS access is suitable only when a website is intended to be public. Allowing port 443 does not itself enable TLS on the server.

## 5. Attach the Security Group to EC2

Add this argument to the existing `aws_instance.blog` resource:

```hcl
vpc_security_group_ids = [aws_security_group.blog.id]
```

Terraform recognizes the reference and orders the dependent operations automatically.

## 6. Deploy and Verify

1. Commit the Terraform changes to GitHub, e.g., `create security group`.
2. Open the corresponding Terraform Cloud run and review the plan.
3. Confirm and apply the changes.
4. In AWS, navigate to EC2 > Instances and select the blog instance.
5. Copy its public DNS name and open it in a browser to check the default webpage.

The EC2 instance must also have a public route/address and a running web service for this test to succeed.

## 7. Key Takeaways

- Security groups filter inbound and outbound traffic and are stateful.
- Data sources read existing resources such as the default VPC.
- Port 80 is HTTP; port 443 is HTTPS.
- Separate Terraform rule resources keep security rules explicit.
- `vpc_security_group_ids` attaches a security group to an EC2 instance.
- Terraform references establish dependencies between resources.
- Review the Terraform plan and avoid unnecessarily broad access.

## Final Summary

Terraform can create a security group, permit HTTP/HTTPS ingress and outbound traffic, associate it with an EC2 instance, and deploy the changes through a GitHub-connected Terraform Cloud workspace.
