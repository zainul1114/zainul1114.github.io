---
layout: layouts/tutorial.njk
title: "Data sources"
permalink: /tutorials/iac/terraform/data-sources/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# Data sources

Resources manage objects; data sources read existing information. Create an existing.txt file with `echo "Existing configuration" > existing.txt`.
```hcl
terraform {
  required_providers {
    local = {
      source = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
data "local_file" "existing" {
  filename = "${path.module}/existing.txt"
}
output "existing_content" {
  value = data.local_file.existing.content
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
The output contains Existing configuration. Terraform does not own the input file. If the file is missing, restore it and retry the plan.
