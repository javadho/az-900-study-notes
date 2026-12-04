# Practice exam · Part 2 · Describe Azure architecture and services

[🏠 Home](../README.md)

Questions written from the notes in this part. Each set has its own answer key, folded so it doesn't spoil the questions. Choose the single best answer. These are study questions, not real exam questions.

**Sets**

- [2.1 · Describe the core architectural components of Azure](#21--describe-the-core-architectural-components-of-azure)
- [2.2 · Describe Azure compute and networking services · Compute services](#22--describe-azure-compute-and-networking-services--compute-services)
- [2.2 · Describe Azure compute and networking services · Networking services](#22--describe-azure-compute-and-networking-services--networking-services)
- [2.3 · Describe Azure storage services](#23--describe-azure-storage-services)
- [2.4 · Describe Azure identity, access, and security](#24--describe-azure-identity-access-and-security)

## 2.1 · Describe the core architectural components of Azure

Study first: [2.1](2.1-core-architecture.md)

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

**4. Which service is an example of a global service that does not require you to select a region?**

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

**6. Which statement about zone-enabled regions is correct?**

> A\) They have at least three availability zones, but not every region supports zones
>
> B\) They always have exactly two availability zones
>
> C\) Every Azure region supports availability zones
>
> D\) They require customers to select a different region for each zone

**7. A virtual machine is deployed as a zonal resource. What does that mean?**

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

**12. Which statement about cross-region replication and failover is correct?**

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

## 2.2 · Describe Azure compute and networking services · Compute services

Study first: [2.2](2.2-compute-and-networking.md)

**1. What type of service is Azure Virtual Machines?**

> A\) Software as a service (SaaS), where Microsoft manages the application
>
> B\) Infrastructure as a service (IaaS), where you control the OS and installed software
>
> C\) Serverless compute that runs only in response to events
>
> D\) A container orchestration service

**2. A company wants to move an existing server workload to Azure with minimal application redesign. Which VM use case is this?**

> A\) Disaster recovery
>
> B\) Datacenter extension
>
> C\) Lift and shift migration
>
> D\) Testing and development

**3. When you provision a VM, which resources do you choose?**

> A\) Size, storage disks, and networking
>
> B\) Trigger, runtime, and output
>
> C\) Host pool, session type, and profile
>
> D\) Region pair, tenant, and management group

**4. Which VM family is GPU enabled and suited to AI training and inference?**

> A\) B-series
>
> B\) E-series
>
> C\) L-series
>
> D\) N-series

**5. In the VM size name Standard_D2s_v5, what does “v5” indicate?**

> A\) The VM supports five virtual networks
>
> B\) The hardware generation for that family
>
> C\) The VM has five vCPUs
>
> D\) The VM supports Premium SSD storage

**6. Which feature creates and manages a group of identical, load-balanced VMs that can scale out or in automatically?**

> A\) Availability sets
>
> B\) Resource groups
>
> C\) Virtual machine scale sets
>
> D\) Management groups

**7. Availability sets group VMs by which two domains?**

> A\) Update domain and fault domain
>
> B\) Billing domain and access domain
>
> C\) Region domain and zone domain
>
> D\) Identity domain and network domain

**8. Which Azure service delivers Windows desktops and apps from the cloud to users on many device types?**

> A\) Azure Functions
>
> B\) Azure App Service
>
> C\) Azure Container Apps
>
> D\) Azure Virtual Desktop

**9. How do containers differ from virtual machines?**

> A\) Each container runs its own OS that you connect to and manage
>
> B\) You don’t manage an operating system for each container, and containers are lightweight
>
> C\) Containers can run only on physical hosts
>
> D\) Containers are slower to create and stop than VMs

**10. Which service is the fastest and simplest way to run a container in Azure without managing VMs or adopting extra services?**

> A\) Azure Container Instances
>
> B\) Azure Kubernetes Service (AKS)
>
> C\) Azure Virtual Machines
>
> D\) Azure Functions

**11. Which PaaS container offering includes built-in load balancing and scaling?**

> A\) Azure Virtual Desktop
>
> B\) Azure IoT Hub
>
> C\) Azure Container Apps
>
> D\) Azure OpenAI Service

**12. Which service manages the lifecycle of a fleet of containers?**

