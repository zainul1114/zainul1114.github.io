---
layout: layouts/tutorial.njk
title: "Terraform fundamentals"
permalink: /tutorials/iac/terraform/fundamentals/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# Terraform fundamentals

## What is Infrastructure as Code?
IaC describes infrastructure in version-controlled configuration instead of manual clicks. Terraform is declarative: you describe the desired result and providers communicate with platform APIs.

| Component | Purpose |
|---|---|
| Core | Builds dependency graph and plans changes |
| Provider | Implements platform API operations |
| Resource | Managed object |
| Data source | Reads existing information |
| State | Maps resource addresses to real objects |
| Backend | Stores state |
| Module | Reusable configuration |

```text
Engineer -> HCL -> Terraform Core -> Provider -> Platform API
                         |
                      State backend
```

Terraform primarily provisions infrastructure; Ansible primarily configures systems. OpenTofu is an alternative IaC engine using HCL.

## Workflow
`init` installs dependencies; `fmt` formats code; `validate` checks configuration; `plan` previews changes; `apply` executes them; `show` inspects state; `destroy` removes managed resources.

## Exercise
Explain why a plan must be reviewed before apply. Answer: a valid configuration can still propose unwanted replacement or deletion.
