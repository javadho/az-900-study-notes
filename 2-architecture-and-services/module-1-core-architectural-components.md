# Describe the core architectural components of Azure

[← Back to Describe Azure architecture and services](README.md) · [Repo home](../README.md)

> **Source:** Microsoft Learn module [Describe the core architectural components of Azure](https://learn.microsoft.com/en-us/training/modules/describe-core-architectural-components-of-azure/) · study notes with summaries, diagrams and a mock exam.

## What can I do with Azure?

<img src="images/module-1-core-architectural-components/image1.png" width="563" alt="Diagram showing ten Azure service categories: Compute, Networking, Storage, Databases, AI + ML, Identity + Security, DevOps + Management, IoT, Analytics, and Integration, each with representative services." />

## Get started with Azure accounts

You need an Azure subscription to create services. An Azure account starts with one subscription; you can add more to separate development, testing, and production workloads. Create resources within each subscription.

<img src="images/module-1-core-architectural-components/image2.png" width="509" alt="Diagram showing four Azure account scope levels: an Azure Account at the top connects to three subscriptions (Dev/Test, Production, Sandbox), each containing resource groups (Web, Data, App, Network) that hold individual resources such as App Service, VM, SQL DB, Cosmos DB, Functions, API, VNet, and NSG." />

## Describe Azure physical infrastructure

Azure architecture has two parts: physical infrastructure and management infrastructure. Physical infrastructure includes datacenters, regions, and availability zones.

### Physical infrastructure

Azure datacenters house servers, power, cooling, and networking. You **deploy resources through regions and availability zones** rather than individual datacenters.

<img src="images/module-1-core-architectural-components/image3.png" width="618" alt="Diagram showing Azure&#39;s physical infrastructure hierarchy from Geography to Region to Availability Zone to Datacenter." />

#### Regions

A region is a geographic area containing one or more nearby datacenters connected by a low-latency network.

**Note:** Global services such as **Microsoft Entra ID**, **Azure Traffic Manager**, and **Azure DNS** do not require a region selection.

#### Availability Zones

Availability zones are separate groups of datacenters within a region, each with independent power, cooling, and networking. Connected by private high-speed fiber, they isolate failures so other zones can keep working.

**Note:** Zone-enabled regions have at least three availability zones; not every region supports them.

Replicate resources across zones for resilience. Duplicating services and transferring data may incur costs.

<img src="images/module-1-core-architectural-components/image4.png" width="571" alt="Diagram showing three physically separate availability zones within an Azure region, each with independent power, cooling, and networking, connected by fiber-optic links." />

Services **supporting** availability zones fall into three categories:

- **Zonal:** You choose a zone for resources such as **VMs**, **managed disks**, and IP addresses.

- **Zone-redundant:** Azure replicates across zones automatically, as with **Zone-Redundant Storage (ZRS**) and **SQL Database**.

- **Non-regional:** Services span geographies and withstand zone-wide and region-wide outages.

<img src="images/module-1-core-architectural-components/image5.png" width="603" alt="Diagram comparing three Azure availability zone service categories: Zonal, Zone-redundant, and Non-regional." />

| **Category**   | **Who handles protection?** | **What happens if a zone fails?**                            |
|----------------|-----------------------------|--------------------------------------------------------------|
| Zonal          | You choose the zone         | Your resource may stop                                       |
| Zone-redundant | Azure automatically         | Service continues using other zones                          |
| Non-regional   | Global Azure service        | Designed to remain available during zone or regional outages |

A region-wide event can affect multiple zones. Region pairs provide additional resilience.

### Region pairs

Most Azure regions are paired within the same geography, at least 300 miles apart, to reduce the impact of region-wide disasters and outages.

**Note:** Cross-region replication and failover are not automatic for every service; customers may need to configure them.

<img src="images/module-1-core-architectural-components/image6.png" width="672" alt="Diagram showing two paired Azure regions within a geography, each containing availability zones, with bidirectional failover replication and region pair advantages." />

- During a major outage, one region in each pair is prioritized for recovery.

- Planned updates reach paired regions one at a time to reduce outage risk.

- Data stays within the same geography, except for Brazil South.

**Note:** Brazil South pairs with South Central US, but the pairing is not reciprocal. Italy North, Poland Central, and Israel Central lack traditional pairs and rely on availability zones and geo-redundant storage.

### Sovereign Regions

Sovereign regions are isolated Azure instances for legal or compliance needs.

Examples include:

- US DoD Central, US Gov Virginia, and US Gov Arizona: Network-isolated regions for U.S. government agencies and partners, operated by screened U.S. personnel with additional compliance certifications.

- China East and China North: Regions operated through Microsoft’s partnership with 21Vianet, rather than maintained directly by Microsoft.

## Describe Azure management infrastructure

Azure management infrastructure organizes resources, access, and costs through resource groups, subscriptions, and management groups.

### Azure resources and resource groups

- **Resource:** Anything deployed in Azure, such as **VMs**, **virtual networks**, databases, or **Azure AI services**.

- **Resource group:** A container for related resources.

  1.  Each resource belongs to one resource group. Some resources can be moved between groups.

  2.  Resource groups cannot be nested or renamed.

  3.  Group-level access rules apply to its resources. Deleting a group deletes all its resources—useful for temporary environments.

<img src="images/module-1-core-architectural-components/image7.png" width="499" alt="Diagram showing three resource group rules: a resource belongs to one group at a time (with move option), groups cannot be nested or renamed, and deleting a group deletes all resources inside it." />

Use separate resource groups to organize projects and manage team access.

### Azure subscriptions

Subscriptions are management, billing, and scale boundaries linked to an account identity in **Microsoft Entra ID** or a trusted directory.

An account needs at least one subscription and can have several with different billing and access policies. Subscriptions provide two boundaries:

- Billing: Separate subscriptions support different billing requirements, reports, and invoices.

- Access control: Subscription-level policies separate access rules, such as those for development and production.

<img src="images/module-1-core-architectural-components/image8.png" width="552" alt="Diagram showing two subscription boundary types: billing boundary where each subscription generates a separate invoice, and access control boundary where dev and prod subscriptions have different access policies and spending limits." />

Use additional subscriptions to separate:

- Environments: Sandbox, development, test, and production.

- Teams and workloads: Track project costs and isolate sandbox workloads from production.

- Billing: Track production costs separately from development and testing.

### Azure management groups

Resources belong to resource groups, which belong to subscriptions. Management groups govern multiple subscriptions together.

Management groups sit above subscriptions and pass down access and compliance policies. They can be nested six levels deep, excluding the root and subscription levels.

Each **Microsoft Entra** tenant has one Tenant Root Group containing all management groups and subscriptions for tenant-wide governance.

<img src="images/module-1-core-architectural-components/image9.png" width="502" alt="Diagram showing a management group hierarchy from Tenant Root Group down through management groups (Marketing, IT) to subscriptions (Web, Mobile, Apps, Servers), resource groups, and individual resources, with policies and access inheriting downward." />

Management group examples:

- Apply policies across subscriptions: A Production group can restrict **VM** locations to US West. Descendant subscriptions and resources inherit the restriction; their owners cannot override it.

- Grant shared access: One **Azure RBAC** assignment can grant permissions across descendant management groups, subscriptions, resource groups, and resources.

Management group limits:

- A directory supports up to 10,000 management groups.

- Each management group and subscription has one parent

- 

## AZ-900 Mock Exam — Azure Architecture and Management

Practice exam based on the topics in this document only; it is not a complete AZ-900 exam. Choose the single best answer for each question. Suggested time: 25 minutes. Score: 1 point per question.

### Questions

**1. What do you need before you can create services in Azure?**

> A\) A management group
>
> B\) An Azure subscription
>
> C\) An availability zone
>
> D\) A resource group for every service

