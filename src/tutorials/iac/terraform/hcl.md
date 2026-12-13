---
layout: layouts/tutorial.njk
title: "HCL syntax and data types"
permalink: /tutorials/iac/terraform/hcl/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# HCL syntax and data types

HCL uses blocks, labels, arguments and expressions. Strings use quotes, numbers do not, and booleans are true or false.
```hcl
variable "environment" {
  type = string
  default = "dev"
}
variable "servers" {
  type = list(string)
  default = ["web01", "web02"]
}
variable "server_ips" {
  type = map(string)
  default = { web01 = "192.168.10.11" }
}
variable "server" {
  type = object({ name = string, cpu = number, memory = number })
  default = { name = "web01", cpu = 4, memory = 8192 }
}
locals {
  replicas = var.environment == "prod" ? 3 : 1
}
```
## Practice
Run `terraform console` in an initialized lab. Evaluate `upper("azilehub")`, `length(["a", "b"])`, `var.servers[0]` and `local.replicas`. Expected: AZILEHUB, 2, web01 and 1. Exit with `exit`.

## Exercise
Change the environment default to prod and predict the replicas value.
