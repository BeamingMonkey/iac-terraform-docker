# Terraform IaC - Local Docker Container

## Objective
Provision an NGINX Docker container using Terraform, and serve a visible HTML page.

## Tools Used
- Terraform
- Docker

## Files
- `main.tf` – Terraform configuration file
- `index.html` – Custom web page to show after container runs
- `execution_logs.txt` – Logs from init, plan, apply, and destroy

## Usage
```bash
terraform init
terraform plan
terraform apply
terraform state list
terraform destroy
