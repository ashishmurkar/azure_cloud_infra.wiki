# 🧩 File 1: terraform.tf

**👉 Purpose:**

Defines Terraform version

Declares Azure provider requirement

Locks provider version for stability

**✅ Create terraform.tf**
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.100"
    }
  }
}

**📌 Why this file is important**

> Prevents version mismatch issues

> Ensures same provider version across team

> Mandatory for professional Terraform projects

# 🧩 File 2: provider.tf

**👉 Purpose:**

Configures Azure authentication

Tells Terraform which cloud to talk to

**✅ Create provider.tf**
provider "azurerm" {
  features {}

  subscription_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  client_id       = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  client_secret   = "your-client-secret-here"
  tenant_id       = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
}



**📌 features {} is mandatory for Azurerm provider (even if empty).**

**🔐 Azure Authentication (IMPORTANT)**

Terraform does not store credentials in .tf files.

✔ Recommended (Azure CLI – easiest for learning)

Run once:

az login


**Terraform will automatically use:**

> Subscription

> Tenant

> Logged-in Azure account

**🔍 Verify Azure Subscription**
az account show


If multiple subscriptions:

az account set --subscription "<SUBSCRIPTION_ID>"

**▶️ Initialize Terraform**

From your project folder:

terraform init


You should see:

Initializing provider plugins...
- azurerm v3.x.x installed

## Screenshots

<img width="1787" height="1007" alt="image" src="https://github.com/user-attachments/assets/2ca91558-b89a-45c7-9c68-da4484516e35" />

<img width="1811" height="1020" alt="image" src="https://github.com/user-attachments/assets/a410d776-d066-42ef-892d-3c9c5a39083b" />

<img width="1918" height="487" alt="image" src="https://github.com/user-attachments/assets/40d2f19b-a35d-40e1-9d6a-7c1e602e5218" />

<img width="1921" height="853" alt="image" src="https://github.com/user-attachments/assets/cfc15b0b-e029-41bc-9c08-bb4ea8df9fd2" />

<img width="1916" height="822" alt="image" src="https://github.com/user-attachments/assets/aab8511c-b0ba-4c66-8bb5-a91d97331cea" />

<img width="1790" height="1026" alt="image" src="https://github.com/user-attachments/assets/6d6d9b1d-e695-4cb0-b7bc-e064377c1bcf" />

**for creating client id and client secret**
<img width="1918" height="852" alt="image" src="https://github.com/user-attachments/assets/4eff856e-4584-4f51-b99f-aa754c321b03" />

<img width="1939" height="831" alt="image" src="https://github.com/user-attachments/assets/78283b7b-40c0-45e3-a883-0de20c51bf7d" />

<img width="1907" height="877" alt="image" src="https://github.com/user-attachments/assets/58c7a223-f23b-4fbf-afb5-581d1797c42d" />

**client secret creation**
<img width="1918" height="910" alt="image" src="https://github.com/user-attachments/assets/54d6de6e-3600-4792-9df6-361bc32e0cb2" />

<img width="1917" height="875" alt="image" src="https://github.com/user-attachments/assets/7c1cc464-4927-4aff-9dfe-561b416617a5" />

<img width="1901" height="868" alt="image" src="https://github.com/user-attachments/assets/5fe21b0a-9619-45a7-86a0-75ebb9bdd66b" />

<img width="1795" height="1016" alt="image" src="https://github.com/user-attachments/assets/9529b53b-ef24-4c98-b33f-0bcaa6a995a8" />

**providing access to user created(am-azureuser)**
<img width="1918" height="825" alt="image" src="https://github.com/user-attachments/assets/b4c203df-6b8a-4d00-9da2-326b8bb85e28" />

<img width="1916" height="858" alt="image" src="https://github.com/user-attachments/assets/9cb79758-07fa-4dfb-af3a-09a6c48fd73c" />

<img width="1918" height="863" alt="image" src="https://github.com/user-attachments/assets/1f160c2f-513c-4a2f-9418-7944b957f509" />

<img width="1325" height="850" alt="image" src="https://github.com/user-attachments/assets/c54c541e-26b6-4dd8-9743-86e532ac08f9" />

<img width="1796" height="1010" alt="image" src="https://github.com/user-attachments/assets/0cdd4670-9a83-4bf1-b6ac-1a3d7c3768c5" />

<img width="1801" height="1018" alt="image" src="https://github.com/user-attachments/assets/aa5c1c84-2365-4918-b9ee-243f49961e1a" />

<img width="1807" height="1011" alt="image" src="https://github.com/user-attachments/assets/2af522f4-4c08-409c-a9eb-d6b5ca0fe376" />

<img width="1495" height="717" alt="image" src="https://github.com/user-attachments/assets/b216c1da-2940-446a-abbf-e7f1d8613645" />

