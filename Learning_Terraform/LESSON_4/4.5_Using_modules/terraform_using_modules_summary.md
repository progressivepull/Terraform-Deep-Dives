# Terraform – Using Modules

## Overview
Terraform modules group related infrastructure resources into reusable components. A module accepts input variables, manages its internal resources, and exposes selected values through outputs. Every Terraform configuration includes a **root module**; modules called from it are **child modules**.

## Why Use Modules?
- Reuse infrastructure definitions across development, staging, and production.
- Organize complex configurations into manageable units.
- Hide implementation details behind well-defined inputs and outputs.
- Reduce duplication and improve consistency.

## Root and Child Modules
| Type | Meaning |
|---|---|
| Root module | Main Terraform configuration where execution begins. |
| Child module | Reusable configuration called by another module. |
| Local module | Child module stored in a local directory. |
| Remote module | Module obtained from Git, S3, or a registry. |

## Calling a Module
In the root module's `main.tf`:

```hcl
module "web_app" {
  source = "./modules/web_app"

  server_name = "blog"
  web_ami     = var.ami_id
}
```

- `source` specifies where Terraform finds the module.
- `server_name` and `web_ami` are input arguments defined by the child module.

## Declaring Inputs
Inside `modules/web_app/variables.tf`:

```hcl
variable "server_name" {
  type        = string
  description = "Name of the web server"
}

variable "web_ami" {
  type        = string
  description = "AMI ID for the EC2 instance"
}
```

The module uses these values as `var.server_name` and `var.web_ami`.

## Exposing Outputs
Inside `modules/web_app/outputs.tf` (assuming the module declares these resources):

```hcl
output "public_ip" {
  value = aws_instance.web.public_ip
}

output "bucket_name" {
  value = aws_s3_bucket.web.bucket
}
```

The calling module accesses outputs through `module.web_app.public_ip` and `module.web_app.bucket_name`.

Example DNS record in the root module:

```hcl
resource "aws_route53_record" "blog" {
  zone_id = var.zone_id
  name    = "blog.example.com"
  type    = "A"
  ttl     = 300
  records = [module.web_app.public_ip]
}
```

A calling module cannot directly reference arbitrary internal child-module resources. Values needed outside must be declared as outputs.

## Typical Directory Structure

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
└── modules/
    └── web_app/
        ├── main.tf
        ├── variables.tf
        ├── outputs.tf
        └── README.md
```

- `main.tf`: resource declarations and other module logic.
- `variables.tf`: input declarations.
- `outputs.tf`: output declarations.
- `README.md`: purpose, usage, and important assumptions.

These filenames are conventions; Terraform loads all `.tf` files in the module directory. A README is recommended, not required, and input/output documentation can be generated.

## Remote Modules and Versioning
Terraform can load modules from Git repositories, S3, and the Terraform Registry. Pin or constrain module versions for predictable deployments.

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name = "example-vpc"
  cidr = "10.0.0.0/16"
}
```

This is an illustrative registry-module example; consult the selected module version's documentation for required arguments and compatibility.

## Providers in Modules
Prefer configuring provider instances in the root module. Child modules should generally declare their required providers and receive provider configurations from the calling module. Avoid embedding provider configurations in reusable child modules unless specifically necessary.

## Key Takeaways
1. Modules organize multiple resources into reusable infrastructure components.
2. The root module is the entry point for a Terraform configuration.
3. Child modules receive values through input variables.
4. Only declared outputs are exposed to callers.
5. Local and remote module sources are supported.
6. Version constraints help keep remote modules predictable.
7. Provider configuration is generally centralized in the root module.
8. Terraform Registry offers ready-made modules and providers.

## Final Summary
**Terraform modules encapsulate infrastructure logic behind inputs and outputs, enabling consistent reuse across environments while reducing duplication and simplifying maintenance.**

## Course Reference
[LinkedIn Learning – Using Modules](https://www.linkedin.com/learning/learning-terraform-15575129/using-modules)
