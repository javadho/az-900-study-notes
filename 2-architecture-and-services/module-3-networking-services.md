# Describe Azure networking services

[← Back to Describe Azure architecture and services](README.md) · [Repo home](../README.md)

> **Source:** Microsoft Learn module [Describe Azure networking services](https://learn.microsoft.com/en-us/training/modules/describe-azure-networking-services/) · study notes with summaries, diagrams and a mock exam.

This module introduces Azure networking services, which let Azure **resources** communicate securely with **each other**, with **on-premises environments** and with **users on the internet**. You learn about **virtual networks and subnets**, **VPN Gateway**, **ExpressRoute** and Azure DNS, and when each connectivity option fits.

## Describe Azure virtual networking

Azure virtual networks and subnets let Azure resources such as **VMs, web apps and databases** communicate with each other, with users on the internet and with your on-premises computers. You can think of an Azure network as an extension of your on-premises network. Azure virtual networks provide these key capabilities:

- Isolation and segmentation.

- Internet communications.

- Communication between Azure resources.

- Communication with on-premises resources.

- Routing of network traffic.

- Filtering of network traffic.

- Connections between virtual networks.

Virtual networking supports both public and private endpoints:

- **Public endpoints:** Have a public IP address and can be reached from anywhere in the world.

- **Private endpoints:** Exist inside a virtual network and use a private IP address from that network's address space.

### Isolation and segmentation

You can create multiple isolated virtual networks. When you set one up, you define a private IP address space using public or private IP address ranges. That range exists only inside the virtual network and isn't routable from the internet. You can divide the address space into subnets and give each named subnet part of the range. For name resolution, you can use the service built into Azure or configure an internal or external DNS server.

### Internet communications

You can allow incoming connections from the internet by assigning a public IP address to an Azure resource or by placing the resource behind a public load balancer.

### Communicate between Azure resources

Azure resources can communicate securely with each other in two ways:

- **Virtual networks:** Connect VMs and other resources, such as Azure Kubernetes Service and virtual machine scale sets.

- **Service endpoints:** Connect virtual networks to other Azure resource types, such as Azure SQL databases and storage accounts, to improve security and give resources optimal routing.

### Communicate with on-premises resources

Virtual networks let you build a network that spans your on-premises environment and your Azure subscription. There are three ways to connect them:

- **Point-to-site VPN:** Connects **one device**, such as your laptop, to your Azure network. The person using the device starts the secure connection.

- **Site-to-site VPN:** Connects an **entire office network** to your Azure network through VPN gateways. Devices on both networks can communicate through the secure connection, which runs over the internet.

- **Azure ExpressRoute:** Provides dedicated **private** connectivity that doesn't travel over the internet, for environments that need more bandwidth and higher security.

| **Connection option** | **How it connects**                                 | **Travels over the internet?** | **Best suited for**                      |
|-----------------------|-----------------------------------------------------|--------------------------------|------------------------------------------|
| Point-to-site VPN     | One client **computer** to a virtual network        | Yes (encrypted)                | Individual remote users                  |
| Site-to-site VPN      | On-premises **network** to a virtual network        | Yes (encrypted)                | Linking an office or datacenter          |
| ExpressRoute          | On-premises network to Microsoft through a provider | No                             | High bandwidth and strict security needs |

### Route network traffic

By default, Azure routes traffic between subnets, connected virtual networks, on-premises networks and the internet. You can override these defaults:

- **Route tables:** Define rules for how traffic is directed between subnets.

- **Border Gateway Protocol (BGP):** Works with VPN gateways, Azure Route Server or ExpressRoute to pass on-premises routes to Azure virtual networks.

- **User-defined routes (UDR):** Give you greater control over traffic flow between subnets or between virtual networks.

### Filter network traffic

You can filter traffic between subnets in two ways:

- **Network security groups (NSGs):** Azure resources holding inbound and outbound security rules that allow or block traffic by source and destination IP address, port and protocol.

- **Network virtual appliances (NVAs):** Specialized VMs that perform a network function, such as running a firewall or optimizing wide area network (WAN) traffic.

<img src="images/module-3-networking-services/image17.png" width="283" alt="Diagram showing an inbound packet flowing through NSG security rules and then through a network virtual appliance before reaching the target VM." />

### Connect virtual networks

Virtual network peering connects two virtual networks directly. Traffic between peered networks is private and travels on the Microsoft backbone network, never entering the public internet. Peered networks can be in different regions, which lets you build a global interconnected network in Azure.

<img src="images/module-3-networking-services/image18.png" width="672" alt="Diagram of two peered Azure virtual networks in separate regions connected over the Microsoft private backbone network." />

## Describe Azure virtual private networks

A virtual private network (VPN) uses an encrypted tunnel within another network. VPNs are typically used to connect two or more trusted private networks to each other over an untrusted network, usually the public internet. Because traffic is encrypted while it crosses the untrusted network, VPNs let networks share sensitive information safely.

### VPN gateways

A VPN gateway is a type of virtual network gateway. Azure VPN Gateway instances are deployed in a dedicated subnet of a virtual network and support these connections:

- **Site-to-site:** Connects on-premises datacenters to virtual networks.

- **Point-to-site:** Connects individual devices to virtual networks.

- **Network-to-network:** Connects virtual networks to other virtual networks.

<img src="images/module-3-networking-services/image19.png" width="672" alt="Diagram comparing point-to-site, site-to-site, and network-to-network VPN connectivity models, all encrypted through private tunnels." />

All data is encrypted inside a private tunnel as it crosses the internet. You can deploy only one VPN gateway in each virtual network, but one gateway can connect to multiple locations, including other virtual networks and on-premises datacenters.

When you set up a VPN gateway, you choose the VPN type: policy-based or route-based. The main difference is how each type decides which traffic to encrypt.

- **Policy-based:** Gateways statically specify the IP addresses of packets to encrypt through each tunnel, and evaluate every packet against those sets to pick a tunnel.

- **Route-based:** Gateways model IPsec tunnels as network interfaces. IP routing, either static routes or dynamic routing protocols, decides which tunnel interface carries each packet. This is the **preferred method for on-premises** devices because it handles topology changes, such as new subnets, more gracefully.

| **VPN type** | **How traffic is selected**            | **Resilience to topology changes** |
|--------------|----------------------------------------|------------------------------------|
| Policy-based | Static IP address sets for each tunnel | Lower                              |
| Route-based  | IP routing (static or dynamic)         | Higher (preferred)                 |

**Note:** In Azure, both VPN types authenticate with a preshared key.

Use a route-based VPN gateway if you need any of these:

- Connections between virtual networks.

- Point-to-site connections.

- Multisite connections.

- Coexistence with an Azure ExpressRoute gateway.

### High-availability scenarios

<img src="images/module-3-networking-services/image20.png" width="197" alt="Diagram showing an active-standby VPN gateway pair where the standby instance takes over during failover." />A VPN that protects your information should also be highly available and fault tolerant. There are several ways to improve the resiliency of a VPN gateway.

#### Active/standby

<img src="images/module-3-networking-services/image21.png" width="196" alt="Diagram showing an active-active VPN gateway configuration with BGP routing and dual tunnels." />By default, a VPN gateway is deployed as two instances in an active/standby configuration, even though you see only one gateway resource. If planned maintenance or an unplanned disruption affects the active instance, the standby instance takes over automatically. Connections are interrupted during failover, but they are typically restored within a few seconds for planned maintenance and within 90 seconds for unplanned disruptions.

#### Active/active

With BGP support, you can deploy VPN gateways in an active/active configuration. You assign a unique public IP address to each instance and create a separate tunnel from the on-premises device to each address. You can improve availability further by adding a second VPN device on-premises.

#### ExpressRoute failover

You can configure a VPN gateway as a secure failover path for ExpressRoute. ExpressRoute circuits have built-in resiliency, but physical problems with cables or an outage at a whole ExpressRoute location can still affect them. Provisioning a VPN gateway that uses the internet as an alternative path helps ensure there is always a connection to your virtual networks.

#### Zone-redundant gateways

<img src="images/module-3-networking-services/image22.png" width="201" alt="Diagram showing a zone-redundant VPN gateway deployed across availability zones." />

In regions that support availability zones, VPN gateways and ExpressRoute gateways can be deployed as zone-redundant. This physically and logically separates the gateways within a region and protects your on-premises connectivity to Azure from zone-level failures. These gateways need different gateway SKUs and use Standard public IP addresses instead of Basic ones.

## Describe Azure ExpressRoute

Azure ExpressRoute extends your on-premises networks into the Microsoft cloud over a private connection made with the help of a connectivity provider. This connection is called an ExpressRoute circuit. You can use it to reach Microsoft cloud services such as Microsoft Azure and Microsoft 365, and you can connect offices, datacenters or other facilities, each with its own circuit.

<img src="images/module-3-networking-services/image23.png" width="672" alt="Diagram showing ExpressRoute providing a private connection from on-premises through a connectivity provider to Microsoft cloud." />

Connectivity can come from an **any-to-any (IP VPN) network**, a **point-to-point Ethernet network**, or a **virtual cross-connection** through a provider at a colocation facility. ExpressRoute connections don't go over the public internet, so they offer **more reliability, faster speeds, consistent latencies and higher security** than typical internet connections.

### Features and benefits of ExpressRoute

- **Connectivity:** Reach Microsoft cloud services across all regions in the geopolitical region.

- **Global connectivity:** Reach Microsoft services across all regions with ExpressRoute Global Reach.

- **Dynamic routing:** Exchange routes between your network and Microsoft through Border Gateway Protocol (BGP).

- **Built-in redundancy:** Get redundancy in every peering location for higher reliability.

#### Connectivity to Microsoft cloud services

ExpressRoute gives direct access to these services in all regions:

- Microsoft Office 365.

- Microsoft Dynamics 365.

- Azure compute services, such as Azure Virtual Machines.

- Azure cloud services, such as Azure Cosmos DB and Azure Storage.

#### Global connectivity

ExpressRoute Global Reach connects your ExpressRoute circuits so on-premises sites can exchange data with each other. For example, an office in Asia and a datacenter in Europe that each have a circuit can communicate through the Microsoft network without sending data over the public internet.

<img src="images/module-3-networking-services/image24.png" width="672" alt="Diagram showing two on-premises sites connected through the Microsoft backbone using ExpressRoute Global Reach, without public internet transit." />

#### Dynamic routing

ExpressRoute uses BGP to exchange routes between your on-premises networks and resources running in Azure, which enables dynamic routing between the two.

#### Built-in redundancy

Each connectivity provider uses redundant devices so connections to Microsoft are highly **available**. You can also configure multiple circuits to add to this redundancy.

### Connectivity model options

ExpressRoute supports several connectivity options, depending on your provider and network design. At this level, focus on when to use ExpressRoute rather than on the detailed models. Choose ExpressRoute when:

- You need private, consistent connectivity between on-premises networks and Azure.

- Your team has strict compliance or data-transfer requirements.

- You need predictable latency and high-throughput network performance.

- You want to avoid sending critical traffic over the public internet.

### Security considerations

Because ExpressRoute is a private connection from your on-premises infrastructure to your Azure infrastructure, your data doesn't travel over the public internet, which reduces the risks of internet communications.

**Note:** Even with ExpressRoute, DNS queries, certificate revocation list checking and Azure Content Delivery Network requests are still sent over the public internet.

## Describe Azure DNS

Azure DNS is a hosting service for DNS domains that provides name resolution by using Azure infrastructure. When you host your domains in Azure, you manage DNS records with the same credentials, APIs, tools and billing as your other Azure services.

### Benefits of Azure DNS

#### Reliability and performance

DNS domains in Azure DNS are hosted on Azure's global network of DNS name servers, which provides resiliency and high availability. Azure DNS uses anycast networking, so the closest available DNS server answers each query, giving fast performance and high availability for your domain.

<img src="images/module-3-networking-services/image25.png" width="593" alt="Diagram showing a DNS query routed to the closest Azure DNS server through anycast networking across multiple regions." />

#### Security

Azure DNS is built on Azure Resource Manager, so features such as Azure role-based access control (Azure RBAC), activity logs and resource locks help protect your DNS resources and records.

#### Ease of use

Azure DNS can manage DNS records for your Azure services and provide DNS for your external resources as well. It is integrated into the Azure portal and uses the same credentials, support contract and billing as other Azure services. You can manage domains and records with the Azure portal, Azure PowerShell cmdlets and the cross-platform Azure CLI, and applications that need automated DNS management can use the REST API and SDKs.

#### Customizable virtual networks with private domains

Azure DNS also supports private DNS domains, which let you use your own custom domain names in your private virtual networks instead of the names Azure provides.

#### Alias records

Azure DNS also supports alias record sets. An alias record set can refer to an Azure resource, such as a public IP address, an Azure Traffic Manager profile or an Azure Content Delivery Network (CDN) endpoint. If the underlying resource's IP address changes, the alias record set updates itself during DNS resolution. It points to the service instance, and the service instance is associated with an IP<img src="images/module-3-networking-services/image26.png" width="672" alt="Diagram showing an alias record set tracking the IP address of an Azure resource as it changes for correct DNS resolution." />

**Note:** You can't use Azure DNS to buy a domain name. For an annual fee, you can buy one through App Service domains or a third-party domain registrar. After you buy it, you can host the domain in Azure DNS for record management.

## Summary: why and when to use each networking service

Azure networking services connect your resources to each other, to your offices and to the internet. They trade cost and setup effort against privacy, speed and reliability: the more private and predictable the connection, the more it usually costs and the more planning it needs.

### Where networking fits in the Azure ecosystem

- **Azure Virtual Network:** Your own private network in Azure. Use it whenever VMs, databases or other resources need to talk to each other safely, to the internet or to your on-premises network. Start here, because most other networking services attach to a virtual network.

  - **Subnets and endpoints:** Subnets split a virtual network into smaller parts. Public endpoints can be reached from anywhere, private endpoints stay inside the network, and service endpoints give resources such as storage accounts a more direct, secure path. Choose private options for anything sensitive.

  - **Network security groups and network virtual appliances:** Network security groups are simple allow-or-block rules based on address, port and protocol. Network virtual appliances are specialized VMs, such as firewalls, for deeper inspection. Use rules first and add an appliance when you need more.

  - **Route tables, user-defined routes and BGP:** Azure routes traffic sensibly by default. Use custom routes when traffic must follow a specific path, such as through a firewall, and BGP to share routes with on-premises networks.

  - **Virtual network peering:** Connects two virtual networks directly over the Microsoft backbone network, even across regions. Use it when separate networks need to share resources privately.

- **Azure VPN Gateway:** An encrypted tunnel across the internet. Use it to link an office (site-to-site), a single remote user (point-to-site) or two virtual networks (network-to-network) quickly and at lower cost than a dedicated line.

  - **Policy-based and route-based VPNs:** Route-based is the preferred type and is required for connections between virtual networks, point-to-site and multisite setups. Gateways run active/standby by default; active/active and zone-redundant options add availability.

- **Azure ExpressRoute:** A private connection through a provider that never uses the public internet. Use it when you need high bandwidth, steady latency or strict compliance. ExpressRoute Global Reach links your sites through the Microsoft network. It costs more and takes longer to set up, and a VPN gateway can serve as a backup path.

- **Azure DNS:** Hosts your DNS domains in Azure so names resolve to IP addresses. Use it to manage records with the same tools as other Azure resources, to use custom names inside virtual networks with private domains, and to keep alias records pointing at the right resource when IP addresses change. You can't buy a domain name with it.

- **Choosing between them:** A virtual network is the foundation. To connect to on-premises, VPN Gateway is quick and encrypted over the internet at lower cost, while ExpressRoute is private, faster and more predictable but takes more cost and effort. Azure DNS handles names for either.

## AZ-900 Mock Exam — Azure Networking Services

Practice exam based on the networking services topics in this document only; it is not a complete AZ-900 exam. Choose the single best answer for each question. Suggested time: 25 minutes. Score: 1 point per question.

### Questions

**1. Which statement describes a private endpoint?**

> A\) It has a public IP address and can be reached from anywhere
>
> B\) It uses a private IP address from the virtual network's address space
>
> C\) It is a dedicated circuit supplied by a connectivity provider
>
> D\) It is a DNS record that points to another Azure resource

