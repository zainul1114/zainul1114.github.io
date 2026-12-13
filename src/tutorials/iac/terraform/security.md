---
layout: layouts/tutorial.njk
title: "Security and best practices"
permalink: /tutorials/iac/terraform/security/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# Security and best practices

## Protect credentials and state
Use least privilege, encrypted state storage, locking, backups, provider constraints, reviewed plans and drift detection. Sensitive output flags redact display but do not encrypt state.

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
*.tfplan
tfplan
.env
.env.*
crash.log
```
Commit .terraform.lock.hcl. Publish only sanitized example variable files. Review staged changes before pushing. Exercise: explain why a saved plan must be treated as sensitive.
