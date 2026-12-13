---
layout: layouts/tutorial.njk
title: "OCI infrastructure"
permalink: /tutorials/iac/terraform/oci/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# OCI infrastructure

## Learning roadmap
Study Compartments, VCN, Compute, Object Storage, IAM. Terraform uses the `oracle/oci` provider to interact with platform APIs.

## Design exercise
Draw a network, subnet, compute instance and access boundaries. Identify the provider, resource types, variables and outputs. Decide how credentials and remote state will be protected.

## Deployment workflow
Use an authorized sandbox account, short-lived credentials, least privilege and budget controls. Initialize, validate and review a plan before any deployment. Check resource inventory and billing after cleanup.

This is a curriculum outline, not a runnable cloud provisioning lab. Provider authentication and complete resource configurations are reserved for the expanded cloud course.
