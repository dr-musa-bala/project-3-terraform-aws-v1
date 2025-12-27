# Project 3 — AWS EC2 Provisioning with Terraform (Secure + Bootstrapped)

Provision an AWS EC2 instance using Terraform with:
- Security group (SSH + HTTP)
- SSH key pair created from local public key
- Secure SSH access restricted to a single IP (/32)
- `user_data` bootstrap that installs Docker + Docker Compose automatically

This project demonstrates Infrastructure as Code (IaC), secure access patterns, and repeatable server provisioning.

## What this proves
- Terraform workflow: init → plan → apply → verify → destroy
- Security-by-default: restricted SSH via CIDR
- Server bootstrapping with `user_data` (no manual provisioning)
- Operational outputs (public IP + SSH command)

## Files
- `main.tf` — provider, AMI lookup, SG, EC2, key pair, bootstrap
- `variables.tf` — reusable variables (region, instance type, SSH CIDR, key name)
- `outputs.tf` — public IP + SSH command

## Run
> Ensure AWS CLI credentials are configured.

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply

# Get SSH command:
terraform output ssh_command

#Verify Docker on EC2:

docker --version
docker compose version


#Destroy (cost-safe):

terraform destroy

#Security notes

terraform.tfvars is intentionally ignored (contains your IP).

Private key files are ignored and must never be committed.

Recommended SSH CIDR format: YOUR.PUBLIC.IP/32.

#Next enhancements (optional)

Elastic IP

Load balancer + HTTPS

Module structure + environment separation (dev/prod)


---

## 3) Initialize git + commit
If not already a git repo:

```bash
git init
git branch -M main

