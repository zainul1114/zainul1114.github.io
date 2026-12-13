---
layout: layouts/tutorial.njk
title: "Reusable modules"
permalink: /tutorials/iac/terraform/modules/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# Reusable modules

Create modules/config-file/main.tf:
```hcl
terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
variable "filename" { type = string }
variable "content" { type = string }
resource "local_file" "config" {
  filename = var.filename
  content = var.content
}
output "filename" { value = local_file.config.filename }
```
Root main.tf:
```hcl
module "development" {
  source = "./modules/config-file"
  filename = "${path.module}/dev.txt"
  content = "Development environment"
}
module "production" {
  source = "./modules/config-file"
  filename = "${path.module}/prod.txt"
  content = "Production environment"
}
output "development_file" { value = module.development.filename }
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
Expected: two files and addresses under module.development and module.production. Exercise: add a test module and review the plan.
