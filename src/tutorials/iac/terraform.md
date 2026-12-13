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

<!-- terraform-roadmap -->


<!-- terraform-training-start -->
## Terraform training roadmap

### Phase 1 — Fundamentals

- [Terraform fundamentals](/tutorials/iac/terraform/fundamentals/)
- [Installation on Rocky Linux](/tutorials/iac/terraform/installation/)
- [Providers and first resource](/tutorials/iac/terraform/providers/)
- [HCL syntax and data types](/tutorials/iac/terraform/hcl/)

### Phase 2 — Intermediate

- [Variables, outputs and locals](/tutorials/iac/terraform/variables/)
- [Data sources](/tutorials/iac/terraform/data-sources/)
- [State management and backends](/tutorials/iac/terraform/state/)
- [Reusable modules](/tutorials/iac/terraform/modules/)

### Phase 3 — Advanced

- [Loops, functions and expressions](/tutorials/iac/terraform/expressions/)
- [Lifecycle and dependencies](/tutorials/iac/terraform/lifecycle/)

### Phase 4 — Multi-cloud

- [AWS infrastructure](/tutorials/iac/terraform/aws/)
- [Azure infrastructure](/tutorials/iac/terraform/azure/)
- [GCP infrastructure](/tutorials/iac/terraform/gcp/)
- [OCI infrastructure](/tutorials/iac/terraform/oci/)

### Phase 5 — DevOps integration

- [Docker and Kubernetes](/tutorials/iac/terraform/containers/)
- [CI/CD integration](/tutorials/iac/terraform/cicd/)
- [Security and best practices](/tutorials/iac/terraform/security/)

### Phase 6 — Practical implementation

- [Capstone project](/tutorials/iac/terraform/project/)
- [Interview preparation](/tutorials/iac/terraform/interview/)

<!-- terraform-training-end -->
