# Steps to create hub spoke connectivity 

> create three resource groups hub, flip_RG (spoke 1), skillup_RG (spoke 2)

> create NSG's for each resource groups created

> create vnets for each RG

> create public subnet for hub vnet and private subnet for spoke vnets

> attache NSGs to respective subnets

> create VM in each RG

> then do peering

## Screenshots

**resource groups**

<img width="1880" height="736" alt="image" src="https://github.com/user-attachments/assets/bc491ebf-9045-44c7-a754-dbfbbd95a019" />

**Vnets**
<img width="1663" height="427" alt="image" src="https://github.com/user-attachments/assets/057508b5-f5d6-4ebb-a30e-18f316464c6b" />

**NSGs**
<img width="1332" height="177" alt="image" src="https://github.com/user-attachments/assets/4ac63dce-12e5-40e0-b125-2aba483cbeef" />

**VMs created**
<img width="1862" height="660" alt="image" src="https://github.com/user-attachments/assets/d760e966-b25c-4a13-91c3-8fd9897f20e8" />

**Peering**
> HUB Vnet Settings

> Peerings
 
> Add

<img width="1918" height="796" alt="image" src="https://github.com/user-attachments/assets/2bd5016a-bd1f-43a9-b8da-114ced02bce2" />

<img width="1058" height="742" alt="image" src="https://github.com/user-attachments/assets/c7312171-e353-4cc8-89bc-e7643393f95f" />

<img width="956" height="467" alt="image" src="https://github.com/user-attachments/assets/b220fb2e-661f-48e0-b38a-11526ae0be00" />

<img width="1120" height="778" alt="image" src="https://github.com/user-attachments/assets/2c4a1f62-323b-4608-b8d1-02f32c8ccc0e" />

<img width="1702" height="867" alt="image" src="https://github.com/user-attachments/assets/0c63430c-7609-4716-99d6-ac76d58c161d" />

<img width="1072" height="550" alt="image" src="https://github.com/user-attachments/assets/49259fb1-c8a4-4e54-97f3-618c542eea30" />

<img width="1170" height="677" alt="image" src="https://github.com/user-attachments/assets/6db07639-5b6f-4c08-a241-75cf6d8b5afa" />

## validation of connectivity through connection troubleshooting

> Go to network watcher

> click on network diagnostic tools

> select connection troubleshoot option

**hub to flip**
<img width="1338" height="822" alt="image" src="https://github.com/user-attachments/assets/82e750f7-37cf-4eed-8831-304013c48f5e" />

<img width="1912" height="791" alt="image" src="https://github.com/user-attachments/assets/91124586-8106-4c2d-bfff-fed0476ba7be" />

**hub to skillup**

<img width="1918" height="816" alt="image" src="https://github.com/user-attachments/assets/94adde48-73d0-4dcf-951f-2fe3463ddcdb" />
