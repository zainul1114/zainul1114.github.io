---
layout: layouts/tutorial.njk
title: "Variables, outputs and locals"
permalink: /tutorials/iac/terraform/variables/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# Variables, outputs and locals

Inputs make a configuration reusable. Locals name computed expressions; outputs expose results.
## Complete main.tf
```hcl
terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
variable "project_name" {
  type = string
  default = "azilehub"
}
variable "environment" {
  type = string
  default = "dev"
  validation {
    condition = contains(["dev", "test", "prod"], var.environment)
    error_message = "Use dev, test or prod."
  }
}
locals {
  name = "${var.project_name}-${var.environment}"
}
resource "local_file" "config" {
  filename = "${path.module}/${local.name}.txt"
  content = "Environment: ${var.environment}"
}
output "file_path" {
  value = local_file.config.filename
}
```
Create terraform.tfvars:
```hcl
project_name = "azilehub-academy"
environment = "dev"
```

## Run and validate
```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform state list
terraform output
```
Review the plan before approving. Use a separate empty lab directory for each example. When finished, review `terraform plan -destroy` and run `terraform destroy` only for the lab resources.
## Precedence
Defaults < TF_VAR environment variables < terraform.tfvars < terraform.tfvars.json < auto.tfvars files < CLI -var/-var-file arguments.
Try `terraform plan -var="environment=test"`. Try an invalid environment and observe validation failure.