> A\) Azure Container Instances
>
> B\) Azure Functions
>
> C\) Azure App Service
>
> D\) Azure Kubernetes Service (AKS)

**13. Why are containers often used in a microservice architecture?**

> A\) Each independent piece, such as the front end or back end, can be maintained, scaled, or updated separately
>
> B\) All pieces must be scaled together as one unit
>
> C\) One container must host the front end, back end, and storage
>
> D\) It removes the need to design the solution in smaller parts

**14. How does Azure charge for Azure Functions?**

> A\) A fixed monthly fee regardless of use
>
> B\) Only for the CPU time used while the function runs
>
> C\) Per VM kept provisioned for the function
>
> D\) Per container instance kept running continuously

**15. What are stateful functions called in Azure Functions?**

> A\) Event Functions
>
> B\) Trigger Functions
>
> C\) Durable Functions
>
> D\) Serverless Functions

**16. A team wants prebuilt speech, vision, and language capabilities through APIs without training its own model. Which service fits?**

> A\) Azure Machine Learning
>
> B\) Azure IoT Hub
>
> C\) Azure IoT Central
>
> D\) Azure AI services

**17. Which service should you use to build, train, and manage custom machine learning models?**

> A\) Azure AI services
>
> B\) Azure Machine Learning
>
> C\) Azure IoT Edge
>
> D\) Azure App Service

**18. Which service extends cloud capabilities to edge devices so some workloads run closer to where data is generated?**

> A\) Azure IoT Edge
>
> B\) Azure IoT Hub
>
> C\) Azure IoT Central
>
> D\) Azure Virtual Desktop

**19. Which service hosts web apps, API apps, WebJobs, and mobile apps on one platform without you managing infrastructure?**

> A\) Azure Virtual Machines
>
> B\) Azure Kubernetes Service (AKS)
>
> C\) Azure App Service
>
> D\) Azure Virtual Desktop

**20. Which App Service feature runs a program or script in the same context as a web app, on a schedule or by a trigger?**

> A\) Web apps
>
> B\) API apps
>
> C\) Mobile apps
>
> D\) WebJobs

### Answer key

<details>
<summary><b>Show answers and explanations</b></summary>

1\. B — Azure VMs are IaaS: you control the operating system and installed software and remain responsible for patching and configuration inside the VM.

2\. C — Lift and shift moves existing server workloads to Azure VMs with minimal application redesign.

3\. A — You choose the VM size (cores and RAM), storage disks, and networking (virtual network, public IP address, and ports).

4\. D — N-series sizes are GPU enabled; B is burstable, E is memory optimized, and L is storage optimized.

5\. B — v5 is the hardware generation; D is the family, 2 is the vCPU count, and s means Premium SSD support.

6\. C — Scale sets centralize configuration, scale based on demand or schedules, and integrate with load balancing.

7\. A — Update domains can be rebooted together during planned maintenance; fault domains share a potential power or network failure point.

8\. D — Azure Virtual Desktop is a desktop and application virtualization service that integrates with Microsoft Entra ID.

9\. B — Containers are lightweight and designed to be created, scaled out, and stopped dynamically without managing an OS per container.

10\. A — Azure Container Instances is a PaaS offering: you upload your containers and the service runs them.

11\. C — Azure Container Apps removes container management overhead and adds built-in load balancing and scaling.

12\. D — AKS is a container orchestration service that simplifies managing a fleet of containers.

13\. A — Microservices split a solution into independent pieces, so you can scale only the part under load without affecting the others.

14\. B — Functions run when triggered and deallocate resources when finished, so you pay only for CPU time while they run.

15\. C — Stateless is the default; stateful functions (Durable Functions) have the runtime pass a context to track prior activity.

16\. D — Azure AI services expose prebuilt capabilities through APIs; Azure Machine Learning is for custom models.

17\. B — Azure Machine Learning supports model development, experimentation, and lifecycle management.

18\. A — IoT Edge runs workloads near devices; IoT Hub handles bi-directional communication and IoT Central is a SaaS IoT platform.

19\. C — App Service is an HTTP-based hosting service for web apps, API apps, WebJobs, and mobile apps.

20\. D — WebJobs run programs or scripts alongside an app and are often used for background tasks.

