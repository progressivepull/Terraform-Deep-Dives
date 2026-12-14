# Terraform – Basic Resource Types

## Overview

This lesson introduces common AWS resources managed with Terraform: S3 storage, virtual networks, security groups, EC2 instances, and Elastic IP addresses. Terraform resource references connect infrastructure components and establish dependencies.

## Resource Types at a Glance

| Terraform resource | AWS service | Purpose |
|---|---|---|
| `aws_s3_bucket` | Amazon S3 | Store objects and files |
| `aws_s3_bucket_website_configuration` | Amazon S3 | Configure static website index and error pages |
| `aws_vpc` | Amazon VPC | Create an isolated virtual network |
| `aws_security_group` | Amazon EC2/VPC | Define a virtual firewall |
| `aws_vpc_security_group_ingress_rule` | Amazon VPC | Define inbound traffic permissions |
| `aws_vpc_security_group_egress_rule` | Amazon VPC | Define outbound traffic permissions |
| `aws_instance` | Amazon EC2 | Provision a virtual server |
| `aws_eip` | Amazon EC2 | Allocate and associate a static public IPv4 address |

## 1. Amazon S3 Buckets

S3 provides object storage. Website settings are managed separately from the bucket in modern AWS provider configurations.

```hcl
resource "aws_s3_bucket" "website" {
  bucket = "replace-with-globally-unique-bucket-name"
}

resource "aws_s3_bucket_website_configuration" "website" {
  bucket = aws_s3_bucket.website.id

  index_document {
    suffix = "index.html"
  }

  error_document {
    key = "error.html"
  }
}
```

The example is not a complete public website configuration: public access, bucket policy, and security settings require additional deliberate setup. Separating website configuration allows it to be changed independently of the bucket, though actual destruction behavior still depends on dependencies and settings.

## 2. Virtual Private Clouds (VPCs)

A VPC is an isolated AWS network. Separate VPCs can help distinguish QA, staging, and production environments, each with its own CIDR address range.

```hcl
resource "aws_vpc" "production" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "production-vpc"
  }
}
```

## 3. Security Groups

Security groups act as virtual firewalls:

- **Ingress** controls incoming traffic.
- **Egress** controls outgoing traffic.
- **CIDR blocks** identify permitted IP ranges.
- In older rule syntax, protocol `-1` denotes all protocols; port values are ignored for this setting.

```hcl
resource "aws_security_group" "web" {
  name   = "web-security-group"
  vpc_id = aws_vpc.production.id
}

resource "aws_vpc_security_group_ingress_rule" "https" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 443
  to_port           = 443
  ip_protocol       = "tcp"
}
```

This opens HTTPS inbound access from the public IPv4 internet. Use a narrower source range when public access is unnecessary. Security group rules can be managed as separate Terraform resources.

## 4. EC2 Instances

An EC2 instance is a virtual server. Its **AMI** determines the base machine image, while **instance_type** determines its compute size.

```hcl
variable "ami_id" {
  type = string
}

resource "aws_instance" "blog" {
  ami           = var.ami_id
  instance_type = "t3.micro"
  tags = {
    Name = "blog"
  }
}
```

The AMI must be supplied separately, either through an input variable or a data source that looks up a suitable image.

## 5. Elastic IPs

An Elastic IP is a public IPv4 address that can be reassigned to another compatible AWS resource.

```hcl
resource "aws_eip" "blog" {
  domain   = "vpc"
  instance = aws_instance.blog.id
}
```

`aws_eip.blog` and `aws_instance.blog` do not conflict because they have different resource types. The instance reference establishes a dependency and lets Terraform update the association when the instance changes. AWS charges for public IPv4 addresses, including Elastic IPs.

## 6. Resource References

Terraform references have the form:

```hcl
resource_type.logical_name.attribute
```

Examples:

```hcl
aws_vpc.production.id
aws_s3_bucket.website.id
aws_instance.blog.id
```

References allow Terraform to determine creation order without hard-coding resource IDs.

## Key Takeaways

1. S3 stores objects and can serve static website content when properly configured.
2. VPCs isolate networks and environments.
3. Security groups control ingress and egress traffic.
4. EC2 instances use AMIs and instance types to define virtual servers.
5. Elastic IPs are static, reassignable public IPv4 addresses.
6. Terraform resource references establish dependencies automatically.
7. Resource names only need to be unique within their resource type and module.
8. Modern AWS provider configurations often use separate resources for S3 website settings and security group rules.

## Final Summary

Terraform's basic AWS resource types form the building blocks for storage, networking, security, compute, and public addressing. By referencing resources from other resources, Terraform coordinates their creation and management.

**Course reference:** https://www.linkedin.com/learning/learning-terraform-15575129/basic-resource-types
