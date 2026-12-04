# Azure Firewall

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure Firewall — John Savill](https://www.youtube.com/watch?v=1-_cqpUISg4&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/azure-firewall/9c7927ddddfb153840b380eed6b3a6c39440979d.png" width="540" alt="Diagram" />

*Azure Firewall lives in its own AzureFirewallSubnet. Inbound traffic hits its public IP (DNAT), and other subnets send traffic to it with UDRs. Solid = on the board, dashed = added.*

<img src="images/azure-firewall/d01f8c811d3a049797f2ac639afdb0bae7b31eaa.png" width="540" alt="Diagram" />

*Rule types, processed in order, and the three SKUs. Solid = on the board, dashed = added.*

## Summary

Azure Firewall is a fully managed, stateful firewall service. Microsoft runs it, scales it and keeps it highly available. You deploy it into a VNet, in a dedicated subnet that must be named AzureFirewallSubnet (sized /26). It gets a public IP: inbound internet traffic arrives there and DNAT (destination NAT) rules forward it to private IP addresses inside the VNet. Outbound traffic leaves through the same public IP (SNAT).

Traffic doesn't pass through the firewall automatically. You attach user-defined routes (UDRs, i.e. route tables) to your other subnets so the firewall is their next hop, which forces their traffic through it. The firewall then applies rules: network rules work at layer 4 (IP address, port, protocol), and application rules work at layer 7 (FQDNs like \*.microsoft.com, or full URLs). The Premium SKU, the one on the board, adds TLS inspection: it decrypts encrypted traffic, inspects it, and re-encrypts it, so threats hidden inside HTTPS can be caught.

## AZ-900 exam tips

- Azure Firewall vs NSG: an NSG is a free, basic L3/L4 filter attached to a subnet or NIC. Azure Firewall is a paid, centrally managed service that adds L7 (FQDN/URL) filtering, threat intelligence, NAT and logging, and is often shared by many VNets in a hub-and-spoke design.

- Know the three rule types. DNAT rules translate inbound traffic. Network rules filter on IP, port and protocol (L4). Application rules filter on FQDN/URL (L7). They are processed in that order: DNAT, then network, then application.

- UDRs (route tables) are what send subnet traffic to the firewall. Without a route that makes the firewall the next hop, traffic bypasses it.

- The firewall needs its own subnet, named exactly AzureFirewallSubnet (/26).

- SKUs: Basic (small businesses, up to 250 Mbps), Standard, and Premium. Premium adds TLS inspection, IDPS (intrusion detection and prevention) and URL filtering, and suits sensitive workloads such as payment processing. The board's 'Premium = TLS inspection' still matches current Azure.