**2. After you define a private IP address space for a virtual network, what do you divide it into?**

> A\) Circuits
>
> B\) Gateways
>
> C\) Peerings
>
> D\) Subnets

3.** Which feature links a virtual network to Azure resources such as Azure SQL databases and storage accounts to improve security and give optimal routing?**

> A\) Service endpoints
>
> B\) Network virtual appliances
>
> C\) ExpressRoute Global Reach
>
> D\) Alias records

**4. A computer outside your environment starts an encrypted VPN connection back to an Azure virtual network. Which connection type is this?**

> A\) Site-to-site
>
> B\) Network-to-network
>
> C\) Point-to-site
>
> D\) ExpressRoute

5.** Which Azure feature lets you control the routing tables between subnets or between virtual networks?**

> A\) Network security groups
>
> B\) Virtual network peering
>
> C\) User-defined routes (UDR)
>
> D\) Private DNS zones

**6. What can a network security group do?**

> A\) Allow or block traffic based on source and destination IP address, port and protocol
>
> B\) Encrypt all traffic between a datacenter and Azure
>
> C\) Host DNS domains on Azure's global name servers
>
> D\) Provide a private circuit through a connectivity provider

**7. Which resource is a specialized VM that performs a network function, such as running a firewall?**

> A\) Network security group
>
> B\) Network virtual appliance
>
> C\) Route table
>
> D\) Service endpoint

