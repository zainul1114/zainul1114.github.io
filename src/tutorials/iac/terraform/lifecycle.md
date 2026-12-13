---
layout: layouts/tutorial.njk
title: "Lifecycle and dependencies"
permalink: /tutorials/iac/terraform/lifecycle/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# Lifecycle and dependencies

References create implicit dependencies. Use depends_on only for dependencies that are not expressed by references.
```hcl
terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
resource "local_file" "first" {
  filename = "${path.module}/first.txt"
  content = "First resource"
}
resource "local_file" "second" {
  filename = "${path.module}/second.txt"
  content = local_file.first.content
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
## Lifecycle options
- create_before_destroy: create replacement first where supported.
- prevent_destroy: reject destructive plans while the rule is present.
- ignore_changes: ignore selected attribute changes.
- replace_triggered_by: replace based on referenced resource changes.

Run `terraform graph` to inspect dependencies. Exercise: explain why the second file depends on the first. Avoid lifecycle rules that conceal unintended drift.
