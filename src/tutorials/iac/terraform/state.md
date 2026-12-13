---
layout: layouts/tutorial.njk
title: "State management and backends"
permalink: /tutorials/iac/terraform/state/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# State management and backends

State maps resource addresses to actual objects and stores metadata. Terraform compares configuration, state and provider observations to calculate changes.

| Command | Purpose |
|---|---|
| terraform state list | List addresses |
| terraform state show ADDRESS | Inspect resource |
| terraform state pull | Retrieve state |
| terraform plan -refresh-only | Review observed drift |
| terraform import ADDRESS ID | Associate existing resource |
| terraform state mv | Change address |
| terraform state rm | Forget object without deleting it |

## Lab
Return to the first resource lab before cleanup. Run `terraform state list` and `terraform state show local_file.welcome`. Modify welcome.txt manually, then run `terraform plan` to observe drift. Review the proposed repair.

## Backends
Local state is appropriate for individual labs. Remote backends such as S3, Azure Blob and GCS can centralize state. Locking depends on backend configuration. Back up state before migration; never manually edit it or commit it to public Git. State and saved plans can contain secrets.
