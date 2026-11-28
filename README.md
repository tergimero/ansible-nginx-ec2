# Ansible Nginx EC2 Deployment

## Overview
Automated deployment of an Nginx web server
on AWS EC2 using Ansible.

## Infrastructure
- AWS Region: eu-north-1
- Instance type: t3.micro
- Operating system: Ubuntu
- SSH port 22 restricted to My IP
- HTTP port 80 publicly accessible
- SSH key-based authentication

## Deployment
ansible-playbook -i inventory.ini playbook.yml

## Features
- Automated package cache update
- Nginx installation
- Service startup and enablement
- Custom HTML deployment
- Idempotent configuration management

## Validation
The custom website was successfully displayed.
The second playbook execution returned:
ok=5, changed=0, unreachable=0, failed=0.

## Troubleshooting
Ansible displayed a Python interpreter discovery
warning, but all tasks completed successfully.
