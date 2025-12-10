# Step by step creation of bastion server in Azure

> Login to Azure

> Click Burger menu

> Click All services

> Click on compute

> Select Virtual machine

> Click on create (Virtual machine)

> Select the resource group

> Give VM name : Bation-server

> In availability option select availability zone

> In availability zone select zone 3

> Select security type: standard

> In admin support, in authentication type select password access

> give username and password

> In inbound port rules select none

> click next disks (boot volume): keep as it is

> Click next networking

> Select Virtual network

> Select public subnet

> Select default public IP

> NIC security group select none

> Tick delete publick IP and NIC when VM is deleted

> Load balancing none

> Click next
