---
layout: layouts/tutorial.njk
title: "Capstone project"
permalink: /tutorials/iac/terraform/project/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# Capstone project

## Local infrastructure automation platform
Design a reusable Docker platform with network, NGINX, PostgreSQL, Redis, Prometheus and Grafana modules. Use separate dev/test/prod state and configuration. Begin with the working local-file module and Docker NGINX labs.
```text
modules/network/
modules/nginx/
modules/postgres/
modules/redis/
modules/prometheus/
modules/grafana/
environments/dev/
environments/test/
environments/prod/
```
## Acceptance criteria
Review plan, validate module inputs, verify service health, protect secrets, document cleanup and demonstrate a second no-change plan. This is a capstone design brief; full multi-service configurations are not included.
