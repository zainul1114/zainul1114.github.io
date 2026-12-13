---
layout: layouts/tutorial.njk
title: "Installation on Rocky Linux"
permalink: /tutorials/iac/terraform/installation/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# Installation on Rocky Linux

## Install and verify
```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
sudo dnf install -y terraform
terraform version
which terraform
terraform -help
mkdir -p ~/terraform-labs/01-fundamentals
cd ~/terraform-labs/01-fundamentals
```
Use an authorized lab machine. Internet access to the package and provider registries is required.

## Project conventions
`main.tf` holds resources, `variables.tf` inputs, `outputs.tf` outputs, `providers.tf` provider configuration, `versions.tf` constraints, `locals.tf` expressions, and `backend.tf` backend settings. Terraform reads all .tf files in the module together.

## Troubleshooting
If terraform is not found, check PATH and package installation. If init fails, inspect DNS, proxy and trusted CA settings; do not disable TLS verification.
