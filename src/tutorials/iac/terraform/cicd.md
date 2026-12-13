---
layout: layouts/tutorial.njk
title: "CI/CD integration"
permalink: /tutorials/iac/terraform/cicd/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# CI/CD integration

## Workflow
Developer -> pull request -> format -> initialize -> validate -> scan -> plan -> approval -> apply -> verification.

## Local validation commands
```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```
These checks do not deploy infrastructure. In GitHub Actions use a pinned Terraform version and trusted actions, minimal permissions, protected environments and short-lived authentication. Never expose saved plans publicly. Separate validation from authorized deployment.

Tools: TFLint, Checkov, Trivy, Atlantis, OPA and Vault. Exercise: design a pull request pipeline that cannot apply changes without approval.
