# NAT Gateway in Azure

NAT Gateway in Microsoft Azure is a managed outbound internet connectivity service that allows resources in a private subnet to access the internet securely without exposing them to inbound traffic.

## Steps to create Nat gateway

> Login to Bastion server. Then SSH into the Flip Server.

> Since in azure for oracle linux i hav ecreated username and password. Enter below command ssh username@ eg:
ssh flipuser@172.17.0.5 Then enter password when prompted.

<img width="840" height="526" alt="image" src="https://github.com/user-attachments/assets/95ef8733-8596-47dd-872d-d157fd403e93" />

## Steps to Create Nat Gateway

> Click on All Services ---> Click on Networking ----> Click on Nat Gateway

<img width="1928" height="810" alt="image" src="https://github.com/user-attachments/assets/cad12b28-9b37-44c3-850a-ba225b5e0439" />

<img width="1917" height="816" alt="image" src="https://github.com/user-attachments/assets/466c9a17-34cf-4780-ac50-67d6db651719" />

select RG of spoke, give proper name

<img width="1912" height="876" alt="image" src="https://github.com/user-attachments/assets/521cd9ab-8845-4b87-969c-490451b4a3a1" />

click on outbound ip, click add public ip and select new public ip

<img width="1942" height="867" alt="image" src="https://github.com/user-attachments/assets/270e9b5c-b558-4bec-9826-c14d8f79348b" />

<img width="1016" height="862" alt="image" src="https://github.com/user-attachments/assets/d0df006e-0df5-4c59-98d4-84885e7a68a1" />

select vnet and subnet

<img width="1917" height="877" alt="image" src="https://github.com/user-attachments/assets/f6378a1d-2b33-44d3-9443-ed21f2a2a07b" />

click next and give tags and review and create

<img width="748" height="882" alt="image" src="https://github.com/user-attachments/assets/a696b2fd-b7e4-48b2-9361-267a29499f29" />

<img width="1918" height="602" alt="image" src="https://github.com/user-attachments/assets/ccf85b58-c68f-4f7f-92ed-cc60a78e8ae2" />

## steps to attach Nat gateway to the subnet

Go to Virtual Network ---> Open flip_vnet ---> Click on settings ---> Click on Subnets. Click on flip_pvt_subnet. 

In Security, In NAT Gateway, we can see flip-ngw, select and save it

<img width="1903" height="878" alt="image" src="https://github.com/user-attachments/assets/cf68cdf2-dc61-4d46-95f4-50a9f0e00b48" />

now login to flip server and try to download a software

<img width="842" height="537" alt="image" src="https://github.com/user-attachments/assets/74049855-4cc0-4954-9fbd-8f68e8401cc1" />

<img width="882" height="545" alt="image" src="https://github.com/user-attachments/assets/27bd6c44-ca08-4f7b-bdc8-36c31bc5dd68" />

Natgateway working successfully
