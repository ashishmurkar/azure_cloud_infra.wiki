# Azure blob storage

Microsoft Azure Blob Storage is a scalable object storage service used to store unstructured data like images, videos, backups, logs, and documents.

“Azure Blob Storage is an object storage service used to store unstructured data like files, images, and videos. It consists of storage accounts, containers, and blobs, and supports multiple tiers like hot, cool, and archive for cost optimization.”

## Storage Tiers (Very Important 🔥)

🟢 Hot Tier

> Frequently accessed data

> Higher storage cost, lower access cost

🔵 Cool Tier

> Less frequent access

> Lower storage cost

❄️ Archive Tier

> Rarely accessed

> Very cheap storage, high retrieval time

## Steps to create blob storage in Azure

### Install Azure CLI

Login to Flip server and execute the below three commands.
```
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
```
```
sudo dnf install -y https://packages.microsoft.com/config/rhel/8/packages-microsoft-prod.rpm
```
```
sudo dnf install -y azure-cli
```

<img width="955" height="1017" alt="image" src="https://github.com/user-attachments/assets/3a84c112-fc9f-4f65-9fd3-89cd643574ec" />

<img width="912" height="991" alt="image" src="https://github.com/user-attachments/assets/87adb870-63f9-4c58-bb5c-28b6c2743f8b" />

### Create blob storage in console

click All services ---> storage ----> storage accounts

<img width="1943" height="863" alt="image" src="https://github.com/user-attachments/assets/3e3e75fe-9abd-44d6-8390-f36a917b446e" />

<img width="1913" height="792" alt="image" src="https://github.com/user-attachments/assets/9e9dc289-6e6f-41d2-b5e7-91ad86a6ee88" />

> Click on Create.

> Select spoke compute and Storage resource group. 

> Enter name, 

> Select Azure Blob storage, 

> keep primary workload as backup and archives

> keep performance standard,

> keep redundancy as LRS.

<img width="1136" height="882" alt="image" src="https://github.com/user-attachments/assets/e4f1db18-649f-465f-91f2-21f67a96959e" />

> Click on Next. Select Access Tier as Hot(standard), Cool(Infrequent), Cold(Archieve).

<img width="957" height="872" alt="image" src="https://github.com/user-attachments/assets/224a5f18-53a2-4a77-9d9f-2c69737a53e0" />

> Disable the public network access

> select routing preference as microsoft network routing equivalent to service gateway in OCI

<img width="1918" height="862" alt="image" src="https://github.com/user-attachments/assets/5d14134b-5cb9-4f28-b707-93fd19385989" />

<img width="1062" height="485" alt="image" src="https://github.com/user-attachments/assets/d22df6d4-ecaf-45d4-8a46-fbb45c9853b8" />

rest keep as default and click reveiw and create

<img width="1002" height="752" alt="image" src="https://github.com/user-attachments/assets/4a24da53-020c-494c-a942-a0c57a5cc6ce" />

<img width="562" height="620" alt="image" src="https://github.com/user-attachments/assets/9ae055f5-d305-4fe4-86c4-9dea18492c77" />

<img width="651" height="553" alt="image" src="https://github.com/user-attachments/assets/742840a4-65f4-47cc-862f-456a1bbdbcb5" />

<img width="1918" height="507" alt="image" src="https://github.com/user-attachments/assets/644645c9-be73-4629-9874-bdba32c7f68c" />

### creation of private endpoint

> Go to blob storage

> Click on networking

> select private endpoint

> click on create

<img width="1907" height="812" alt="image" src="https://github.com/user-attachments/assets/ddbfe3ab-72fe-42ba-a9b0-6b3649138b02" />

> Select Subscription

> Resource Group 

> Location 

> Enter Name

<img width="1368" height="723" alt="image" src="https://github.com/user-attachments/assets/46949229-55a0-4e5e-b40f-87f52aa121de" />

> Select Blob as Target Sub resource type

