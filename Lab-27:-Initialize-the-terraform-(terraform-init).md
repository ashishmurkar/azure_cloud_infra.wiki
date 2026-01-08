# Purpose of terraform init
terraform init is the first and mandatory command in any Terraform project. Its purpose is to prepare the working directory so Terraform can manage infrastructure.

**🔹 What terraform init Does**

Downloads Required Providers

Fetches cloud providers (e.g., oracle/oci) defined in provider.tf

Initializes the Backend

Sets up where Terraform state (terraform.tfstate) will be stored

Default: local machine

Production: remote backend (OCI Object Storage, S3, etc.)

Prepares the Working Directory

Creates the .terraform/ directory

Stores provider plugins and dependency metadata

Validates Module Sources

Downloads Terraform modules if used (local or remote)

🔹 Why terraform init Is Important

Without it, Terraform cannot:

Talk to OCI

Create or modify resources

Run terraform plan or terraform apply

Ensures consistent provider versions

Prevents configuration drift across environments

## Screenshot

<img width="1775" height="1027" alt="image" src="https://github.com/user-attachments/assets/8a13cf07-aa0b-4e3d-b1ee-2799a9f42100" />
