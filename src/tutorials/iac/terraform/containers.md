---
layout: layouts/tutorial.njk
title: "Docker and Kubernetes"
permalink: /tutorials/iac/terraform/containers/index.html
---

[Terraform roadmap](/tutorials/iac/terraform/)

# Docker and Kubernetes

## Docker lab
Use an authorized Docker lab host with port 8085 available.
```hcl
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}
provider "docker" { host = "unix:///var/run/docker.sock" }
resource "docker_image" "nginx" { name = "nginx:alpine" }
resource "docker_container" "nginx" {
  name = "terraform-nginx"
  image = docker_image.nginx.image_id
  ports {
    internal = 80
    external = 8085
    ip = "127.0.0.1"
  }
}
output "url" { value = "http://localhost:8085" }
```

## Run and validate
```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform state list
terraform output
```
Review the plan before approving. Use a separate empty lab directory for each example. When finished, review `terraform plan -destroy` and run `terraform destroy` only for the lab resources.
Before cleanup run `docker ps` and `curl http://localhost:8085`. If the port is occupied choose another unused lab port. Kubernetes is a follow-on topic: namespaces, ConfigMaps, Deployments, Services and limits.
