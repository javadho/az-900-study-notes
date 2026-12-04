# Azure DDoS Protection

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure DDoS Protection — John Savill](https://www.youtube.com/watch?v=6cv-wdo9TJw&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/ddos-protection/image1.png" width="540" alt="Diagram" />

*Attack types, the free and paid protection tiers, and how a Standard plan links to VNets. Solid = on the board; the dashed box and "Now:" lines show current Azure names.*

## Summary

A distributed denial-of-service (DDoS) attack floods a service with traffic from many sources so real users can't reach it. It attacks **availability**, not your data. Savill lists three kinds: **volumetric** attacks that flood the network with sheer traffic, **protocol** attacks that exploit weaknesses in network protocols at layers 3 and 4 (such as SYN floods), and **application-layer** attacks that target the web app itself at layer 7.

Every Azure resource gets Basic DDoS protection for free. It is now called DDoS Infrastructure Protection and is designed to protect the Azure platform as a whole. For protection tuned to your own workloads, you buy a Standard DDoS plan (now called DDoS Network Protection) and link it to one or more virtual networks, even VNets in other subscriptions. It then **protects the public IPs** of resources in those VNets, and adds machine-learning-tuned policies, attack reports, metrics and alerts, access to the DDoS Rapid Response team, and service credit for scale-out costs during an attack.

## AZ-900 exam tips

- Know the three attack types: volumetric (flood bandwidth), protocol (L3/L4 weaknesses, e.g. SYN flood) and application (L7). Azure DDoS Protection mitigates at L3/L4; for L7 web attacks you add a Web Application Firewall (WAF) on Application Gateway or Front Door.

- Free vs paid: Infrastructure Protection (Basic on the board) is automatic, free and needs no configuration. Network Protection (Standard on the board) is a paid plan you enable per VNet.

- Board vs current Azure: Basic → DDoS Infrastructure Protection, Standard → DDoS Network Protection. Recognise both names on the exam.

- Newer tier not on the board: DDoS IP Protection is priced per protected public IP. It has the same core mitigation as Network Protection but no Rapid Response support, cost protection or WAF discount.

- One Network Protection plan covers 100 public IPs and can be linked to VNets across subscriptions in the same tenant. It is enabled at the VNet level.

- DDoS protects availability — in a question about keeping a public-facing app reachable during a traffic flood, the answer is DDoS Protection, not NSGs or Azure Firewall.
