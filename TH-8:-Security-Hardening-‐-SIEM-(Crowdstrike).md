# Security Hardening & SIEM (CrowdStrike)

**1️⃣ What is Security Hardening?**

Security hardening is the process of locking down systems to reduce the attack surface so attackers have fewer ways to get in.

👉 It is preventive security.

**🧱 What We Harden (Layers)**

**1. OS Hardening**

Disable unused services (FTP, Telnet server)

Secure SSH (key-based auth, no root login)

Patch OS regularly

Enable host firewall

Example (Linux):

PermitRootLogin no

PasswordAuthentication no

**2. Network Hardening**

Close unused ports

Restrict SSH to admin IPs

Use private subnets

Cloud mapping:

GCP → Firewall rules

Azure → NSG

OCI → Security Lists / NSGs

**3. IAM Hardening**

Least privilege

MFA enabled

No shared admin accounts

**4. Application Hardening**

Remove default credentials

Patch libraries

Secure configs

**5. Data Hardening**

Encryption at rest & in transit

Secrets stored in Vault / KMS

**🎯 Goal of Hardening**

Prevent attacks before they happen

## What is SIEM?

SIEM (Security Information and Event Management) is a system that:

Collects logs

Correlates events

Detects threats

Generates alerts

**👉 It is detective security.**

**📥 What SIEM Collects**

OS logs

Authentication logs

Network logs

Application logs

Cloud audit logs

## Where CrowdStrike Fits In

🔥 What is CrowdStrike?

CrowdStrike Falcon is primarily an:

EDR (Endpoint Detection & Response)

Next-Gen Antivirus

Threat Intelligence platform

⚠️ CrowdStrike is NOT a traditional SIEM like Splunk, but it integrates with SIEM and provides security telemetry.


<html>
<body>
<!--StartFragment--><h2 data-start="1943" data-end="1984">## CrowdStrike Components (Important)</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Component | Role

-- | --

Falcon Sensor | Lightweight agent on VM

Threat Intelligence | Detects known & unknown threats

Behavioral Analysis | Detects zero-day attacks

EDR | Endpoint investigation

Falcon Data Replicator (FDR) | Sends logs to SIEM

</div></div>
<hr data-start="2258" data-end="2261">
<h1 data-start="2263" data-end="2312"> ##  How CrowdStrike Supports Security Hardening</h1>
<p data-start="2314" data-end="2366">CrowdStrike <strong data-start="2326" data-end="2362">enforces and validates hardening</strong> by:</p>
<p data-start="2368" data-end="2515">✔ Blocking malware<br data-start="2386" data-end="2389">
✔ Detecting suspicious processes<br data-start="2421" data-end="2424">
✔ Preventing ransomware<br data-start="2447" data-end="2450">
✔ Monitoring privilege escalation<br data-start="2483" data-end="2486">
✔ Stopping lateral movement</p>
<p data-start="2517" data-end="2568">📌 Even if hardening fails, CrowdStrike catches it.</p><!--EndFragment-->
</body>
</html>

## CrowdStrike + SIEM Flow (Example)

🔴 Attack Scenario

Attacker gains SSH access

Tries privilege escalation

Executes suspicious binary

🟢 CrowdStrike Action

Detects abnormal behavior

Blocks execution

Generates alert

🟣 SIEM Action

Correlates with:

Failed logins

IAM logs

Network logs

Sends high-severity alert to SOC

## Cloud Example (GCP / OCI / Azure)
Hardening

SSH restricted

Private subnets

IAM least privilege

CrowdStrike

Falcon agent on VMs

Runtime threat detection

SIEM

Cloud audit logs

CrowdStrike alerts

Firewall logs