</details>

## 2.2 · Describe Azure compute and networking services · Networking services

Study first: [2.2](2.2-compute-and-networking.md)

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

**3. Which feature links a virtual network to Azure resources such as Azure SQL databases and storage accounts to improve security and give optimal routing?**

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

**5. Which Azure feature lets you control the routing tables between subnets or between virtual networks?**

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

**8. Traffic between two peered virtual networks travels over which network?**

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

**10. How many VPN gateways can you deploy in each virtual network?**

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

**12. You need connections between virtual networks and point-to-site connections. Which VPN type should you use?**

> A\) Policy-based
>
> B\) Any type, because they are identical
>
> C\) Basic
>
> D\) Route-based

**13. How are Azure VPN gateways deployed by default?**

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

**15. How can a VPN gateway improve availability for an ExpressRoute connection?**

> A\) It replaces the ExpressRoute circuit permanently
>
> B\) It encrypts DNS queries
>
> C\) It adds bandwidth to the circuit
>
> D\) It provides a secure failover path over the internet

**16. What is the private connection created by Azure ExpressRoute called?**

> A\) A tunnel
>
> B\) A peering
>
> C\) An ExpressRoute circuit
>
> D\) A subnet

**17. Which ExpressRoute feature lets on-premises sites exchange data through the Microsoft network without using the public internet?**

> A\) Global Reach
>
> B\) Alias records
>
> C\) Active/active gateways
>
> D\) Service endpoints

**18. Which traffic is still sent over the public internet even when you use ExpressRoute?**

> A\) Virtual machine traffic
>
> B\) Azure Storage traffic
>
> C\) Azure Cosmos DB traffic
>
> D\) DNS queries

**19. How does Azure DNS use anycast networking?**

> A\) It encrypts every DNS query
>
> B\) The closest available DNS server answers each query
>
> C\) It sends every query to a single central server
>
> D\) It blocks queries from other regions

**20. Which Azure DNS feature automatically updates when the IP address of the underlying Azure resource changes?**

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

## 2.3 · Describe Azure storage services

Study first: [2.3](2.3-storage.md)

**1. What does an Azure storage account provide?**

> **A)** A unique namespace for your Azure Storage data, reachable over HTTP or HTTPS
>
> B\) A virtual server with its own operating system
>
> C\) A private link between your datacenter and Azure
>
> D\) A tool that assesses on-premises servers for migration

**2. Which storage account type is recommended for most Azure Storage scenarios?**

> A\) Premium page blobs
>
> B\) Premium block blobs
>
> **C)** Standard general-purpose v2
>
> D\) Premium file shares

**3. Which naming rule applies to a storage account?**

> A\) 8 to 64 characters, using letters and symbols
>
> B\) 3 to 24 characters, using numbers and lowercase letters only
>
> C\) 3 to 24 characters, using uppercase letters only
>
> **D)** Any length, as long as the name is unique within your subscription

**4. Which endpoint format belongs to Azure Files?**

> A\) https://\<storage-account-name\>.blob.core.windows.net
>
> B\) https://\<storage-account-name\>.queue.core.windows.net
>
> C\) https://\<storage-account-name\>.table.core.windows.net
>
> **D)** https://\<storage-account-name\>.file.core.windows.net

**5. How many copies of your data does Azure Storage always keep in the primary region?**

> A\) One
>
> B\) Two
>
> **C)** Three
>
> D\) Six

**6. Which redundancy option replicates data synchronously across three availability zones in the primary region?**

> A\) Locally redundant storage (LRS)
>
> **B)** Zone-redundant storage (ZRS)
>
> C\) Geo-redundant storage (GRS)
>
> D\) Read-access geo-redundant storage (RA-GRS)

**7. What is the main risk of locally redundant storage (LRS)?**

> A\) Data is never encrypted
>
> B\) Data can't be stored as blobs
>
> C\) It costs more than GZRS
>
> **D)** A datacenter-level disaster can still cause data loss

**8. What does the recovery point objective (RPO) describe for geo-replicated storage?**

> **A)** The gap between the latest write to the primary region and the last write replicated to the secondary region
>
> B\) The time needed to restart a failed virtual machine
>
> C\) The number of copies kept in the primary region
>
> D\) The delay before archived blobs can be read

