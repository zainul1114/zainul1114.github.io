---
layout: layouts/tutorial.njk
title: "Interview preparation"
permalink: /tutorials/iac/terraform/interview/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# Interview preparation

## Questions and answers
1. What is Terraform? A declarative IaC tool using providers.
2. Plan vs apply? Preview vs execute changes.
3. Why state? Map addresses to actual objects.
4. What is drift? Difference between declared and observed infrastructure.
5. count vs for_each? Numeric indexes vs stable keys.
6. Lost state? Recover a backup or reconstruct mappings using import.
7. Module? Reusable group of configurations.
8. Locking? Prevent concurrent state changes where supported.
9. Does sensitive encrypt state? No.
10. Terraform vs Ansible? Provisioning vs primarily configuration management.

## Scenario
A plan proposes deleting a production resource. Do not apply. Investigate configuration changes, state mappings, provider changes and drift; obtain review before proceeding.
