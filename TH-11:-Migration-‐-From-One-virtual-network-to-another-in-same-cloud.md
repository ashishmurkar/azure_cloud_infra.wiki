# Migration - From One virtual network to another in same cloud  

Migrating resources between virtual networks (VNets) within the same cloud provider (like Azure, OCI, or GCP) is rarely a "lift and shift" button click. Because a resource's identity is often tied to its Private IP, which is bound to a specific subnet, the process requires a calculated sequence to minimize downtime.

## The Ideal Migration Sequence
Here is the step-by-step order to ensure connectivity remains intact while re-organizing these components into Resource Groups.

1. Resource Groups
Before moving anything, create your target Resource Groups.

This ensures that when the app is eventually retired, you can delete the group and everything inside it—including the NSGs and Subnets—disappears cleanly.

2. Virtual Network (VNet) & Subnets
The VNet is the "foundation." In most cloud providers, Subnets are children of the VNet and move with it.

Action: If moving to a new VNet entirely, establish VNet Peering between the old and new immediately to allow "cross-talk" during the migration phase.

Subnet Planning: Ensure the CIDR blocks in the new VNet don't overlap with your on-premises or existing cloud networks.

3. Network Security Groups (NSGs)

Now, address the "Gatekeepers."
Sequence: NSGs should be moved or defined before the Route Tables.

4. Custom Routes (Route Tables / UDRs)
The "Map" of your network traffic.

Dependency: Custom routes (User Defined Routes) often point to a Network Virtual Appliance (NVA) or a Firewall.

Sequence: Update your Route Tables to reflect the NVA locations in the target VNet.

Association: Once the NSGs are in place, associate the Route Tables with your Subnets.

## Deletion of resources after migration

Here is the exact bottom-up deletion sequence:

1. The Workload (Compute & Interface)

Virtual Machines (VMs): Delete the VMs first.

Public IPs: Disassociate and delete any Public IP addresses.

2. The Connectivity (Internal & External)
Clear the paths that connect this network to other entities.

VNet Peerings: Delete any peering connections to other Virtual Networks.

3. The Logical Links (Security & Routing)

You must now "unhook" the policies from the subnets.

Dissociate NSGs: Go to each Subnet and remove the association to its Network Security Group.

Dissociate Route Tables: Remove the association to any Custom Routes  from the subnets.

NSGs & Route Tables: Now that they are no longer associated with a subnet, these objects can be deleted safely.

4. The Foundation (The Network)
Now that the subnets are "naked" (no NSGs, no Routes), you can tear down the structure.

Subnets: Delete the individual subnets.

Virtual Network (VNet): Delete the VNet itself.

5. The Final Cleanup (Governance)

Resource Group: If the Resource Group was dedicated to this network, you can now delete the entire Resource Group to remove any remaining metadata.