8.** Traffic between two peered virtual networks travels over which network?**

> A\) The public internet
>
> B\) An ExpressRoute circuit
>
> C\) A site-to-site VPN tunnel
>
> D\) The Microsoft backbone network

**9. What does a virtual private network (VPN) use to protect traffic that crosses an untrusted network?**

> A\) A dedicated physical cable
>
> B\) An encrypted tunnel
>
> C\) A public IP address on every resource
>
> D\) A DNS alias record

10.** How many VPN gateways can you deploy in each virtual network?**

> A\) One
>
> B\) Two
>
> C\) One per subnet
>
> D\) As many as you need

**11. Which type of VPN gateway statically specifies the IP addresses of packets that should be encrypted through each tunnel?**

> A\) Route-based
>
> B\) Zone-redundant
>
> C\) Policy-based
>
> D\) Active/active

12.** You need connections between virtual networks and point-to-site connections. Which VPN type should you use?**

> A\) Policy-based
>
> B\) Any type, because they are identical
>
> C\) Basic
>
> D\) Route-based

13.** How are Azure VPN gateways deployed by default?**

> A\) As two instances in an active/standby configuration
>
> B\) As a single instance with no redundancy
>
> C\) As two active instances with separate public IP addresses
>
> D\) As one instance in each availability zone