**2. What is the primary role of an Azure datacenter?**

> A\) To group subscriptions under a tenant
>
> B\) To provide billing and access boundaries
>
> C\) To house servers, power, cooling, and networking
>
> D\) To automatically replicate every customer resource

**3. Which best describes an Azure region?**

> A\) A geographic area with one or more nearby datacenters connected by a low-latency network
>
> B\) A single server room selected for each deployment
>
> C\) A container that holds related Azure resources
>
> D\) A group of subscriptions managed by one team

4.** Which service is an example of a global service that does not require you to select a region?**

> A\) A virtual machine
>
> B\) A managed disk
>
> C\) A zonal IP address
>
> D\) Azure DNS

**5. What distinguishes availability zones within a region?**

> A\) They share one power and cooling system by design
>
> B\) They are separate datacenter groups with independent power, cooling, and networking
>
> C\) They are always located in different geographies
>
> D\) They are management groups for regional subscriptions

6.** Which statement about zone-enabled regions is correct?**

> A\) They have at least three availability zones, but not every region supports zones
>
> B\) They always have exactly two availability zones
>
> C\) Every Azure region supports availability zones
>
> D\) They require customers to select a different region for each zone

7**. A virtual machine is deployed as a zonal resource. What does that mean?**

> A\) Azure automatically replicates it across all regions
>
> B\) It is a global service with no regional placement
>
> C\) The customer chooses its zone, and the resource may stop if that zone fails
>
> D\) Azure guarantees cross-region failover without configuration

**8. What happens with a zone-redundant service such as ZRS, according to the source material?**

> A\) The customer must manually select one zone and handle all protection
>
> B\) Azure automatically replicates across zones so the service can continue using other zones
>
> C\) The service is deployed only in one datacenter
>
> D\) The service automatically fails over to another geography in every case

**9. Which description best fits a non-regional service?**

