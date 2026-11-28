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

## Advanced Ansible Configuration

- Reusable common and nginx roles.
- Multiple plays for preparation, deployment and validation.
- Error handling using block and rescue.
- Centralised variables using group_vars.
- Secure SSH inventory with host key verification.
- Ansible Vault with AES256 encryption for demonstration secrets.
- Automated HTTP response and HTML content validation.

## Running the Playbook

    ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass

The Vault password must be supplied securely and is not stored in Git.

## Validation Results

- Successful tasks: 10
- Failed tasks: 0
- Unreachable hosts: 0
- Changes: 0

The results demonstrate successful deployment and idempotency.

## Troubleshooting

- Resolved reserved environment variable warning.
- Configured explicit Python interpreter.
- Verified SSH connectivity using Ansible ping.
- Verified encrypted Vault variables without exposing secrets.
