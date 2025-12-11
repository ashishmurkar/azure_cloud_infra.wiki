# Comparative analysis between HLD and LLD

# 🔵 HLD (High-Level Design)

**Purpose: Show the overall architecture.**

**Audience: Managers, architects, clients.**

## What HLD Contains

> Big picture (end-to-end architecture)

> Major components (VNet, Subnets, Load Balancer, VM tiers)

> Regions and availability zones

> Traffic flow (how components talk)

> Connectivity (VPN, ExpressRoute)

> Security zones (public vs private)

> High availability & scalability

> DR overview

## HLD Focus:

> WHAT the system will contain.

**HLD Example**
- VNet with public & private subnets

- Application Load Balancer

- VM Scale Set

- Azure SQL Database

- Traffic flow from user → ALB → App VMs → DB

> Tools

-Visio

-Draw.io

-Lucid chart

-Azure Architecture Center icons

# 🟢 LLD (Low-Level Design)

**Purpose: Show detailed, technical implementation.**
**Audience: Engineers who build the system.**

## What LLD Contains

> Subnet CIDRs

> Routing tables

> NSGs / Firewall rules

> Naming conventions

> IP addresses of components

> Ports, protocols, security rules

> VM size/type

> Storage SKUs

> IAM roles, groups, policies

> Monitoring setup

> Backup policies

> LLD Focus:

> HOW the system will be built.

**LLD Example**
VNet: 10.0.0.0/16  
subnet-public-app: 10.0.1.0/24  
subnet-private-db: 10.0.2.0/24  

NSG inbound:  
- Allow 443 from Internet to LB  
- Allow 1433 from app-subnet to DB  

VM size: Standard B2s  
OS disk: Premium SSD P10

## 🟡 Example: Azure HLD vs LLD
HLD

1 Hub VNet (East US)

2 spoke VNets

App tier + DB tier

Azure Firewall

Azure Front Door

Traffic flow overview

LLD

Hub VNet → 10.0.0.0/16

Spoke1 → 10.1.0.0/16

Subnet-app → 10.1.1.0/24

Route table entries

VM sizes (B2ms)

NSG rules with port numbers

Azure Firewall rule collections

Bastion subnet CIDR: 10.0.254.0/27  
