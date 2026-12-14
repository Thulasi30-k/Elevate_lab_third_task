This project uses Terraform to create a Docker container automatically.
### Tools Used
- Terraform
- Docker
- Amazon Linux

## Files in this project
- `main.tf` - Terraform code to create the container
- `logs/` - Output logs from Terraform commands
- `README.md` - Project details

## What the code does
1. Downloads the Nginx Docker image.
2. Creates a container named `terraform-nginx-demo`.
3. Opens port 8080 on the host to port 80 in the container.

## Commands used
1. `terraform init` - Setup Terraform
2. `terraform plan` - Preview changes
3. `terraform apply` - Create the container
4. `terraform state list` - Check created resources
5. `terraform destroy` - Delete everything