**9. Which option lets you read data in the secondary region before a failover occurs?**

> A\) Geo-redundant storage (GRS)
>
> B\) Geo-zone-redundant storage (GZRS)
>
> **C)** Read-access geo-redundant storage (RA-GRS)
>
> D\) Zone-redundant storage (ZRS)

**10. Which Azure Storage service offers managed file shares that use SMB or NFS?**

> A\) Azure Blobs
>
> **B)** Azure Files
>
> C\) Azure Queues
>
> D\) Azure Tables

**11. Which service provides a messaging store for reliable communication between application components?**

> A\) Azure Disks
>
> B\) Azure Tables
>
> C\) Azure Files
>
> **D)** Azure Queues

**12. Which blob access tier suits data that is rarely accessed, kept for at least 180 days and has flexible latency needs?**

> A\) Archive
>
> B\) Hot
>
> C\) Cool
>
> **D)** Cold

**13. Which statement about blob access tiers is correct?**

> A\) The archive tier can be set at the account level
>
> B\) Only the hot tier can be set on an individual blob
>
> **C)** The hot, cool and cold tiers can be set at the account level, but the archive tier can't
>
> D\) The cool tier has a higher storage cost than the hot tier

**14. What do Azure Disks provide?**

> A\) Messaging between application components
>
> B\) Managed file shares for on-premises servers
>
> C\) A NoSQL store for structured data
>
> **D)** Block-level storage volumes for Azure VMs

**15. What kind of data suits Azure Table storage?**

> A\) Virtual machine disk images
>
> **B)** Large amounts of structured, non-relational data
>
> C\) Video streamed to a browser
>
> D\) Messages of up to 64 KB

**16. What does Azure Migrate provide?**

> **A)** A hub for assessing and migrating on-premises infrastructure to Azure
>
> B\) A physical device that Microsoft ships to your datacenter
>
> C\) A command-line tool for copying blobs
>
> D\) A service that syncs Windows file servers with Azure Files

**17. A company must move tens of terabytes of data to Azure, but its network bandwidth is limited. Which service fits best?**

> A\) AzCopy
>
> B\) Azure Storage Explorer
>
> C\) Azure File Sync
>
> **D)** Azure Data Box

**18. How does AzCopy synchronize files?**

> A\) Bi-directionally, using timestamps
>
> B\) Bi-directionally, using file metadata
>
> **C)** In one direction, from a source you designate to a destination
>
> D\) It can't synchronize files at all

**19. Which tool is a graphical app for managing blobs and files that uses AzCopy behind the scenes?**

> **A)** Azure Storage Explorer
>
> B\) Azure File Sync
>
> C\) Azure Data Box
>
> D\) Azure Migrate

**20. Which service keeps a local Windows file server bi-directionally synced with Azure Files and supports cloud tiering?**

> A\) AzCopy
>
> **B)** Azure File Sync
>
> C\) Azure Storage Explorer
>
> D\) Azure Data Box

### Answer key

<details>
<summary><b>Show answers and explanations</b></summary>

1\. A — A storage account provides a unique namespace for your Azure Storage data that is reachable from anywhere over HTTP or HTTPS.

2\. C — Standard general-purpose v2 supports blobs, file shares, queues and tables with all redundancy options.

3\. B — Names must be 3 to 24 characters of numbers and lowercase letters, and unique across all of Azure.

4\. D — Azure Files uses the file.core.windows.net endpoint; blobs, queues and tables each have their own subdomain.

5\. C — Data is always replicated three times in the primary region, using either LRS or ZRS.

6\. B — ZRS spreads synchronous copies across three availability zones, so data stays available if one zone fails.

7\. D — LRS keeps all three copies in one datacenter, so a disaster that affects the whole datacenter can lose data.

8\. A — Replication to the secondary region is asynchronous, and the RPO is the interval between those two writes.

9\. C — RA-GRS and RA-GZRS add read access to the secondary region; GRS and GZRS don't allow reads until a failover.

10\. B — Azure Files provides fully managed file shares that you reach through the SMB or NFS protocols.

11\. D — Azure Queue storage holds large numbers of messages for asynchronous processing between application components.

12\. A — The archive tier is for rarely accessed data stored for at least 180 days, such as long-term backups.

