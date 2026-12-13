---
layout: layouts/tutorial.njk
title: "Providers and first resource"
permalink: /tutorials/iac/terraform/providers/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# Providers and first resource

## First hands-on lab
Create main.tf in an empty directory. The local provider creates a file without a cloud account.
```hcl
terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
resource "local_file" "welcome" {
  filename = "${path.module}/welcome.txt"
  content = "Welcome to Azilehub Academy!"
}
```
`local_file` is the resource type, `welcome` is its local name, and `local_file.welcome` is its address. `path.module` refers to the module directory.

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
## Expected result
```bash
cat welcome.txt
terraform plan
```
The file contains the welcome message; the second plan should report no changes. Change content and plan again; the provider may replace the file. Delete only this lab resource during cleanup.

## Exercise
Change the filename and explain the replacement shown in the plan.
