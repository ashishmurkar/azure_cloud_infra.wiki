# Azure Internet Gateway

Azure uses a system-defined default route to the internet:

0.0.0.0/0 → Internet

This route is automatically created in every VNet and subnet.

So Azure’s “Internet Gateway” is:

✔ Built-in Internet route (no resource created)

The route becomes active only if:

The VM/NIC/Subnet has a Public IP (PIP)

NSG allows outbound traffic

No custom route overrides it

<img width="827" height="818" alt="image" src="https://github.com/user-attachments/assets/3795c581-0dfb-4399-b32f-60aad8891051" />