> A\) A resource that must be assigned to one availability zone
>
> B\) A resource group that spans several subscriptions
>
> C\) A service that depends on one specific datacenter
>
> D\) A global Azure service designed to remain available during zone-wide or regional outages

**10. Why can availability zones alone be insufficient protection against a region-wide event?**

> A\) One event can affect multiple zones, so region pairs can provide additional resilience
>
> B\) Availability zones exist only in sovereign regions
>
> C\) Zones cannot be connected to each other
>
> D\) A region pair is required for every resource group

**11. Which statement about most Azure region pairs is accurate?**

> A\) They are always in different continents
>
> B\) They are less than 10 miles apart and in different geographies
>
> C\) They are in the same geography and at least 300 miles apart
>
> D\) They are two availability zones within one datacenter

12**. Which statement about cross-region replication and failover is correct?**

> A\) They are automatic for every Azure service
>
> B\) They are not automatic for every service; customers may need to configure them
>
> C\) They are available only for resource groups
>
> D\) They are controlled by renaming a resource group

**13. Why might an organization use a sovereign Azure region?**

> A\) To avoid creating subscriptions
>
> B\) To make every workload non-regional
>
> C\) To nest resource groups
>
> D\) To meet legal or compliance needs using an isolated Azure instance

**14. Who operates the China East and China North regions described in the source?**

> A\) Microsoft through its partnership with 21Vianet
>
> B\) The U.S. Department of Defense
>
> C\) Each Azure customer independently
>
> D\) The operators of Azure Traffic Manager

**15. What is an Azure resource group?**

> A\) A geographic area containing nearby datacenters
>
> B\) A billing account that must contain all subscriptions
>
> C\) A container for related Azure resources
>
> D\) A global service that spans all geographies

**16. Which statement about resource groups is correct?**

> A\) They can contain nested resource groups and can be renamed
>
> B\) Each resource belongs to one resource group; resource groups cannot be nested or renamed
>
> C\) A resource can belong to several resource groups at once
>
> D\) They sit above management groups in the hierarchy

**17. What is an important consequence of deleting a resource group?**

> A\) Its resources are deleted along with it
>
> B\) Its subscription is automatically renamed
>
> C\) Its resources move to the Tenant Root Group
>
> D\) Azure automatically creates a backup resource group

**18. A company wants separate billing reports and access policies for development and production. Which approach best matches the source material?**

> A\) Put both environments in one availability zone
>
> B\) Rename one resource group after each billing cycle
>
> C\) Use a region pair as the billing boundary
>
> D\) Use separate subscriptions

**19. Which sequence shows the Azure resource hierarchy from lower to higher levels?**

> A\) Subscription → resource → management group → resource group
>
> B\) Management group → subscription → resource group → resource
>
> C\) Resource → resource group → subscription → management group
>
> D\) Resource group → management group → resource → subscription

**20. Which statement about management groups is correct?**

> A\) They sit below resources and cannot contain subscriptions
>
> B\) They can govern multiple subscriptions, and policies or access assignments can apply to descendants
>
> C\) Every subscription can have several management-group parents
>
> D\) Each tenant can have several Tenant Root Groups

### Answer key

<details>
<summary><b>Show answers and explanations</b></summary>


1\. B — An Azure subscription is required to create services; an account starts with one and can add more.

2\. C — Datacenters house the servers and supporting power, cooling, and networking infrastructure.

3\. A — A region is a geographic area with nearby datacenters connected by a low-latency network.

4\. D — Azure DNS is listed as a global service that does not require region selection.

5\. B — Zones are separate datacenter groups with independent power, cooling, and networking to isolate failures.

6\. A — Zone-enabled regions have at least three zones, but availability zones are not supported everywhere.

7\. C — With a zonal resource, you select the zone; a zone failure may stop that resource.

8\. B — Azure handles protection automatically across zones for zone-redundant services.

9\. D — Non-regional services span geographies and are designed to withstand zone-wide and regional outages.

10\. A — A regional event can affect multiple zones; region pairs add another resilience option.

11\. C — Most region pairs are within the same geography and at least 300 miles apart.

12\. B — Replication and failover across regions are not automatic for every service and may require customer configuration.

13\. D — Sovereign regions are isolated Azure instances intended for legal or compliance requirements.

14\. A — China East and China North are operated through Microsoft's partnership with 21Vianet.

15\. C — A resource group is a container for related resources.

16\. B — Each resource belongs to one group, and resource groups cannot be nested or renamed.

17\. A — Deleting a resource group deletes the resources in it, so use care when removing one.

18\. D — Separate subscriptions can provide distinct billing, reporting, and access-control boundaries.

19\. C — Resources belong to resource groups; those belong to subscriptions, which can be governed by management groups.

20\. B — Management groups sit above subscriptions; governance and access assignments can flow to descendants.

</details>

