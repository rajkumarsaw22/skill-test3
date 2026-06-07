# Terraform Nginx Ubuntu Server

## Resources Created

- Ubuntu 20.04 EC2 Instance (t2.micro)
- Security Group
  - Port 22 (SSH)
  - Port 80 (HTTP)
- Nginx installed using user_data
- Custom HTML page deployed

## Prerequisites

- Terraform installed
- AWS CLI configured

## Commands

Initialize Terraform:

terraform init

Preview changes:

terraform plan

Create resources:

terraform apply

Destroy resources:

terraform destroy

## Access

After apply completes:

http://<PUBLIC_IP>

Expected page:

Welcome to the Terraform-managed Nginx Server on Ubuntu