13\. C — Archive can only be set at the blob level, and the cool and cold tiers trade lower storage cost for higher access cost.

14\. D — Azure Disk storage (managed disks) provides block-level volumes that Azure virtualizes and manages for VMs.

15\. B — Azure Table storage is a NoSQL store for structured, non-relational data.

16\. A — Azure Migrate is a unified hub with tools for assessing and migrating on-premises environments to Azure.

17\. D — Azure Data Box ships a physical device (up to 525 TB usable on Data Box 525) for large transfers where online transfer is too slow.

18\. C — AzCopy sync is one-directional; it doesn't sync both ways based on timestamps or other metadata.

19\. A — Azure Storage Explorer is a standalone GUI app for Windows, macOS and Linux that runs AzCopy on the backend.

20\. B — Azure File Sync keeps the server and Azure Files in sync both ways and can tier infrequently used files to the cloud.

</details>

## 2.4 · Describe Azure identity, access, and security

Study first: [2.4](2.4-identity-access-security.md)

**1. What does Microsoft Entra Connect do?**

> A\) Deploys domain controllers into your Azure region
>
> **B)** Synchronizes user identities between on-premises Active Directory and Microsoft Entra ID
>
> C\) Blocks sign-ins from unknown locations
>
> D\) Stores secrets, keys and certificates

**2. Which service provides domain join, group policy, LDAP and Kerberos/NTLM authentication without requiring you to run domain controllers?**

> A\) Microsoft Entra Connect
>
> B\) Azure Key Vault
>
> C\) Microsoft Entra External ID
>
> **D)** Microsoft Entra Domain Services

**3. How does synchronization work for a Microsoft Entra Domain Services managed domain?**

> **A)** One-way, from Microsoft Entra ID to the managed domain
>
> B\) Two-way, so resources created in the managed domain sync back to Microsoft Entra ID
>
> C\) One-way, from the managed domain to Microsoft Entra ID
>
> D\) There is no synchronization; accounts must be recreated manually

**4. Which of the following is an example of "something the user has" in multifactor authentication?**

> A\) A password
>
> B\) A fingerprint
>
> **C)** A code sent to a mobile phone
>
> D\) The answer to a challenge question

**5. What important caution applies to single sign-on (SSO)?**

> A\) It requires a separate password for every application
>
> **B)** It is only as secure as the initial authenticator
>
> C\) It cannot be combined with multifactor authentication
>
> D\) It increases the number of account lockouts

**6. Which set lists the passwordless options supported by Microsoft Entra ID?**

> **A)** Windows Hello for Business, Microsoft Authenticator and FIDO2 security keys
>
> B\) SMS codes, security questions and passwords
>
> C\) Smart lockout, banned password lists and self-service password reset
>
> D\) Azure Arc, Microsoft Intune and Azure Key Vault

**7. Which External ID capability supports Teams shared channels with external users who are not represented in your directory?**

> A\) B2B collaboration
>
> B\) External ID for customers
>
> C\) Microsoft Entra Connect
>
> **D)** B2B direct connect

**8. What helps make sure guest users keep only the access they still need?**

> A\) Azure Arc
>
> B\) Secure score
>
> **C)** Access reviews
>
> D\) Azure Policy

**9. Which sequence best describes how Conditional Access works at sign-in?**

> **A)** It collects signals, makes a decision and enforces it
>
> B\) It encrypts the data, rotates the keys and audits their use
>
> C\) It assesses, secures and defends the environment
>
> D\) It verifies explicitly, uses least privilege and assumes breach

**10. You want users to reach an application only from devices that meet your security and compliance standards. Which Conditional Access scenario applies?**

> A\) Block access from untrusted sources
>
> B\) Require managed devices
>
> **C)** Require approved client apps
>
> D\) Require MFA for administrators

**11. A group is assigned the Reader role at a subscription scope. What can its members do?**

> A\) View only the subscription settings, not the resource groups
>
> B\) Fully manage every resource in the subscription
>
> **C)** View every resource group and resource in the subscription
>
> D\) Nothing until the role is assigned again on each resource

**12. Azure RBAC is enforced on actions that pass through which service?**

