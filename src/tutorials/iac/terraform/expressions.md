---
layout: layouts/tutorial.njk
title: "Loops, functions and expressions"
permalink: /tutorials/iac/terraform/expressions/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# Loops, functions and expressions

## count versus for_each
Numeric indexes identify count instances; stable keys identify for_each instances.
```hcl
terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
resource "local_file" "numbered" {
  count = 3
  filename = "${path.module}/server-${count.index + 1}.txt"
  content = "Server ${count.index + 1}"
}
resource "local_file" "named" {
  for_each = { web01 = "Web", db01 = "Database" }
  filename = "${path.module}/${each.key}.txt"
  content = each.value
}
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
Expected: five files. Remove db01 and review which address is destroyed.

## Functions
Practice in terraform console: `length([1,2])`, `join(",", ["a","b"])`, `merge({a=1},{b=2})`, `toset(["a","a"])`. Other useful functions include lookup, split, flatten, try, jsonencode, yamlencode and templatefile.
