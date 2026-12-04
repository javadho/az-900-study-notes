# Private endpoints vs service endpoints

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Private endpoints vs service endpoints — John Savill](https://www.youtube.com/watch?v=bPNkXwRFsek&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/private-vs-service-endpoints/image1.png" width="540" alt="Diagram" />

## Summary

A public endpoint is the service's publicly addressed network endpoint—not automatic permission for everyone. Whether internet clients can reach it depends on the account's public-network setting and firewall rules, and they still need authorization. With a service endpoint, enable it on subnet SUB1 and add that subnet as an allowed network rule on the storage account. Requests still target the storage account's public endpoint, but Azure identifies the source subnet and routes the service traffic over its backbone. Use this when you want subnet-based firewall control and are comfortable keeping the public endpoint enabled.

A private endpoint (PE1) creates a network interface in your subnet with a private IP, linked through Azure Private Link to the storage account. For clients to use it, the storage account's usual DNS name must resolve to that private IP, and the clients need a network route to it. That can include the same VNet, a peered VNet (VNET2), or on-premises networks connected by site-to-site VPN or ExpressRoute, when DNS and routing are configured. Use this when you want private-IP connectivity to the service. The public endpoint remains separate and stays enabled unless you disable public network access.

## AZ-900 exam tips

- Service endpoint: the service keeps its public endpoint; enable it on each source subnet and allow those subnets in the service's network rules. Private endpoint: the selected service gets a private IP in your VNet; clients use it through private DNS and routing.

- A service endpoint's subnet identity applies only to that Azure subnet; it does not extend to peered VNets or on-premises. Those networks may still reach a public endpoint if its network rules allow them, or use a private endpoint when private routing and DNS are configured.

- Want the public endpoint completely off? Set up and test the private endpoint, DNS, and connectivity your clients need, then disable public network access on the storage account. Creating a private endpoint does not switch the public endpoint off by itself.

- Private endpoint = built on Azure Private Link. If an exam question mentions Private Link, think private endpoint.

- From an Azure VNet, both service paths use Azure's backbone. The service endpoint still targets the service's public endpoint; the private endpoint targets a private IP. If an on-premises client reaches a private endpoint through a site-to-site VPN, the VPN tunnel typically travels over the internet encrypted; ExpressRoute uses a private circuit.

- VNet peering (VNET2) connects two VNets privately. S2S VPN goes over the internet, encrypted. ExpressRoute is a private dedicated circuit that doesn't use the public internet. The board's details all still match current Microsoft Learn.
