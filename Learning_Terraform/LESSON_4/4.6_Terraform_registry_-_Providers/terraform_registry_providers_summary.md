# Terraform Registry – Providers

## Overview

The Terraform Registry at https://registry.terraform.io/ is a catalog of Terraform providers, modules, and documentation. This lesson focuses on finding providers and using their documentation to configure infrastructure.

## What is a provider?

A Terraform provider is a plugin that connects Terraform to an external API or platform. Providers expose **resources** to manage infrastructure and **data sources** to read existing infrastructure information.

| Provider | Typical use |
|---|---|
| AWS | Manage Amazon Web Services resources |
| AzureRM | Manage Microsoft Azure resources |
| Google | Manage Google Cloud resources |
| Kubernetes | Manage resources within a Kubernetes cluster |
| Docker | Manage supported Docker objects |

## Finding AWS provider documentation

1. Visit https://registry.terraform.io/.
2. Select **Browse Providers** and open the AWS provider.
3. Open **Documentation**.
4. Use the **Filter** search to find `aws_instance`.
5. Review examples, required and optional arguments, exported attributes, and version-specific behavior.

AWS documentation is grouped by AWS service. For example, `aws_instance` appears under EC2, so filtering by resource name is often faster than browsing.

## Resources versus data sources

| Concept | Resource | Data source |
|---|---|---|
| Keyword | `resource` | `data` |
| Purpose | Create and manage an infrastructure object | Read an existing object |
| Example | EC2 instance managed by Terraform | Look up an existing EC2 instance |

Resource example:

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"
}
```

Data source example:

```hcl
data "aws_instance" "existing" {
  instance_id = var.instance_id
}
```

The lesson also recalls the earlier AMI lookup: a data source can filter available images rather than hard-code an AMI identifier.

## Provider trust and selection

The Registry identifies provider publishers and verification information. The instructor suggests beginning with official providers while learning. For any third-party provider, review its maintainer, source code where appropriate, documentation, update history, and compatibility before adopting it.

## Kubernetes example

Kubernetes is not itself a public cloud provider. It can run on self-managed infrastructure or cloud services. Terraform can use the AWS provider to create an Amazon EKS cluster and then use the Kubernetes provider to configure resources inside that cluster. This illustrates how multiple providers can cooperate in one project.

## Key takeaways

1. The Terraform Registry is a primary reference for providers and modules.
2. Providers expose resources and data sources for particular platforms.
3. Search the documentation for exact names such as `aws_instance`.
4. Resources manage objects; data sources read existing information.
5. Provider arguments and capabilities differ, so consult version-specific docs.
6. Evaluate third-party providers before using them.
7. Terraform can manage cloud and non-cloud platforms, including Kubernetes.

## Final summary

**Terraform Registry provider documentation helps developers discover supported infrastructure objects, learn their configuration syntax, and combine multiple platforms in a Terraform project.**

Course: https://www.linkedin.com/learning/learning-terraform-15575129/terraform-registry-providers
