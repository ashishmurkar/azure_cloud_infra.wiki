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

