---
title: "Getting started with OpenTofu"
description: "Understand OpenTofu and practice a simple local lab."
category: "Infrastructure as Code"
categoryUrl: "/tutorials/iac/"
layout: layouts/tutorial.njk
permalink: /tutorials/iac/opentofu/
tags: ["iac"]
---

## What is OpenTofu?
OpenTofu is an open-source infrastructure provisioning tool that uses declarative configuration, providers and state.

## Local practice lab
Install OpenTofu from its official documentation. Create `main.tf` in a new directory:

```hcl
resource "terraform_data" "demo" {
  input = "Azilehub Academy"
}
output "message" {
  value = terraform_data.demo.output
}
```

```bash
tofu init
tofu fmt -check
tofu validate
tofu plan
tofu apply
tofu output
tofu destroy
```
Review the plan before approving. Use a separate lab directory and protect state files.
