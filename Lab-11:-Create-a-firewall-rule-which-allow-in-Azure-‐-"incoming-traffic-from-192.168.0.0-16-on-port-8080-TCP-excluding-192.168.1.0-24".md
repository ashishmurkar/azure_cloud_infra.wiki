# Allowing incoming traffic from 192.168.0.0/16 on port 8080/TCP excluding 192.168.1.0/24

Azure Network Security Groups (NSGs) have:

Allow rules

Deny rules

So Azure CAN block a specific /24 — unlike OCI.

So we can do it in 2 rules only

## Azure Navigation Flow

**Goal: Add rules in Hub_NSG**

1️⃣ Login
Login to Azure Portal → https://portal.azure.com

2️⃣ Go to All Services
Home → All Services

3️⃣ Go to Networking Category
All Services → Networking

4️⃣ Open Network Security Groups
Networking → Network Security Groups

5️⃣ Select Your NSG
Network Security Groups → Hub_NSG

This opens the NSG overview page.

6️⃣ Open Inbound Security Rules
Hub_NSG → Inbound Security Rules

7️⃣ Add the below two rules

**Rule 1: Add DENY Rule (Highest Priority)**

Inbound Security Rules → Add

Fill:

> **Source: IP Addresses**
> **Source IP: 192.168.0.0/24**
> **Protocol: TCP**
> **Destination Port: 8437**
> **Action: Deny**
> **Priority: 790**
> **Name: Deny-port-8437**


> Click Add

Rule 2: Add ALLOW Rule

Inbound Security Rules → Add

Fill:

> **Source: IP Addresses**
> **Source IP: 192.168.0.0/16**
> **Protocol: TCP**
> **Destination Port: 8437**
> **Action: Allow**
> **Priority: 800**
> **Name: Allow-port-8437**

> Click Add

## Refer the below screenshots for better understanding

<img width="1918" height="852" alt="image" src="https://github.com/user-attachments/assets/a84e2cb8-fea1-492d-b1ec-be22edfdd874" />

<img width="1915" height="756" alt="image" src="https://github.com/user-attachments/assets/5266de94-ebd3-4396-a549-db7ec861c18b" />

<img width="1918" height="806" alt="image" src="https://github.com/user-attachments/assets/e05b4afb-ab3c-4f32-8f59-a6147685cda8" />

<img width="607" height="813" alt="image" src="https://github.com/user-attachments/assets/d4f066af-cab9-4ec8-871c-b0770c43f3ad" />

<img width="1428" height="547" alt="image" src="https://github.com/user-attachments/assets/9e083032-0e45-4187-bfe8-e687fab89202" />

<img width="686" height="827" alt="image" src="https://github.com/user-attachments/assets/21b14fc6-5b6c-47cb-8e73-6ad4f89b079f" />

<img width="1427" height="657" alt="image" src="https://github.com/user-attachments/assets/e61f00c0-6c59-4d33-a7dc-1b91cd3da33e" />


