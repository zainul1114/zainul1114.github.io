---
layout: layouts/tutorial.njk
title: "AWS infrastructure"
permalink: /tutorials/iac/terraform/aws/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# AWS infrastructure

## Learning roadmap
Study VPC, subnets, EC2, S3, IAM. Terraform uses the `hashicorp/aws` provider to interact with platform APIs.

## Design exercise
Draw a network, subnet, compute instance and access boundaries. Identify the provider, resource types, variables and outputs. Decide how credentials and remote state will be protected.

## Deployment workflow
Use an authorized sandbox account, short-lived credentials, least privilege and budget controls. Initialize, validate and review a plan before any deployment. Check resource inventory and billing after cleanup.

This is a curriculum outline, not a runnable cloud provisioning lab. Provider authentication and complete resource configurations are reserved for the expanded cloud course.
