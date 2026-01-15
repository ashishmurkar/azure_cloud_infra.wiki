<html>
<body>
<!--StartFragment--><html><head></head><body><h1></h1><h2>Objective of this Lab</h2><p>This lab explains <strong>how and why</strong> to safeguard the Terraform provider file, configure environment variables, and use variables while working with <strong>Microsoft Azure</strong>. These practices are essential for <strong>security, reusability, automation, and enterprise-grade Terraform deployments</strong>.</p><hr><h2>1️⃣ Safeguarding the Provider File (AzureRM Provider)</h2><h3>What is the Provider File?</h3><p>The provider file (<code inline="">provider.tf</code>) defines <strong>how Terraform authenticates and communicates with Azure</strong>.</p><p>Example provider block:</p><pre><code class="language-hcl">provider "azurerm" {
  features {}
}
</code></pre><p>Authentication details are <strong>never hardcoded</strong> in this file.</p><hr><h3>Why Safeguard the Provider File?</h3><p>Azure authentication uses sensitive data such as:</p><ul><li><p>Client ID</p></li><li><p>Client Secret</p></li><li><p>Subscription ID</p></li><li><p>Tenant ID</p></li></ul><p>If exposed:</p><ul><li><p>Azure resources can be created or deleted</p></li><li><p>Subscription billing can be misused</p></li></ul><hr><h3>Purpose</h3><blockquote><p>Safeguarding the provider file prevents credential leakage and ensures Terraform code remains safe to store in version control systems.</p></blockquote><hr><h2>2️⃣ Environment File Setup (<code inline="">.env</code>)</h2><h3>What is an Environment File?</h3><p>An environment file stores <strong>Azure authentication values as environment variables</strong>, separate from Terraform code.</p><p>Terraform automatically reads Azure credentials from environment variables.</p><hr><h3>Azure Environment Variables Used by Terraform</h3><pre><code class="language-text">ARM_CLIENT_ID
ARM_CLIENT_SECRET
ARM_SUBSCRIPTION_ID
ARM_TENANT_ID
</code></pre><hr><h3>Purpose</h3><blockquote><p>Environment files separate secrets from infrastructure code and allow secure automation in CI/CD pipelines.</p></blockquote><hr><h2>3️⃣ Concept of Variables in Terraform</h2><h3>What Are Variables?</h3><p>Terraform variables make code <strong>dynamic, reusable, and environment-independent</strong>.</p><p>They are used for:</p><ul><li><p>Resource names</p></li><li><p>Locations</p></li><li><p>SKU sizes</p></li><li><p>Tags</p></li></ul><hr><h3>Variable Declaration (<code inline="">variables.tf</code>)</h3><pre><code class="language-hcl">variable "location" {
  description = "Azure region"
  type        = string
}

variable "resource_group_name" {
  description = "Resource group name"
  type        = string
}
</code></pre><hr><h3>Variable Usage Example</h3><pre><code class="language-hcl">location = var.location
</code></pre><hr><h3>Purpose</h3><blockquote><p>Variables enable reuse of the same Terraform code across multiple Azure environments (Dev, QA, Prod).</p></blockquote><hr><h2>4️⃣ Step-by-Step: Secure Terraform Setup in Azure</h2><h3>Step 1: Create <code inline="">.env</code> File</h3><pre><code class="language-env">ARM_CLIENT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
ARM_CLIENT_SECRET=xxxxxxxxxxxxxxxxxxxxxxxx
ARM_SUBSCRIPTION_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
ARM_TENANT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
</code></pre><hr><h3>Step 2: Load Environment Variables</h3><pre><code class="language-bash">export $(grep -v '^#' .env | xargs)
</code></pre><hr><h3>Step 3: Create <code inline="">provider.tf</code></h3><pre><code class="language-hcl">provider "azurerm" {
  features {}
}
</code></pre><hr><h3>Step 4: Declare Variables (<code inline="">variables.tf</code>)</h3><pre><code class="language-hcl">variable "location" {
  type    = string
  default = "eastus"
}

variable "resource_group_name" {
  type = string
}
</code></pre><hr><h3>Step 5: Use Variables in Resources</h3><pre><code class="language-hcl">resource "azurerm_resource_group" "rg" {
  name     = var.resource_group_name
  location = var.location
}
</code></pre><hr><h3>Step 6: Secure Files Using <code inline="">.gitignore</code></h3><pre><code class="language-gitignore">.env
.terraform/
*.tfstate
*.tfstate.backup
</code></pre><h3>5️⃣ Final Outcome</h3><ul><li><p>Azure credentials are secured using environment variables</p></li><li><p>Provider file contains no secrets</p></li><li><p>Terraform code is reusable and automation-ready</p></li></ul><hr><h2>✅ Summary Table</h2>
Component | Purpose
-- | --
provider.tf | Connects Terraform to Azure securely
.env | Stores Azure credentials securely
variables.tf | Enables reusable infrastructure code
.gitignore | Prevents secret leakage

<hr><p><strong>Lab Status:</strong> ✔ Secure ✔ Enterprise-Ready ✔ Interview-Ready</p></body></html><!--EndFragment-->
</body>
</html>

## Screenshots

<img width="1802" height="563" alt="image" src="https://github.com/user-attachments/assets/52395be8-90f6-4dd1-ac4f-e677fe4fa5a7" />

<img width="1787" height="638" alt="image" src="https://github.com/user-attachments/assets/79f11342-24d0-49ae-bffc-d79b60dfed24" />

<img width="1761" height="1007" alt="image" src="https://github.com/user-attachments/assets/e7a3bc3f-c457-41b4-aebc-ca5da017d9f8" />

<img width="1317" height="612" alt="image" src="https://github.com/user-attachments/assets/4a9296d6-bc88-490c-80c9-a24ef28da685" />

<img width="1142" height="656" alt="image" src="https://github.com/user-attachments/assets/10e3650d-8f62-4d4b-9a13-a1501e4e480d" />
