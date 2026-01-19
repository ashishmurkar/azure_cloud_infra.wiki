# Safeguard Provider File in Terraform

The Azure provider file contains important information related to authentication and subscription context. Safeguarding this file is important to prevent security risks and configuration mistakes.

The main purpose of safeguarding the provider file is to avoid exposing sensitive identity and access details such as tenant information, subscription details, and service principal credentials. If these values are hard-coded, they can be leaked when code is shared or stored in version control.

## Purpose of Setting Up an (.env) File 

An .env file is used to store environment-specific and sensitive values outside Terraform code.

In Azure, this typically includes values related to identity, subscription context, and region. Keeping these values in an environment file ensures that:

Sensitive information is not exposed in Terraform files

Secrets are not accidentally committed to version control


## Concept of Variables in Terraform 

Variables in Terraform are used to make infrastructure code flexible, reusable, and easy to maintain.

In Azure, many values such as region, resource group names, network address ranges, and subscription-specific details change from one environment to another. Variables allow these values to be supplied externally without modifying the Terraform code itself.

Using variables also reduces duplication and human errors. If a value needs to change, it can be updated in one place rather than across multiple files.

Variables help Terraform code follow best practices by:

Avoiding hard-coded values

Supporting multi-environment deployments

Making designs easier to understand and review

## Screenshots

<img width="1630" height="917" alt="image" src="https://github.com/user-attachments/assets/940b0d50-c273-4953-a5fb-dd805b6aa9fa" />

<img width="1787" height="638" alt="image" src="https://github.com/user-attachments/assets/79f11342-24d0-49ae-bffc-d79b60dfed24" />

<img width="1761" height="1007" alt="image" src="https://github.com/user-attachments/assets/e7a3bc3f-c457-41b4-aebc-ca5da017d9f8" />

<img width="1317" height="612" alt="image" src="https://github.com/user-attachments/assets/4a9296d6-bc88-490c-80c9-a24ef28da685" />

<img width="1142" height="656" alt="image" src="https://github.com/user-attachments/assets/10e3650d-8f62-4d4b-9a13-a1501e4e480d" />
