# Steps to create NVA in hub

## Enable IP Forwarding on Hub-VM&#39;s Network Interface (console)

> Go to hub server

> click on network setting 

> click on network interface

> click on the IP configuration

> tick enable IP forwarding 

> click on apply

## screenshots

<img width="1908" height="897" alt="image" src="https://github.com/user-attachments/assets/5af6c1aa-ea00-45ea-9f0e-cafd36e069c5" />

<img width="1918" height="917" alt="image" src="https://github.com/user-attachments/assets/af3b30e9-05d4-44a0-b6c7-94a0d1faaed8" />


## Enable IP Forwarding Inside Hub-server

<img width="881" height="533" alt="image" src="https://github.com/user-attachments/assets/9e480f90-3372-4f37-aef9-d8f0ef1c7c89" />

<img width="1140" height="1006" alt="image" src="https://github.com/user-attachments/assets/5e021812-b0e1-4228-b4e9-40f4737bdeac" />

<img width="1092" height="305" alt="image" src="https://github.com/user-attachments/assets/a9c3161f-790b-4550-b9c0-6fb928b373d5" />

## Configure iptables on Hub-server

Accept forwarding from flip to skillup:

sudo iptables -A FORWARD -s 172.17.0.0/24 -d 172.18.0.0/24 -j ACCEPT

2. Accept forwarding from skillup to flip:

sudo iptables -A FORWARD -s 172.18.0.0/24 -d 172.17.0.0/24 -j ACCEPT

3. Allow established connections:

sudo iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT

4. First we have to update the package list:

sudo apt-get update

5. Install iptables-persistent to save rules:

sudo apt-get install iptables-persistent -y

When prompted during installation:

&quot;Save current IPv4 rules?&quot; → Select Yes (press Tab to highlight Yes, then Enter)
&quot;Save current IPv6 rules?&quot; → Select Yes

6. Save the iptables rules:

sudo netfilter-persistent save

## screenshots

<img width="1303" height="1034" alt="image" src="https://github.com/user-attachments/assets/43d683a6-53e5-4d92-a391-64b7a593c71c" />

<img width="1207" height="1007" alt="image" src="https://github.com/user-attachments/assets/d5cb4b54-f691-4832-9426-24a84b673435" />

<img width="1886" height="638" alt="image" src="https://github.com/user-attachments/assets/0925e748-3e97-4f3f-92e7-9d0a21dcd3e6" />

<img width="1776" height="673" alt="image" src="https://github.com/user-attachments/assets/91a95674-8b8c-484a-b4fe-e0c57f139b20" />

<img width="1612" height="997" alt="image" src="https://github.com/user-attachments/assets/a1db5fb9-edd1-4e69-9018-2d37e721cfe3" />

<img width="1254" height="1007" alt="image" src="https://github.com/user-attachments/assets/b7031e43-59cf-4cb8-a6ff-f80aa276d155" />

