---
title: "Getting started with Terraform"
description: "Understand Terraform and practice a simple local lab."
category: "Infrastructure as Code"
categoryUrl: "/tutorials/iac/"
layout: layouts/tutorial.njk
permalink: /tutorials/iac/terraform/
tags: ["iac"]
---

## What is Terraform?
Terraform is a declarative infrastructure provisioning tool. Providers manage resources and state tracks their identities.

## Local practice lab
Install Terraform using its official documentation. In an empty directory create `main.tf`:

```hcl
resource "terraform_data" "demo" {
  input = "Azilehub Academy"
}
output "message" {
  value = terraform_data.demo.output
}
```

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
terraform output
terraform destroy
```
Review the plan before approving changes. Keep state and credentials out of Git. This example creates only a local state resource.
