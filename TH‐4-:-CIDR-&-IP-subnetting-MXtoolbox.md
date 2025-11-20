# Step-by-step explanation of CIDR, IP Subnetting, and how to use MXToolbox to verify or calculate network information.

## 1. What is CIDR?

CIDR = Classless Inter-Domain Routing
Used to represent IP address ranges more efficiently.

CIDR Notation Format:
IP_address/Prefix_Length

Examples:

192.168.1.0/24 → 256 IPs

10.0.0.0/16 → 65,536 IPs

172.16.0.0/12 → 1,048,576 IPs

Prefix length tells how many bits are used for the network part of the address.

## 2. IP Subnetting (Simple Explanation)
Goal of subnetting:

Break down a large network (/16, /24, etc.) into smaller networks.

Improve security, control, routing.

## 3. How to Use MXToolbox for CIDR / Subnetting

MXToolbox (mxtoolbox.com) has tools for:

✔ IP Lookup
✔ CIDR / Subnet Calculation
✔ PTR lookup
✔ Blacklist check

## How to Calculate CIDR/Subnet using MXToolbox
Step-by-step:

Go to MXToolbox → SuperTool

Search for:

cidr: 192.168.1.0/24

It immediately shows:

Network ID

Broadcast address

First/Last usable IP

Total IP addresses

IP class

Subnet mask (e.g., 255.255.255.0)

✔ Example Output You’ll See for /24

CIDR: 192.168.1.0/24

Subnet Mask: 255.255.255.0

Network: 192.168.1.0

Broadcast: 192.168.1.255

Hosts: 254 usable

## Using MXToolbox to find subnets (manually)

MXToolbox does not split subnets automatically, but you can:

Step 1:

Calculate manually your new prefix (/26, /27, /28, etc.).

Step 2:

Input each subnet range:

Example:

cidr:192.168.1.0/26
cidr:192.168.1.64/26
cidr:192.168.1.128/26
cidr:192.168.1.192/26


It will display:

Network ID

Usable IPs

Broadcast