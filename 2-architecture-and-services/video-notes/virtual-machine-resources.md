# Azure virtual machine resources

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure virtual machine resources — John Savill](https://www.youtube.com/watch?v=PP5BWZ0cAJo&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/virtual-machine-resources/86c7a1035a7ba864298d81ad15f124a02d464b7a.png" width="540" alt="Diagram" />

*What you actually create when you create a VM. Boxes and \$ marks are from the board; subtitles are added context. Dotted lines = NSG association.*

## Summary

When you create a virtual machine in Azure, you don't get one thing. You get several separate resources, usually placed together in one resource group inside your subscription. The VM itself is the compute (CPU and memory). It always has an OS disk holding the operating system and can have one or more data disks for your files and databases. To talk on a network, it needs a virtual network interface card (vNIC). The vNIC's IP configuration gives it a private IP and can optionally link a public IP address so the VM is reachable from the internet.

The vNIC plugs into a subnet, which is a slice of a virtual network's address range. The virtual network doesn't have to be in the same resource group as the VM. A network security group (NSG) holds allow and deny rules for traffic. It can be attached to the subnet, to the vNIC, or to both. Savill's green \$ signs show what you pay for: the VM's compute, each managed disk and the public IP. The vNIC, the VNet and the NSG themselves are free.

## AZ-900 exam tips

- A VM is a set of resources: VM (compute), OS disk, optional data disks, vNIC, optional public IP, plus a VNet/subnet and usually an NSG. Deleting the VM doesn't automatically delete all of them unless you chose that option, and leftover disks and public IPs keep costing money.

- Stopping the VM from inside Windows/Linux keeps it allocated, so compute is still billed. Stop (deallocate) it in the portal to stop paying for compute. Disks are billed either way.

- An NSG is a basic firewall for Layer 3–4 traffic (allow/deny by IP, port, protocol). It can be associated with a subnet or a network interface (vNIC).

- A resource group is a logical container: resources in it share a lifecycle and permissions, but they can be in different regions, and a VM can use a VNet that lives in another resource group.

- Board vs current Azure: Basic SKU public IPs were retired on 30 September 2025, so new public IPs are Standard SKU (static, closed to inbound traffic unless an NSG allows it). Also, new VNets created after 31 March 2026 use private subnets by default, so a VM without a public IP has no internet access unless you add NAT Gateway or another explicit outbound method.
