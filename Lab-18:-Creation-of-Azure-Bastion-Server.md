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

> Click next, Management, Monitoring and advanced column as it is 

> Click review+create, VM will be created


## Refer screenshots

<img width="1925" height="856" alt="image" src="https://github.com/user-attachments/assets/7cdfc8e6-73c7-4227-a590-7a03f23db5c4" />

<img width="1918" height="842" alt="image" src="https://github.com/user-attachments/assets/1d909912-f1ec-4a06-bc2b-9a1530fe6d78" />

<img width="1032" height="866" alt="image" src="https://github.com/user-attachments/assets/5e34a918-8f6f-4fe2-ba36-539dd46f500a" />

<img width="979" height="733" alt="image" src="https://github.com/user-attachments/assets/2a0928e0-3546-4cce-97fb-c59196c8d440" />

<img width="1063" height="832" alt="image" src="https://github.com/user-attachments/assets/bef42d57-d83b-4786-b029-01a4aa3b951d" />

