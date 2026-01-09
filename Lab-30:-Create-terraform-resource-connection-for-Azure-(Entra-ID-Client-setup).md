# What is Entra ID Client Setup?

In Azure, automation tools (Terraform, CI/CD) authenticate using an Entra ID Application + Service Principal — commonly called a Client.

**Components involved**

> Entra ID App Registration
>         ↓
> Service Principal (identity)
>         ↓
> RBAC Role on Azure Resources
>         ↓
> Client ID + Client Secret

**🧠 Why we need this (core reason)**

Azure does NOT allow infrastructure automation using human login.

So instead of:

Personal email

MFA-based login

Azure uses:

Service Principal (non-human identity)

## ✅ STEP-BY-STEP: Entra ID Client Setup

1️⃣ Create App Registration

Azure Portal → Entra ID → App registrations → New registration

Name: terraform-spoke-client

Supported account type:
Single tenant

Redirect URI: ❌ None

👉 Click Register

2️⃣ Get Client ID & Tenant ID

After registration:

Copy Application (client) ID

Copy Directory (tenant) ID

📌 These never change.

3️⃣ Create Client Secret

Certificates & secrets → New client secret

Description: terraform-secret

Expiry: 6 or 12 months (not “Never”)

⚠️ Copy the value immediately
You will NOT see it again.

4️⃣ Create Service Principal (auto-created)

Once app is registered:

Azure automatically creates a Service Principal

Same name as app

No manual step required.

5️⃣ Assign RBAC Role (MOST IMPORTANT)

Subscription → Access Control (IAM) → Add role assignment

Minimum recommended roles (network)
Contributor
OR
Network Contributor (preferred)


Assign access to: Service Principal

Select: terraform-spoke-client

📌 Without this → Terraform gets 403 errors

🔑 Final credentials you will have
subscription_id
tenant_id
client_id
client_secret

## Screenshots


## for creating client id and client secret
<img width="1918" height="852" alt="image" src="https://github.com/user-attachments/assets/4eff856e-4584-4f51-b99f-aa754c321b03" />

<img width="1939" height="831" alt="image" src="https://github.com/user-attachments/assets/78283b7b-40c0-45e3-a883-0de20c51bf7d" />

<img width="1907" height="877" alt="image" src="https://github.com/user-attachments/assets/58c7a223-f23b-4fbf-afb5-581d1797c42d" />

## client secret creation
<img width="1918" height="910" alt="image" src="https://github.com/user-attachments/assets/54d6de6e-3600-4792-9df6-361bc32e0cb2" />

<img width="1917" height="875" alt="image" src="https://github.com/user-attachments/assets/7c1cc464-4927-4aff-9dfe-561b416617a5" />

<img width="1901" height="868" alt="image" src="https://github.com/user-attachments/assets/5fe21b0a-9619-45a7-86a0-75ebb9bdd66b" />

<img width="1795" height="1016" alt="image" src="https://github.com/user-attachments/assets/9529b53b-ef24-4c98-b33f-0bcaa6a995a8" />

## providing access to user created(am-azureuser)
<img width="1918" height="825" alt="image" src="https://github.com/user-attachments/assets/b4c203df-6b8a-4d00-9da2-326b8bb85e28" />

<img width="1916" height="858" alt="image" src="https://github.com/user-attachments/assets/9cb79758-07fa-4dfb-af3a-09a6c48fd73c" />

<img width="1918" height="863" alt="image" src="https://github.com/user-attachments/assets/1f160c2f-513c-4a2f-9418-7944b957f509" />

<img width="1325" height="850" alt="image" src="https://github.com/user-attachments/assets/c54c541e-26b6-4dd8-9743-86e532ac08f9" />