**14. Which authentication method do Azure VPN gateways use, regardless of VPN type?**

> A\) Biometric sign-in
>
> B\) A preshared key
>
> C\) A client certificate only
>
> D\) A one-time password

15**. How can a VPN gateway improve availability for an ExpressRoute connection?**

> A\) It replaces the ExpressRoute circuit permanently
>
> B\) It encrypts DNS queries
>
> C\) It adds bandwidth to the circuit
>
> D\) It provides a secure failover path over the internet

16.** What is the private connection created by Azure ExpressRoute called?**

> A\) A tunnel
>
> B\) A peering
>
> C\) An ExpressRoute circuit
>
> D\) A subnet

17.** Which ExpressRoute feature lets on-premises sites exchange data through the Microsoft network without using the public internet?**

> A\) Global Reach
>
> B\) Alias records
>
> C\) Active/active gateways
>
> D\) Service endpoints

18.** Which traffic is still sent over the public internet even when you use ExpressRoute?**

> A\) Virtual machine traffic
>
> B\) Azure Storage traffic
>
> C\) Azure Cosmos DB traffic
>
> D\) DNS queries

19.** How does Azure DNS use anycast networking?**

> A\) It encrypts every DNS query
>
> B\) The closest available DNS server answers each query
>
> C\) It sends every query to a single central server
>
> D\) It blocks queries from other regions

