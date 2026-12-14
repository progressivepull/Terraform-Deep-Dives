# Terraform – Resources (Lesson Summary)

## 1. Overview

**Resources are the fundamental building blocks of Terraform.** They describe the infrastructure Terraform should create and manage. Terraform is declarative: you define **what** infrastructure you want, and Terraform determines **how** to create or update it.

Examples include EC2 instances, S3 buckets, VPCs, subnets, and security groups.

## 2. Providers vs. Resources

| Component | Purpose | Example |
|---|---|---|
| Provider | Connects Terraform to a cloud platform or service | `aws` |
| Resource | Defines a managed infrastructure object | `aws_s3_bucket` |
| Resource type | Specifies the kind of object | `aws_instance` |
| Resource name | Logical identifier within Terraform | `tf_course` |

The AWS provider supplies AWS-specific resource types and arguments. Other providers, such as Azure or Google Cloud, use similar Terraform syntax but different resource types and settings.

## 3. Resource Syntax

```hcl
resource "RESOURCE_TYPE" "RESOURCE_NAME" {
  argument = value
}
```

- `resource` declares a managed object.
- `RESOURCE_TYPE` comes from the provider.
- `RESOURCE_NAME` is a local identifier for references in Terraform.
- The braces contain resource-specific arguments.

## 4. Example: AWS S3 Bucket

```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_s3_bucket" "tf_course" {
  bucket = "tf-course-example-20261211"

  tags = {
    Name        = "Terraform Course"
    Environment = "Learning"
  }
}
```

The bucket name is illustrative; it must be available under AWS S3 naming rules.

## 5. Terraform Name vs. AWS Name

| Name | Example | Purpose |
|---|---|---|
| Terraform logical name | `tf_course` | Used within Terraform configuration |
| AWS bucket name | `tf-course-example-20261211` | Actual bucket name in AWS |
| Terraform resource address | `aws_s3_bucket.tf_course` | Identifies the resource in Terraform |

Logical names can be short and stable even when cloud resource names need globally unique suffixes.

## 6. Referencing Resources

```hcl
aws_s3_bucket.tf_course.id
```

This expression refers to the S3 bucket identifier. References also help Terraform infer dependency order.

## 7. Bucket Privacy and Additional Features

The lesson uses a private S3 bucket. In current AWS provider configurations, access controls are often defined using separate resources rather than an inline `acl = "private"` setting.

For example:

```hcl
resource "aws_s3_bucket_public_access_block" "tf_course" {
  bucket = aws_s3_bucket.tf_course.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

Terraform can also manage S3 versioning, encryption, static website hosting, lifecycle rules, and tags, often with additional resource blocks.

## 8. Key Takeaways

1. Terraform resources describe desired infrastructure.
2. Providers expose cloud-specific resource types.
3. Resources follow a common HCL block structure.
4. A resource has a type, a logical name, and arguments.
5. Logical Terraform names need not match actual AWS names.
6. S3 bucket names must follow AWS uniqueness rules.
7. Resource references help express dependencies.
8. Available arguments depend on the resource and provider version.

## Final Summary

**Terraform resources describe what infrastructure should exist, and providers allow Terraform to manage it through cloud APIs.** Understanding resource types, logical names, arguments, and references is essential for writing reusable infrastructure code.

**Course reference:** [LinkedIn Learning – Resources](https://www.linkedin.com/learning/learning-terraform-15575129/resources)