> A\) Azure Key Vault
>
> B\) Microsoft Entra Connect
>
> C\) Microsoft Defender for Cloud
>
> **D)** Azure Resource Manager

**13. Which set lists the guiding principles of the Zero Trust model?**

> **A)** Encrypt, rotate and audit
>
> B\) Verify explicitly, use least privilege access and assume breach
>
> C\) Assess, secure and defend
>
> D\) Allow, deny and challenge

**14. In the defense-in-depth model, which layer uses DDoS protection to filter large-scale attacks?**

> **A)** Perimeter
>
> B\) Physical security
>
> C\) Compute
>
> D\) Application

**15. Which layer sits at the centre of the defense-in-depth model, with every other layer protecting it?**

> A\) Network
>
> B\) Identity and access
>
> C\) Perimeter
>
> **D)** Data

**16. Which statement describes encryption in transit?**

> A\) It protects data stored in databases, disks and storage accounts
>
> B\) It removes the need for encryption keys
>
> **C)** It protects data while it moves between services, applications and users
>
> D\) It verifies a user's identity before granting access

**17. Which Azure service securely stores and controls access to secrets, encryption keys and certificates?**

> A\) Microsoft Entra ID
>
> B\) Azure Policy
>
> **C)** Azure Key Vault
>
> D\) Azure Arc

**18. How can applications retrieve secrets from Key Vault at runtime without hard-coded credentials?**

> A\) By using managed identities
>
> B\) By using guest accounts
>
> **C)** By using FIDO2 security keys
>
> D\) By using domain controllers

**19. Which Defender for Cloud area groups recommendations into security controls, aligns them to the Microsoft cloud security benchmark and calculates a secure score?**

> A\) Defend
>
> **B)** Continuously assess
>
> C\) Kill-chain analysis
>
> D\) Secure

**20. What extends Defender for Cloud protection to on-premises machines?**

> A\) Microsoft Entra Connect
>
> **B)** Azure Arc
>
> C\) Azure Key Vault
>
> D\) Conditional Access

### Answer key

<details>
<summary><b>Show answers and explanations</b></summary>

1\. B — Microsoft Entra Connect bridges on-premises Active Directory and Microsoft Entra ID by synchronizing identities, so users have one consistent experience.

2\. D — Microsoft Entra Domain Services is a managed domain that Azure operates for you, which suits legacy apps that cannot use modern authentication.

3\. A — Synchronization flows one way from Microsoft Entra ID to the managed domain, and resources created in the managed domain are not synchronized back.

4\. C — A phone that receives a code is something the user has; passwords and challenge questions are something they know, and a fingerprint is something they are.

5\. B — Every later connection relies on the first sign-in, so SSO is only as secure as the initial authenticator.

6\. A — Microsoft Entra ID supports Windows Hello for Business, the Microsoft Authenticator app and FIDO2 security keys for passwordless sign-in.

7\. D — B2B direct connect sets up mutual trust with another tenant, and its users are visible in the shared channel but are not directory members.

8\. C — Access reviews let guests or decision makers recertify access so you can remove it for guests who no longer need it.

9\. A — Conditional Access gathers signals such as user, location and device, decides, and then enforces by allowing, denying or requiring MFA.

10\. B — A managed device is one that meets your standards, and Conditional Access can require access only from such devices.

11\. C — Azure RBAC is hierarchical, so permissions granted at a parent scope are inherited by all child scopes.

12\. D — Azure RBAC is enforced on any action against an Azure resource that goes through Azure Resource Manager.

13\. B — Zero Trust is built on verifying explicitly, using least privilege access and assuming breach.

14\. A — The perimeter layer uses DDoS protection and firewalls to defend against network-based attacks before they affect users.

15\. D — The data to be secured is at the centre, and all other layers work to protect it.

16\. C — Encryption in transit protects data as it moves, while encryption at rest protects data that is stored.

17\. C — Azure Key Vault is the primary Azure service for secure key and secret storage.

18\. A — Managed identities let applications fetch secrets at runtime, which reduces hard-coded credentials.

19\. D — The Secure area builds on Azure Policy and surfaces prioritized recommendations that feed the secure score.

20\. B — Deploying Azure Arc and enabling Defender for Cloud's enhanced security features extends protection to on-premises servers.

</details>