20.** Which Azure DNS feature automatically updates when the IP address of the underlying Azure resource changes?**

> A\) Private DNS zones
>
> B\) Resource locks
>
> C\) Alias record sets
>
> D\) Azure RBAC

### Answer key

<details>
<summary><b>Show answers and explanations</b></summary>


1\. B — A private endpoint exists inside a virtual network and uses a private IP address from that network's address space.

2\. D — You divide the address space into subnets and allocate part of the range to each named subnet.

3\. A — Service endpoints connect virtual networks to other Azure resource types such as SQL databases and storage accounts.

4\. C — In a point-to-site connection, the client computer initiates the encrypted VPN connection.

5\. C — User-defined routes give you greater control over traffic flow between subnets or virtual networks.

6\. A — Network security groups hold inbound and outbound security rules that allow or block traffic.

7\. B — A network virtual appliance is a specialized VM that carries out a function such as a firewall or WAN optimization.

8\. D — Peered traffic is private, travels on the Microsoft backbone network and never enters the public internet.

9\. B — A VPN uses an encrypted tunnel within another network to prevent eavesdropping and other attacks.

10\. A — You can deploy only one VPN gateway in each virtual network, although it can connect to multiple locations.

11\. C — Policy-based gateways evaluate each packet against static sets of IP addresses to choose a tunnel.

12\. D — Route-based gateways are required for connections between virtual networks, point-to-site, multisite and ExpressRoute coexistence.

13\. A — By default, a VPN gateway runs as two instances in active/standby, and the standby takes over automatically if the active instance fails.

14\. B — In Azure, both VPN types authenticate with a preshared key.

15\. D — A VPN gateway can serve as a failover path that uses the internet if the ExpressRoute circuit is unavailable.

16\. C — The connection that extends your on-premises network into the Microsoft cloud through a provider is an ExpressRoute circuit.

17\. A — ExpressRoute Global Reach connects your circuits so sites can communicate over the Microsoft network.

18\. D — DNS queries, certificate revocation list checking and Azure Content Delivery Network requests still use the public internet.

19\. B — With anycast networking, the closest available DNS server answers each query, which improves performance and availability.

20\. C — An alias record set points to the service instance, so it updates itself when the resource's IP address changes.

</details>

