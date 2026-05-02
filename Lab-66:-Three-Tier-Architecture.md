# 3-Tier Architecture in Azure

A 3-tier architecture in Azure is designed by separating the application into three layers: Web Tier, Application Tier, and Database Tier.

This separation improves security, scalability, and performance.”

## Step-by-Step Azure Implementation

## Create Resource Group

“First, I create a Resource Group to logically organize all Azure resources.”

## Create Virtual Network (VNet)

“Then I create a VNet with separate subnets for each tier.”

Example:

Web subnet → 172.17.1.0/24
App subnet → 172.17.0.0/24
DB subnet → 172.17.2.0/24

<img width="1945" height="770" alt="image" src="https://github.com/user-attachments/assets/7c6ee405-5eb2-46ba-93a4-c0990f4441cd" />


## Create Network Security Groups (NSGs)

“I create NSGs and apply security rules between tiers.”

Example:

Internet → Web Tier → Allow 80/443
Web → App → Allow application port
App → DB → Allow DB port only

<img width="1917" height="662" alt="image" src="https://github.com/user-attachments/assets/50709920-c613-492f-aed7-884c96e30575" />

<img width="1342" height="723" alt="image" src="https://github.com/user-attachments/assets/039e4252-d58d-464e-bc67-82b53aa5ef17" />

<img width="1347" height="712" alt="image" src="https://github.com/user-attachments/assets/3cb9c5c6-b662-4b79-85ed-1a6a5eaba63d" />

<img width="1346" height="746" alt="image" src="https://github.com/user-attachments/assets/5b0973ce-a39f-4db6-a051-939b3ab1b207" />

<img width="1337" height="732" alt="image" src="https://github.com/user-attachments/assets/896b9449-071a-4f47-8d70-60fa14f9a322" />

<img width="1918" height="841" alt="image" src="https://github.com/user-attachments/assets/493e4512-4edf-479e-a67d-2039ae1628d1" />

## Login to app VM via jump server and install the application

<img width="827" height="537" alt="image" src="https://github.com/user-attachments/assets/e329ae7f-9153-4303-a779-0cf68e0a67a7" />

<img width="820" height="401" alt="image" src="https://github.com/user-attachments/assets/b31e4e59-a861-4844-9055-fa5e71b79bf6" />

<img width="822" height="527" alt="image" src="https://github.com/user-attachments/assets/771f2792-671c-4c62-a9f1-6eab10c40f91" />

## Creation of application gateway

click all services---> go to load balencers -----> click on application gateways

<img width="1916" height="771" alt="image" src="https://github.com/user-attachments/assets/00a0c634-72c0-4788-8a78-73de523abe72" />

<img width="976" height="848" alt="image" src="https://github.com/user-attachments/assets/1bd24ec2-3073-48bd-9a54-112e88319b55" />

<img width="1125" height="855" alt="image" src="https://github.com/user-attachments/assets/e3bbeb12-ad7d-4896-bd19-db13305685ef" />

Click on Backend. Click on Add a Backend Pool.

<img width="1917" height="882" alt="image" src="https://github.com/user-attachments/assets/e39ab457-792b-4836-b17a-f1983db57465" />

<img width="1177" height="862" alt="image" src="https://github.com/user-attachments/assets/01a529ac-fe46-4043-86dc-376e6f7d4543" />

click on configuration----> click on add routing rules

<img width="1907" height="866" alt="image" src="https://github.com/user-attachments/assets/28aa2c5d-3d73-4099-9bc4-95047b4b77ed" />

<img width="852" height="847" alt="image" src="https://github.com/user-attachments/assets/16340d80-1d62-4ed9-b725-7d4780826f40" />

Click on Backend Targets. Select Backend Targets.

Click on Add new in Backend Settings.

<img width="852" height="827" alt="image" src="https://github.com/user-attachments/assets/ceeb6508-e449-4abd-9c68-4d9c0f2ea046" />

<img width="852" height="836" alt="image" src="https://github.com/user-attachments/assets/b55c4fb1-3b74-4707-9974-3915eafc8f8e" />

<img width="857" height="832" alt="image" src="https://github.com/user-attachments/assets/ca44c0c9-a0d9-41f8-99c5-b4aa20b558c4" />

<img width="1906" height="878" alt="image" src="https://github.com/user-attachments/assets/c225ce54-ff3e-42ef-be9c-2e8839708409" />

Add Tags and click on Review and Create.

<img width="1918" height="961" alt="image" src="https://github.com/user-attachments/assets/35a3402e-1d64-407f-8231-413b0d569a49" />

<img width="1918" height="837" alt="image" src="https://github.com/user-attachments/assets/cd5c99ad-1cd1-4f38-a171-e965eb7961a9" />

Open the public IP of Loadbalancer in browser. Error Bad Gateway.

<img width="1901" height="1017" alt="image" src="https://github.com/user-attachments/assets/fc58c4e5-c677-40cf-ae20-1b7e94ad459a" />

click on monitoring ----> click on backened health

<img width="1351" height="795" alt="image" src="https://github.com/user-attachments/assets/2b2a1add-70ce-4c02-b6e2-9ca4fd89abbb" />

<img width="1916" height="845" alt="image" src="https://github.com/user-attachments/assets/cddbdd3d-377c-4e36-bf62-e17103ad1671" />

Click on Troubleshoot. Run diagnostics.

<img width="1205" height="837" alt="image" src="https://github.com/user-attachments/assets/3762e108-16a4-4169-a36b-21662bf21a3a" />

<img width="1316" height="462" alt="image" src="https://github.com/user-attachments/assets/320eb3d9-ba26-49fc-a536-84755bdb0bd6" />

<img width="1121" height="737" alt="image" src="https://github.com/user-attachments/assets/4c42227b-0dfe-4522-a66f-7de1dbf4d277" />

Check the firewall of the instance.

<img width="832" height="517" alt="image" src="https://github.com/user-attachments/assets/b6a8a278-b247-41a5-beaf-f452f3e2a0ef" />

<img width="807" height="525" alt="image" src="https://github.com/user-attachments/assets/16d4477d-7e31-4c30-b8b6-05dd45b18625" />

<img width="816" height="517" alt="image" src="https://github.com/user-attachments/assets/4b86f7f4-9511-4c1e-a180-1fa7628bca29" />

<img width="833" height="515" alt="image" src="https://github.com/user-attachments/assets/81a1b988-6d16-49b6-9508-cfdb8edfaf4f" />

<img width="1916" height="821" alt="image" src="https://github.com/user-attachments/assets/e8ace38e-3b61-4a95-ba70-1349ccde929f" />

<img width="1916" height="930" alt="image" src="https://github.com/user-attachments/assets/d49d5f66-3160-4d81-af53-5ea7977f11f4" />

<img width="1911" height="813" alt="image" src="https://github.com/user-attachments/assets/8e19774d-b85c-45da-a8d1-681b8e5c6899" />

