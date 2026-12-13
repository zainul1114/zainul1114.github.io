---
title: "Getting started with Ansible"
description: "Understand Ansible and practice a simple local lab."
category: "Infrastructure as Code"
categoryUrl: "/tutorials/iac/"
layout: layouts/tutorial.njk
permalink: /tutorials/iac/ansible/
tags: ["iac"]
---

## What is Ansible?
Ansible automates configuration and operational tasks using inventories, modules and YAML playbooks.

## Local practice lab
Install Ansible in a Python virtual environment. Create `playbook.yml`:

```yaml
- name: Local validation
  hosts: localhost
  connection: local
  gather_facts: false
  tasks:
    - name: Display a message
      ansible.builtin.debug:
        msg: Azilehub Academy
```

```bash
ansible-playbook -i localhost, playbook.yml --syntax-check
ansible-playbook -i localhost, playbook.yml
```
This example runs locally without modifying system configuration. For remote automation, use authorized hosts and review changes before execution.
