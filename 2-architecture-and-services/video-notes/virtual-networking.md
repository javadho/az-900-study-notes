# Azure virtual networking

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure virtual networking — John Savill](https://www.youtube.com/watch?v=aNK0C9Oj2sg&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/virtual-networking/image1.png" width="540" alt="Diagram" />

*A VNet lives in one region, is split into subnets, and connects to the internet, on-premises (VPN or ExpressRoute) and other VNets (peering).*

<img src="images/virtual-networking/image2.png" width="540" alt="Diagram" />

*Two ways for a VNet to reach a PaaS service such as Storage privately.*

## Summary

An Azure virtual network (VNet) is your private network in Azure. It lives in one region, inside a subscription, and stretches across that region's availability zones. You give it an IPv4 address range written in CIDR form (for example 10.0.0.0/16), normally taken from the private RFC 1918 ranges, and you can add an IPv6 range. You then split it into subnets such as 10.0.1.0/24. Azure keeps 5 addresses in every subnet for itself, which is the "−5" on the board. Each subnet can have its own security rules (a network security group) and route table.

There are several ways to connect a VNet . Resources can be reached from the internet through a public IP. Your own network can connect with a VPN gateway, either site-to-site (S2S: a whole office over the internet) or point-to-site (P2S: one laptop). ExpressRoute is a private circuit to Microsoft's edge that doesn't cross the public internet. Its private peering reaches your VNets and its Microsoft peering reaches Microsoft 365 and public PaaS services. Two VNets, even in different regions, can be joined with peering. Finally, a subnet can reach a PaaS service such as a storage account through a service endpoint, or through a private endpoint, which gives the service a private IP inside your subnet.

## AZ-900 exam tips

- A VNet is regional and spans every availability zone in that region. Connecting VNets in different regions is called global VNet peering. Peered VNets' address ranges must not overlap.

- Azure reserves 5 IP addresses in every subnet (the first four and the last). A /24 therefore gives you 251 usable addresses, not 256.

- VPN Gateway vs ExpressRoute: VPN is encrypted traffic over the public internet (S2S for a site, P2S for one device). ExpressRoute is a private, dedicated connection that doesn't use the internet, with more reliable speed and latency.

- ExpressRoute has two peering types on the board: Private peering (to your VNets) and Microsoft peering (to Microsoft 365 and Azure PaaS public endpoints).

- Service endpoint vs private endpoint: a service endpoint lets a subnet reach the service's public endpoint over the Microsoft backbone, and the service's firewall allows that subnet. A private endpoint gives the service a private IP in your VNet, so you can switch its public access off and reach it from peered VNets and on-premises too.

- A VPN gateway can run active-passive (A-P, the default) or active-active (A-A) for higher availability. Gateways live in their own subnet, named GatewaySubnet.
