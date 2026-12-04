# Azure virtual networks and NSGs

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure virtual networks and NSGs — John Savill](https://www.youtube.com/watch?v=flCoRc1uv9o&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/virtual-networks-and-nsgs/image1.png" width="540" alt="Diagram" />

*A VNet lives in one region, is split into subnets, and connects to the internet, Azure services, a peered VNet and on-premises. Solid = on the board, dashed = added.*

<img src="images/virtual-networks-and-nsgs/image2.png" width="540" alt="Diagram" />

*What goes into an NSG rule. Solid = on the board (subtitles explain), dashed = added exam context.*

## Summary

An Azure virtual network (VNet) is your private network in the cloud. It belongs to a single region and is split into subnets, and resources such as VMs connect to a subnet through their network interface (NIC). From a VNet, resources can reach the internet and other Azure services. A VNet can be peered with another VNet so the two can talk privately over Microsoft's backbone, even across regions. It can also connect to your on-premises network with a site-to-site (S2S) VPN, which is encrypted and runs over the internet, or with ExpressRoute private peering, a dedicated private circuit that doesn't use the public internet.

A network security group (NSG) is a stateful firewall-style filter that allows or denies traffic. You can attach it to a subnet or to a NIC. Savill prefers the subnet, because NSGs on individual NICs quickly get hard to manage. Each rule has a name, a priority (100 to 4096, and lower numbers are checked first), a source and destination (an IP address and port, a service tag, or an application security group), a protocol, a direction and an action. Processing stops at the first rule that matches. Built-in default rules sit at priority 65000 and above and can't be deleted, but you can override them with your own rules at a higher priority (a lower number).

## AZ-900 exam tips

- A VNet is scoped to one region (and one subscription). To connect two VNets, use VNet peering, which also works across regions (global peering).

- Peering is non-transitive. If A is peered with B and B with C, A can't reach C unless A and C are peered too.

- Hybrid connectivity: S2S VPN is an encrypted tunnel over the public internet through a VPN gateway. ExpressRoute is a private, dedicated connection that doesn't go over the internet, so it gives more consistent performance.

- NSGs filter traffic by source/destination IP, port and protocol, and can be attached to a subnet or a NIC. Attaching at the subnet is the recommended, easier-to-manage approach.

- NSG priority runs from 100 to 4096. A lower number means higher priority, and processing stops at the first match. NSGs are stateful, so return traffic for an allowed connection is allowed automatically.

- Service tags (e.g. Internet, VirtualNetwork, Storage) stand in for groups of Microsoft-managed IP ranges. Application security groups (ASGs) let you group VMs by role, like "web servers", and use that group in rules instead of IP addresses.