<img width="1088" height="882" alt="image" src="https://github.com/user-attachments/assets/fd8ac580-9dbf-4dfe-8455-7514528ca681" />

> Select Virtual Network 

> Select Subnet.

<img width="1214" height="867" alt="image" src="https://github.com/user-attachments/assets/d2b7ced4-ac0d-44b7-bc07-a991528606b0" />


> Select DNS as Yes.

<img width="1014" height="870" alt="image" src="https://github.com/user-attachments/assets/d95d2608-39a3-4b3a-8883-b5b00182f08a" />

> click review and create

<img width="902" height="777" alt="image" src="https://github.com/user-attachments/assets/617002c1-cb7d-4512-8609-461a57eaaaaf" />

<img width="798" height="342" alt="image" src="https://github.com/user-attachments/assets/7d04f448-654c-4875-af6b-d5c9d607e8af" />

<img width="1871" height="643" alt="image" src="https://github.com/user-attachments/assets/620aeacb-befa-4cda-9286-f77fec8b364f" />

<img width="1917" height="703" alt="image" src="https://github.com/user-attachments/assets/04857457-48f3-4844-b333-e461210b7844" />

dns configuration

<img width="1918" height="856" alt="image" src="https://github.com/user-attachments/assets/886aab2e-6946-4669-a656-71733a2a5ab7" />

### Service Account user creation for Blob Storage:

> Go to Microsoft Entra ID.

> Click on Default Directory -> Manage-> App Registrations

<img width="1918" height="880" alt="image" src="https://github.com/user-attachments/assets/720d1c85-43f4-4328-b846-febd4a193334" />

> Click on New Registration. Fill name and select Single Tenant only then click on register

<img width="1918" height="856" alt="image" src="https://github.com/user-attachments/assets/8fb5c3b8-94df-44a6-a233-cd1661e8b96c" />

<img width="1917" height="797" alt="image" src="https://github.com/user-attachments/assets/e64ecd1d-09b7-43ef-bb2d-e50e94c8d62f" />

> Click on Manage -> Certificates and secrets.

<img width="1944" height="777" alt="image" src="https://github.com/user-attachments/assets/6b598cf1-cc19-4201-899e-cfc7c0529460" />

> click on add new client id

<img width="735" height="853" alt="image" src="https://github.com/user-attachments/assets/96640bed-24b1-4017-8ef0-e46e515eac60" />

<img width="1918" height="852" alt="image" src="https://github.com/user-attachments/assets/f59b7753-455b-4747-9d53-547aee81cd37" />

client secret id: 4dee829d-a1ab-470d-8c31-6fdee9e5dbab

client value: PYV8Q~jjDuzc6oIl7Rfe-uJ.43XX.7n.j-ot.bgD

tenant id: d3e63006-cc37-4d44-8cbd-bfc055ff2072

application or client id: 975a977b-2ed5-48d2-b410-5bd417f50379

### Assigning IAM permission to service user to access the blob storage

> Go to Storage accounts -> blob storage -> IAM access.

<img width="1918" height="800" alt="image" src="https://github.com/user-attachments/assets/533930e6-4405-4366-8552-2a861d2295ed" />

> click on add

<img width="1080" height="678" alt="image" src="https://github.com/user-attachments/assets/78583e19-46e1-466a-a32d-745243933381" />

> Click on Add Role Assignment. Search for blob. Select required role like blob data owner.

<img width="1918" height="882" alt="image" src="https://github.com/user-attachments/assets/40f1fb1e-b93b-498a-ab9a-42e2c3e4f955" />

> Click on next---> select members---> search for sa blob user---> select sa user

<img width="1918" height="871" alt="image" src="https://github.com/user-attachments/assets/5331f9eb-29fb-4b77-825b-deedf4a93752" />

> Click next---> review+assign---> click on create

<img width="1917" height="856" alt="image" src="https://github.com/user-attachments/assets/fe16efab-4fac-48ad-a1de-f21609c41361" />

> role added

<img width="1342" height="852" alt="image" src="https://github.com/user-attachments/assets/dd432020-7d84-48c3-ba3b-dd3b41872b2a" />

### Server level authentication of blob storage user

> Login to server. Execute below commands to authenticate the user.

az login --service-principal
-u 975a977b-2ed5-48d2-b410-5bd417f50379 - Application client ID
-p PYV8Q~jjDuzc6oIl7Rfe-uJ.43XX.7n.j-ot.bgD - Client Value
--tenant d3e63006-cc37-4d44-8cbd-bfc055ff2072 - tenant ID
```
az login --service-principal \
  -u 975a977b-2ed5-48d2-b410-5bd417f50379 \
  -p PYV8Q~jjDuzc6oIl7Rfe-uJ.43XX.7n.j-ot.bgD \
  --tenant d3e63006-cc37-4d44-8cbd-bfc055ff2072
```

<img width="825" height="572" alt="image" src="https://github.com/user-attachments/assets/18e59364-2ca4-464e-9888-12d752dd1bd7" />

> Run below command to verify login

```
az account show 
```
<img width="788" height="395" alt="image" src="https://github.com/user-attachments/assets/c27d2b02-447a-4604-a138-9f135859bcb7" />

> Verify DNS resolves to Private endpoint.

```
nslookup flipbs.blob.core.windows.net
```
<img width="1028" height="216" alt="image" src="https://github.com/user-attachments/assets/5da132a5-0e79-4062-b10b-4ea525602266" />

<img width="1918" height="827" alt="image" src="https://github.com/user-attachments/assets/6abe8e1e-3275-4a1d-a0a5-d1cdaf473c04" />


> To see the list of blob containers

```
az storage container list --account-name flipbs --auth-mode login
```
<img width="1067" height="157" alt="image" src="https://github.com/user-attachments/assets/fed05f43-1364-4e9c-9d51-590ac77b5e40" />

as there are no containers created it is showing empty array.

> Create container. Below are commands.

```
az storage container create \
  --account-name flipbs \
  --name mycontainer \
  --auth-mode login
```

<img width="1198" height="312" alt="image" src="https://github.com/user-attachments/assets/ce9e33a2-3a6f-4c26-b1b9-a82d0b35b25f" />

> Create a test file and upload it 

```
echo "Hello from Private VM via Private Endpoint" > test.txt
```

<img width="1078" height="408" alt="image" src="https://github.com/user-attachments/assets/9b566726-5f85-49ab-a85b-3e68a1081c1b" />

> Upload the test file to blob storage by using below command

```
az storage blob upload \
  --account-name flipbs \
  --container-name mycontainer \
  --name test.txt \
  --file test.txt \
  --auth-mode login
```

<img width="1043" height="515" alt="image" src="https://github.com/user-attachments/assets/dc5a4b6c-afcb-4c19-ae4d-1741dfe36813" />

> Download the file, use below command

```
az storage blob download \
  --account-name flipbs \
  --container-name mycontainer \
  --name test.txt \
  --file downloaded-downloadtest.txt \
  --auth-mode login
```

<img width="931" height="922" alt="image" src="https://github.com/user-attachments/assets/aefe7868-7b0a-4a23-bc5f-e09187d4b905" />

<img width="601" height="691" alt="image" src="https://github.com/user-attachments/assets/9e80baf5-baf8-4948-9923-f03694a1428d" />

> Now check in Console if the container is created and also file is uploaded.

> Go to all services -> blob Storage ->go to the flipbs -> Data Storage -> Containers.

<img width="1918" height="800" alt="image" src="https://github.com/user-attachments/assets/2febcc24-1f32-47e7-9e19-0d7154611f4c" />

<img width="1912" height="805" alt="image" src="https://github.com/user-attachments/assets/b0fb9479-ee28-4891-8009-c0136bd105af" />

