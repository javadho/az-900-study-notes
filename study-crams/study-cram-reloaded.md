# AZ-900 Study Cram Reloaded — summary

[← Study crams](README.md) · [Repo home](../README.md)

Video: [AZ-900 Azure Fundamentals Study Cram Reloaded (John Savill)](https://www.youtube.com/watch?v=tQp1YkB2Tgs&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3&index=65)

Whiteboard: [AZ-900-Whiteboard.png (GitHub)](https://raw.githubusercontent.com/johnthebrit/CertificationMaterials/main/whiteboards/AZ-900-Whiteboard.png)

*AZ-900 study notes · from John Savill's study cram whiteboard (2022) · checked against the July 2026 skills outline*

## Contents

1\. What a cloud is: benefits, models and paying for it

2\. Shared responsibility and service types (IaaS, PaaS, SaaS)

3\. Regions, sovereign clouds and availability zones

4\. Identity: Microsoft Entra ID (was Azure AD)

5\. Governance: RBAC, Azure Policy and budgets

6\. Scopes: management groups, subscriptions, resource groups

7\. Azure Resource Manager (ARM) and ways to manage Azure

8\. Resource locks, tags and blueprints

9\. Cloud Adoption Framework (CAF)

10\. Compute: VMs to serverless

11\. Azure Key Vault

12\. Networking

13\. Storage

14\. Databases

15\. Azure Marketplace

16\. Internet of Things (IoT)

17\. Data and analytics services

18\. AI services

19\. DevOps services

20\. Costs and how to reduce them

21\. Azure Advisor

22\. Azure Monitor and Service Health

23\. SLAs, service lifecycle and compliance

24\. Security: defense in depth, Defender for Cloud, Sentinel

Renamed or retired since this video (2022)

On the current exam but not covered in this video

AZ-900 exam tips

## The whole picture

The cram covers the whole AZ-900 exam on one whiteboard. It starts with **why the cloud** (agility, pay per use, HA, DR, scale), **cloud models** (public, private, hybrid) and **who manages what** (IaaS, PaaS, SaaS). Then it builds Azure from the ground up: **physical** regions and availability zones, **identity** with Entra ID, and the **logical** scopes (management groups, subscriptions, resource groups) where you apply **governance** (RBAC, Policy, budgets, locks, tags) through **Azure Resource Manager**.

Next comes a tour of **services**, each with its main use case: compute (VMs up to serverless), Key Vault, networking, storage, databases, Marketplace, IoT, data, AI and DevOps. It ends with running Azure well: **costs** and savings, **Advisor**, **Monitor** and **Service Health**, **SLAs**, and **security**. The map below groups everything into the three exam domains; each numbered section after it explains one area with a keyword table and the exam angle.

<img src="images/study-cram-reloaded/image1.png" width="620" alt="Diagram" />

*The whole whiteboard grouped by exam domain (weights from the current AZ-900 skills outline).*

## 1. What a cloud is: benefits, models and paying for it

A cloud is a big pool of capacity (compute, storage, network) that you consume through self-service, paying only for what you use. Azure is a **public** cloud; you can also run a **private** cloud on your own hardware, or mix both as **hybrid**.

On-premises spending is **CapEx**: buy servers up front and depreciate them. The public cloud is **OpEx**: pay as you go, change your mind any time, pay more when you use more and less when you use less. That suits variable workloads such as a tax firm busy a few months a year, or a fast-growing startup.

| **Keyword**                | **What it means / when to pick it**                                                        |
|----------------------------|--------------------------------------------------------------------------------------------|
| **Agility**                | Pick the right type of service and change it as needs change.                              |
| **Consumption-based**      | Pay only for what you use at any moment; no big upfront cost.                              |
| **High availability (HA)** | Service keeps running through failures, e.g. spread over racks, datacenters or AZs.        |
| **Disaster recovery (DR)** | Recover from a big event by using a region hundreds of miles away.                         |
| **Scalability**            | Pooled resources mean you don't run out; scale up or out as needed.                        |
| **Public cloud**           | Provider-hosted, multi-tenant, Internet-facing by default, many locations. Example: Azure. |
| **Private cloud**          | Cloud-style self-service on your own on-premises hardware.                                 |
| **Hybrid cloud**           | Both together, e.g. run on-premises and burst to Azure at busy times.                      |
| **CapEx**                  | Capital expenditure: pay up front, depreciate over the asset's life.                       |
| **OpEx**                   | Operational expenditure: pay as you use it. Matches the public cloud.                      |

**Exam angle:** "Pay only for what you use" = consumption-based / OpEx. "Use on-premises and Azure together" = hybrid.

## 2. Shared responsibility and service types (IaaS, PaaS, SaaS)

A full solution is a stack of layers: storage, network, compute, hypervisor, operating system, runtime, app and data. On-premises you own all of them. The further you move from IaaS to PaaS to SaaS, the more layers Microsoft runs for you, so you can focus on what makes your business different: your app and your data.

IaaS gives you a VM: full control of the OS, but you **also **patch** it, **back it up**, and **run** its** antivirus and firewall. **PaaS** gives you a platform for your code (App Service, ACI, AKS, Functions, Logic Apps). **SaaS** gives you a finished business function (Microsoft 365, Dynamics 365); you only manage things like users.

<img src="images/study-cram-reloaded/image2.png" width="560" alt="Diagram" />

*Purple = you manage it; teal = Microsoft manages it.*

| **Keyword**               | **What it means / when to pick it**                                                            |
|---------------------------|------------------------------------------------------------------------------------------------|
| **IaaS**                  | Infrastructure as a service. VMs, VM scale sets. Most control, most responsibility.            |
| **PaaS**                  | Platform as a service. You bring the app and data; Microsoft runs OS and runtime.              |
| **SaaS**                  | Software as a service. Complete app, e.g. Microsoft 365. Least responsibility.                 |
| **Shared responsibility** | Who manages each layer changes with the service type. You always own your data and identities. |

**Exam angle:** Questions often ask "who patches the OS?" You do for IaaS; Microsoft does for PaaS and SaaS.

## 3. Regions, sovereign clouds and availability zones

A **region** is a set of datacenters close together (within about a 2 ms latency envelope), such as East US. Many regions exist so you can meet **data sovereignty** rules, place services near customers, and keep a DR copy far away.

Most regions have a **region pair** in the same geopolitical boundary, hundreds of miles away (Brazil South is the exception: it pairs with South Central US). **Services like Storage and Key Vault use pairs behind the scenes**, and Azure never rolls updates to both regions of a pair at once.

Separate **sovereign** Azure environments exist for compliance: Azure China (operated by 21Vianet) and Azure US Government. Each has its own regions, network and Entra ID.

Inside a region, **availability zones** are separate buildings with independent power, cooling and networking. Each subscription sees AZ1, AZ2 and AZ3, but the mapping to physical buildings differs between subscriptions.

| **Keyword**                | **What it means / when to pick it**                                                                                                             |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| **Region**                 | Group of nearby datacenters. Pick for sovereignty, latency to users, and DR.                                                                    |
| **Region pair**            | Partner region in the same geography, used for replication and staggered updates.                                                               |
| **Sovereign cloud**        | Isolated Azure for China or US Government regulatory needs.                                                                                     |
| **Availability zone (AZ)** | Physically separate datacenter(s) within a region. Protects against a building failure.                                                         |
| **Zone-redundant**         | Service spreads itself across AZs automatically (e.g. ZRS storage, zone-redundant public IP).                                                   |
| **Zonal**                  | You pin the resource to one AZ (e.g. a **VM**); **deploy several** in different AZs for resilience. |
| **Availability set**       | VMs spread over different racks in the same datacenter. Protects against a rack failure.                                                        |

**Exam angle:** "Survive the failure of a datacenter" = availability zones. "Survive a regional disaster" = multiple regions / region pairs.

## 4. Identity: Microsoft Entra ID (was Azure AD)

**Microsoft Entra ID** (called Azure AD on the board) is Azure's cloud identity provider. It holds users, groups, devices and applications, and "speaks cloud" protocols: OpenID Connect, SAML, WS-Fed (these 3 are authentication) and OAuth 2 (authorization). Azure, Microsoft 365 and thousands of third-party apps trust it, so users need one identity instead of hundreds.

**Authentication** proves **who you are (Prove: I know (Password, PIN), I have (Token, PC), I am (Biometric))**; **authorization** decides **what you can do**. **MFA** means at least two kinds of proof. **Conditional Access** checks conditions (user risk, sign-in risk, device state, location, app) and then requires things like MFA or a compliant device before giving a token. Most companies sync their **on-premises Active Directory** to Entra ID with Entra Connect, which enables **single sign-on**.

| **Keyword**                    | **What it means / when to pick it**                                                           |
|--------------------------------|-----------------------------------------------------------------------------------------------|
| **Microsoft Entra ID**         | Cloud identity provider for Azure, Microsoft 365 and SaaS apps. Formerly Azure AD.            |
| **Authentication (AuthN)**     | Proving who you are.                                                                          |
| **Authorization (AuthZ)**      | What you're allowed to do once signed in (e.g. RBAC).                                         |
| **MFA**                        | Two or more of: something you know (password, PIN), have (phone, token, PC), are (biometric). |
| **Windows Hello for Business** | PC with TPM chip (have) unlocked by PIN or biometric: MFA in one step.                        |
| **Security defaults**          | Free, basic MFA for everyone, not granular.                                                   |
| **Conditional Access**         | If these conditions, then require these controls. Needs Entra ID P1 or P2.                    |
| **Entra Connect**              | Syncs users and groups from on-premises AD DS to Entra ID. Formerly Azure AD Connect.         |
| **SSO**                        | Sign in once, then reach many apps without being prompted again.                              |

**Exam angle:** Authentication = who you are; authorization = what you can do. Granular "require MFA when..." rules = Conditional Access.

## 5. Governance: RBAC, Azure Policy and budgets

In the old days an IT operations person checked every request before building it. Self-service cloud removes that person, so Azure has to do the checks. Three tools cover it, and all of them are **applied at a **scope** and inherited downward.**

- **RBAC** controls **who can do what**: a role (a set of actions such as Owner, Contributor, Reader, or VM Contributor) given to an identity (user, group or service principal) at a scope makes a role assignment.

- **Azure Policy** sets guardrails on **what and where** (allowed regions, allowed SKUs, require tags); it can deny, audit, or fix resources, and **groups of policies are called **initiatives.

- **Budgets** control how much you spend, with alerts on actual or forecast cost.

| **Keyword**                      | **What it means / when to pick it**                                                                 |
|----------------------------------|-----------------------------------------------------------------------------------------------------|
| **RBAC**                         | Role-based access control: who can perform which actions.                                           |
| **Owner / Contributor / Reader** | Owner: everything incl. permissions. Contributor: everything except permissions. Reader: view only. |
| **Role assignment**              | Role + identity + scope.                                                                            |
| **Azure Policy**                 | Guardrails: allowed locations, SKUs, required tags. Effects: deny, audit, remediate.                |
| **Initiative**                   | Group of policies, e.g. built-in compliance sets like NIST SP 800-53.                               |
| **Budget**                       | Spending limit at a scope; alerts on actual or forecast cost.                                       |

**Exam angle:** Restrict who can do something = RBAC. Restrict which regions or SKUs anyone can use = Azure Policy.

## 6. Scopes: management groups, subscriptions, resource groups

Under your Entra ID tenant sits a **root management group**. You can build a tree of **management groups** (up to 6 levels below the root) by environment, country or business unit, so **one policy or RBAC assignment** covers many subscriptions.

A **subscription** is the agreement and billing boundary with Microsoft (pay-as-you-go, Enterprise Agreement, etc.) and has service limits. Every resource lives in exactly one **resource group**. Resource groups can't be nested and are **not a network boundary** **(VN peering can happen in 2 different RG**); group things that share a **lifecycle** so you can delete a whole project at once.

<img src="images/study-cram-reloaded/image3.png" width="560" alt="Diagram" />

*Teal items are inherited down the hierarchy; tags are not.*

| **Keyword**          | **What it means / when to pick it**                                                     |
|----------------------|-----------------------------------------------------------------------------------------|
| **Management group** | Container for subscriptions to apply RBAC, Policy and budgets at scale. Up to 6 levels. |
| **Subscription**     | Billing and agreement boundary; has limits. Use several for isolation or structure.     |
| **Resource group**   | Logical container for resources with a common lifecycle. No nesting.                    |
| **Resource**         | Everything in Azure: VM, NIC, disk, public IP, NSG, storage account...                  |
| **Inheritance**      | RBAC, Policy, budgets and locks flow down to every child scope.                         |

**Exam angle:** Order from top to bottom: management group → subscription → resource group → resource.

## 7. Azure Resource Manager (ARM) and ways to manage Azure

Every action goes through **Azure Resource Manager**, the **management (control) plane**. Resource types come from resource providers such as Microsoft.Compute (VMs, scale sets, disks).

- The portal is great for looking around but **poor for building things at scale**.

- **Cloud Shell** gives Bash and PowerShell in the browser with nothing to install.

- The **mobile app** is for quick checks on the go.

- Azure PowerShell** (Az module)** and Azure CLI** **(Bash) run on Windows, Linux and macOS and are ideal for **scripting and automation**.

None of above are right solution to create things. For **provisioning (creating),** use **ARM templates** (JSON). They are declarative (you describe the end state, not the steps) and idempotent (run them again and nothing changes if it already matches), they **deploy in parallel**, and they fit in **Git for version control**. Bicep is a friendlier language that compiles to an ARM template. **Terraform** is the third-party option for many clouds at once.

| **Keyword**                                             | **What it means / when to pick it**                                                                                             |
|---------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **Azure Resource Manager (ARM)**                        | Single management layer for create, update and delete in Azure.                                                                 |
| **Resource provider**                                   | Defines resource types, e.g. Microsoft.Compute.                                                                                 |
| **Azure portal**                                        | Web UI. Good to explore and investigate; not for repeatable provisioning.                                                       |
| **Cloud Shell**                                         | Browser-based Bash (Azure CLI) and PowerShell, no local install.                                                                |
| **Azure PowerShell / Azure CLI**                        | Command-line tools for scripting; same capabilities, different syntax.                                                          |
| **ARM template**                                        | JSON infrastructure as code. Declarative, idempotent, parallel.                                                                 |
| **Bicep**                                               | Human-friendly IaC language that transpiles to ARM JSON.                                                                        |
| Imperative vs declarative | **Imperative = tell it how step by step (scripts). Declarative = say what outcome you want (templates).** |

**Exam angle:** Repeatable, consistent deployments = ARM templates or Bicep (infrastructure as code), not the portal.

## 8. Resource locks, tags and blueprints

**Resource locks** add an extra check on top of RBAC: CanNotDelete (change but not delete) or ReadOnly (no change or delete). They are **inherited**, and someone with permission (typically an **Owner**) must remove the lock first.

**Tags** are key:value metadata (cost center, owner, environment). They are not inherited from the resource group unless a Policy copies them. Use them to search and to filter your bill.

| **Keyword**                     | **What it means / when to pick it**                                             |
|---------------------------------|---------------------------------------------------------------------------------|
| **Resource lock**               | CanNotDelete or ReadOnly. Prevents accidental changes. Inherited.               |
| **Tag**                         | Key:value metadata for organizing and billing. Not inherited by default.        |
| **Control plane vs data plane** | Control = managing the resource via ARM. Data = using it (e.g. writing a blob). |

**Exam angle:** "Prevent accidental deletion" = resource lock. "Track cost by department" = tags.

## 9. Cloud Adoption Framework (CAF)

CAF is Microsoft's guidance for getting started the right way. It walks through **Strategy**, **Plan**, **Ready**, **Adopt** (migrate or innovate), and then **Govern** and **Manage**.

| **Keyword**                  | **What it means / when to pick it**                                                                     |
|------------------------------|---------------------------------------------------------------------------------------------------------|
| **Cloud Adoption Framework** | Best-practice guidance and steps for adopting Azure: strategy → plan → ready → adopt → govern → manage. |

**Exam angle:** Know what CAF is for; you won't be asked its details.

## 10. Compute: VMs to serverless

A **VM** is a slice of CPU, memory, storage and network. **VM sizes** differ by **vCPU-to-memory ratio**: compute optimized 1:2, general purpose 1:4, memory optimized 1:8, plus GPU, FPGA and RDMA families. An "s" in the size name means it can use premium SSD and Ultra disks.

**VM scale sets** create and delete identical VMs automatically (min, max, autoscale on CPU or a schedule).

**Azure Dedicated Host** rents you a **whole physical server** (a host that we can have a certain SKU, not different SKU); very large **isolated VM** sizes fill a host by themselves.

**Azure Batch** **runs large-scale parallel** / High-Performance Computing (HPC) jobs.

**Containers** virtualize the OS rather than the hardware, so they start almost instantly with little overhead.

- **Azure Container Instances (ACI)** runs a few containers simply;

- **AKS** is managed Kubernetes for rich orchestration (Microsoft runs the control plane, your node pools run on scale sets).

**App Service** hosts web apps, APIs and mobile back-ends.

**Serverless** means you pay for work done, and it is **event driven**.

- **Azure Functions** runs your code;

- **Logic Apps** builds workflows from drag-and-drop connectors with no or low code.

**Azure Virtual Desktop** publishes full desktops or single apps, including multi-session Windows client.

| **Keyword**                         | **What it means / when to pick it**                                             |
|-------------------------------------|---------------------------------------------------------------------------------|
| **Virtual machine**                 | IaaS. Full OS control. Choose a size family by workload.                        |
| **VM scale set (VMSS)**             | Group of identical VMs with autoscale.                                          |
| **Azure Dedicated Host**            | Whole physical server just for you (no other tenants).                          |
| **Azure Batch**                     | Large-scale parallel / high-performance computing jobs.                         |
| **Azure Container Instances (ACI)** | Run a container fast, no orchestration. Container groups share a host.          |
| **Azure Kubernetes Service (AKS)**  | Managed Kubernetes for complex container apps.                                  |
| **App Service**                     | PaaS for web apps, APIs, mobile back-ends. Windows or Linux.                    |
| **Azure Functions**                 | Serverless code triggered by events; short-lived (Durable Functions for state). |
| **Logic Apps**                      | Serverless no-code / low-code workflows using prebuilt connectors.              |
| **Azure Virtual Desktop (AVD)**     | Desktops and apps streamed from Azure; multi-session Windows.                   |

**Exam angle:** Kubernetes or rich container orchestration = AKS. Simple single container = ACI. Web app with least maintenance = App Service. Run code on an event = Functions; no-code workflow = Logic Apps.

## 11. Azure Key Vault

Key Vault stores secrets (passwords, connection strings), keys (used for crypto operations but **never exported**) and certificates (**lifecycle** and distribution), optionally backed by HSMs. Control access with RBAC (preferred; per secret) or older vault-level access policies. **Pair it with a **managed identity so an app can read its secrets without storing credentials in code.

| **Keyword**          | **What it means / when to pick it**                                                                                |
|----------------------|--------------------------------------------------------------------------------------------------------------------|
| **Key Vault**        | Secure store for secrets, keys and certificates.                                                                   |
| **Managed identity** | An Entra identity for an Azure resource, so it can access Key Vault and other services with no stored credentials. |

**Exam angle:** Anywhere a question says "store a secret, key or certificate securely", the answer is Key Vault.

## 12. Networking

A **virtual network (VNet)** lives in **one** region and **one** subscription and has one or more non-overlapping IPv4 ranges, usually private RFC 1918 ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16); IPv6 is optional (dual stack). **Subnets** divide the range, **span** all AZs, and lose 5 IP addresses each to Azure.

**Peering** connects VNets (same or different region) over **Microsoft's backbone**.

To reach on-premises, use a **VPN gateway** (encrypted tunnel over the Internet; **route-based** is the preferred type and supports point-to-site) or **ExpressRoute** (private connection that does not cross the Internet).

**NSGs** filter traffic at **layer 4** with rules on **source/destination IP**, **port and protocol**, plus **priority and allow/deny**; attach them to **subnets**. **Service tags** stand for an Azure service's IP ranges; **ASGs** tag NICs. Azure Firewall adds **layer 7** rules (FQDNs, web categories, TLS inspection in Premium) and DNAT. **User-defined routes** send traffic to it.

To reach PaaS services privately:

- a **service endpoint** lets **one subnet** through the service's firewall;

- a **private endpoint** gives the service a private IP in your VNet that **peered and on-premises** networks can use too.

Every public IP gets free **DDoS** infrastructure protection; the **paid tier** adds tuning to your app, reports and cost protection.

| **Keyword**                  | **What it means / when to pick it**                                                           |
|------------------------------|-----------------------------------------------------------------------------------------------|
| **Virtual network (VNet)**   | Private network for your resources. One region, one subscription.                             |
| **Subnet**                   | Slice of the VNet range. **Spans AZs**. Loses 5 IPs.                    |
| **VNet peering**             | Connects VNets over the Azure backbone. Ranges must not overlap.                              |
| **VPN gateway**              | Encrypted site-to-site or point-to-site tunnel over the Internet.                             |
| **ExpressRoute**             | Private, dedicated connection to Azure. Not over the Internet.                                |
| **NSG**                      | Layer 4 **allow/deny rules by IP, port, protocol**.                     |
| **Azure Firewall**           | Managed layer 4 + layer 7 firewall: **FQDN rules, DNAT, threat intel**. |
| **User-defined route (UDR)** | Override routing, e.g. next hop = firewall.                                                   |
| **Service endpoint**         | Lets a specific subnet access a PaaS service through its firewall.                            |
| **Private endpoint**         | Private IP in your VNet for a PaaS service; works from peered / on-premises networks.         |
| **DDoS protection**          | Infrastructure tier free for all; paid Network / IP Protection tuned to your resources.       |

**Exam angle:** Private connection that doesn't use the Internet = ExpressRoute. Encrypted over the Internet = VPN gateway. Filter by FQDN = Azure Firewall; by IP/port = NSG.

## 13. Storage

A **storage account** has a name, a region, a **redundancy** option and a **performance** tier. There are always 3 copies in the primary region:

- **LRS** keeps them in one datacenter,

- **ZRS** spreads them across 3 AZs,

- **GRS** adds 3 more in the paired region (asynchronously), and

- **GZRS** combines ZRS with the paired-region copy.

- **RA-** versions let you read from the secondary. **Premium accounts never offer geo-redundancy**.

Services:

- **Blob** (**block blobs** for files; **page blobs** for random read/write like VM disks; **append blobs** for logs),

- **Data Lake Storage Gen2** (real folders and POSIX ACLs on top of blob),

- **Files** (SMB/NFS shares, synced to on-premises servers with **Azure File Sync**),

- **Queues** (small FIFO messages) and

- **Tables** (schemaless key-value).

**Managed disks** sit on **page** blobs: Standard HDD, Standard SSD, Premium SSD and Ultra Disk (IOPS and throughput set independently).

**Access tiers** trade storage cost against access cost:

- hot (store more, access cheap),

- cool, and

- archive (offline, must rehydrate first).

Lifecycle management rules move or delete blobs automatically by age.

<img src="images/study-cram-reloaded/image4.png" width="560" alt="Diagram" />

*Green dots = copies in the primary region; purple dots = asynchronous copies in the paired region.*

| **Keyword**               | **What it means / when to pick it**                                                   |
|---------------------------|---------------------------------------------------------------------------------------|
| **Storage account**       | Container for Azure Storage services with a region, redundancy and performance.       |
| **LRS / ZRS**             | 3 copies in one datacenter / across 3 AZs.                                            |
| **GRS / GZRS**            | Add 3 copies in the paired region (async). RA- = read access to secondary.            |
| **Blob storage**          | Object storage: block, page and append blobs. Flat namespace.                         |
| **ADLS Gen2**             | Data Lake: hierarchical folders and ACLs on top of blob.                              |
| **Azure Files**           | Managed SMB / NFS file shares.                                                        |
| **Azure File Sync**       | Syncs Windows file servers with an Azure file share; can tier cold data to the cloud. |
| **Queue / Table storage** | Simple message queue / NoSQL key-value store.                                         |
| **Managed disks**         | VM disks: Standard HDD, Standard SSD, Premium SSD, Ultra Disk.                        |
| **Access tiers**          | Hot, cool, archive (archive is offline). Lifecycle management automates moves.        |

**Exam angle:** Survive a zone failure = ZRS. Survive a regional outage = GRS/GZRS. Rarely used, can wait hours to read = archive tier.

## 14. Databases

Rather than running a database inside a VM, use a managed **PaaS** database. **Azure SQL Database** is the most fully managed SQL option (hyperscale and serverless tiers). **Azure SQL Managed Instance** gives near-full SQL Server compatibility (CLR, cross-database queries, SQL Agent) and deploys into your VNet, which suits lift-and-shift. The **Database Migration Service** helps assess and move databases.

**Azure Database for PostgreSQL / MySQL** are managed open-source engines. **Azure Cosmos DB** is born-in-the-cloud NoSQL: multiple data models and APIs (document via NoSQL or MongoDB API, column via Cassandra, key-value, graph via Gremlin), global distribution, and a choice of **consistency levels** from strong to eventual.

| **Keyword**                               | **What it means / when to pick it**                                                          |
|-------------------------------------------|----------------------------------------------------------------------------------------------|
| **Azure SQL Database**                    | Fully managed PaaS SQL database.                                                             |
| **Azure SQL Managed Instance**            | Most SQL Server-compatible PaaS; lives in your VNet. Best for migrating existing SQL Server. |
| **Azure Database for PostgreSQL / MySQL** | Managed open-source relational databases.                                                    |
| **Azure Cosmos DB**                       | Globally distributed, multi-model NoSQL with tunable consistency.                            |
| **Database Migration Service**            | Assess and migrate on-premises databases to Azure.                                           |

**Exam angle:** Migrate SQL Server needing features SQL DB lacks = SQL Managed Instance. Global, low-latency NoSQL = Cosmos DB.

## 15. Azure Marketplace

The Marketplace lists ready-made solutions from Microsoft and third parties, often VMs with software preinstalled. Licensing is either included pay-as-you-go or bring your own license.

| **Keyword**           | **What it means / when to pick it**                                     |
|-----------------------|-------------------------------------------------------------------------|
| **Azure Marketplace** | Catalog of Microsoft and third-party solutions you can deploy in Azure. |

**Exam angle:** Need a third-party appliance quickly? Look in the Marketplace.

## 16. Internet of Things (IoT)

IoT devices send telemetry and need to receive instructions and updates securely.

| **Keyword**           | **What it means / when to pick it**                                                                                    |
|-----------------------|------------------------------------------------------------------------------------------------------------------------|
| **Azure IoT Hub**     | Registers devices and handles two-way messaging (device twins, SDKs). You write the app logic.                         |
| **Azure IoT Central** | Built on IoT Hub, adds ready-made dashboards, industry templates and rules. Little or no code.                         |
| **Azure Sphere**      | Secures devices end to end: certified microcontroller, Microsoft-maintained OS, and the Azure Sphere Security Service. |

**Exam angle:** Hub = connectivity you build on; Central = out-of-the-box app; Sphere = device security.

## 17. Data and analytics services

Data moves from a **source** to a **sink**: extract, transform, load (**ETL**). Today we often extract and load raw data into a data lake first, then transform it later (ELT), so it can be reused in new ways.

| **Keyword**                 | **What it means / when to pick it**                                                        |
|-----------------------------|--------------------------------------------------------------------------------------------|
| **Azure Data Factory**      | Orchestrates data movement and transformation pipelines (source → sink).                   |
| **Azure HDInsight**         | Managed open-source analytics: Hadoop, Spark, Kafka, Storm, HBase, Hive.                   |
| **Azure Databricks**        | Managed Apache Spark analytics platform.                                                   |
| **Azure Synapse Analytics** | One workspace combining data warehouse (formerly SQL Data Warehouse), Spark and pipelines. |

**Exam angle:** Orchestrate data pipelines = Data Factory. All-in-one analytics workspace = Synapse.

## 18. AI services

Choose between building your own model and using a prebuilt one.

| **Keyword**                                | **What it means / when to pick it**                                                          |
|--------------------------------------------|----------------------------------------------------------------------------------------------|
| **Azure Machine Learning**                 | Platform to build, train, test and deploy your own models as an API.                         |
| **Azure AI services (Cognitive Services)** | Prebuilt models: language, speech, vision, decision. Called Cognitive Services on the board. |
| **Azure Bot Service**                      | Build conversational bots that connect to many channels.                                     |

**Exam angle:** Train your own model = Azure Machine Learning. Use a ready-made model = AI services.

## 19. DevOps services

DevOps is a way of working: small frequent changes, continuous integration and delivery, and feedback loops.

| **Keyword**            | **What it means / when to pick it**                                                                        |
|------------------------|------------------------------------------------------------------------------------------------------------|
| **Azure DevOps**       | Repos, Boards (Kanban), Pipelines (CI/CD), Artifacts, Test Plans.                                          |
| **GitHub**             | Repos with strong security scanning, GitHub Actions (CI/CD and any event), Projects. The future direction. |
| **Azure DevTest Labs** | Quickly create and tear down test environments from templates, with cost controls.                         |

**Exam angle:** Spin up and auto-shut-down test VMs = DevTest Labs.

## 20. Costs and how to reduce them

Cost depends on the **resource type**, its **SKU / tier**, the **region**, and metering: does it exist, is it running, how many instances, how much work, how much is stored, how many transactions, and licensing.

Reduce cost by autoscaling, right-sizing SKUs, deallocating VMs when not needed (dev/test nights and weekends), deleting finished projects (resource groups help), using storage tiers and lifecycle rules, moving from IaaS to PaaS, and tagging an **owner** on everything. Check **Azure Advisor** weekly.

Bigger savings: **Azure Reservations** (commit for 1 or 3 years), **Azure Hybrid Benefit** (reuse Windows Server / SQL Server licenses with Software Assurance), and **Spot VMs** (deep discounts on spare capacity, but Azure can evict them). Estimate with the **pricing calculator** and compare to on-premises with the **TCO calculator**.

| **Keyword**              | **What it means / when to pick it**                                                |
|--------------------------|------------------------------------------------------------------------------------|
| **Pricing calculator**   | Estimate the cost of Azure services before you deploy.                             |
| **TCO calculator**       | Compare on-premises total cost of ownership with Azure.                            |
| **Azure Reservations**   | 1- or 3-year commitment for a big discount on steady usage.                        |
| **Azure Hybrid Benefit** | Bring existing Windows Server / SQL licenses to cut the license part of the price. |
| **Spot VMs**             | Cheap spare capacity for interruptible work (batch jobs that can resume).          |
| **Deallocate**           | Stopped and deallocated VM = no compute charge.                                    |

**Exam angle:** Steady 24/7 workload = Reservations. Interruptible batch work = Spot VMs. Already own licenses = Hybrid Benefit. Estimate Azure cost = pricing calculator.

## 21. Azure Advisor

Advisor gives personalized recommendations across five areas: **reliability**, **security**, **performance**, **operational excellence** and **cost** (e.g. resize or shut down idle VMs).

| **Keyword**       | **What it means / when to pick it**                                                          |
|-------------------|----------------------------------------------------------------------------------------------|
| **Azure Advisor** | Free recommendations on reliability, security, performance, operational excellence and cost. |

**Exam angle:** "Get recommendations to improve your environment" = Azure Advisor.

## 22. Azure Monitor and Service Health

**Metrics** from resources are stored in Azure Monitor automatically. Resource **logs** are not stored unless you add a **diagnostic setting** to send them to a **Log Analytics workspace** (query and analyse), a **storage account** (cheap long-term), or an **Event Hub** (stream to an external SIEM). Entra ID sign-in/audit logs and the subscription **activity log** exist by default.

**Alert rules** watch metrics, logs or activity-log events and fire alerts; **action groups** then send SMS or email, call a webhook, or run a Logic App. **Service Health** shows a personalized view of Azure issues, planned maintenance and health history (with root cause analysis) for the regions and services you use, and can alert you. The public **Azure status** page shows overall status for everyone.

| **Keyword**                   | **What it means / when to pick it**                                                 |
|-------------------------------|-------------------------------------------------------------------------------------|
| **Azure Monitor**             | Collects metrics and logs; alerts and visualizes.                                   |
| **Log Analytics workspace**   | Log store you query (KQL) for analysis.                                             |
| **Diagnostic settings**       | Send a resource's logs/metrics to Log Analytics, storage or Event Hub.              |
| **Alert rule / action group** | Condition that fires an alert / what happens next (email, SMS, webhook, Logic App). |
| **Azure Service Health**      | Personalized Azure issues, planned maintenance, health history for your resources.  |
| **Azure status page**         | Global public status of all Azure regions.                                          |

**Exam angle:** "Planned maintenance or past incidents that affected my services" = Service Health. "Collect and analyse logs" = Azure Monitor / Log Analytics.

## 23. SLAs, service lifecycle and compliance

An **SLA** is Microsoft's promised uptime, given in nines: 99.9% ≈ 10 minutes down per week, 99.95% ≈ 5 minutes, 99.99% ≈ 1 minute. Your design changes the SLA: VMs across 2+ AZs get 99.99%, an availability set gets 99.95%, and a single VM gets 99.9% (Premium SSD), 99.5% (Standard SSD) or 95% (Standard HDD). A **composite SLA** (several services that all must work) is lower than each one alone.

New features go **private preview → public preview → general availability (GA)**. Previews usually have no SLA and limited support. Key documents: the **Microsoft Privacy Statement**, the online services / product terms, and the **Data Protection Addendum**. The **Service Trust Portal / Trust Center** lists compliance offerings (GDPR, ISO, etc.).

| **Keyword**       | **What it means / when to pick it**                                                |
|-------------------|------------------------------------------------------------------------------------|
| **SLA**           | Uptime commitment; breaches earn service credits.                                  |
| **Composite SLA** | Multiply SLAs of dependent services; the result is lower.                          |
| **Preview vs GA** | Preview: try it, no SLA. GA: supported with an SLA.                                |
| **Trust Center**  | Microsoft's security, privacy and compliance information and compliance offerings. |

**Exam angle:** To raise a VM SLA, spread instances across availability zones. Preview features have no SLA.

## 24. Security: defense in depth, Defender for Cloud, Sentinel

**Defense in depth** stacks layers so one failure doesn't expose everything: physical, identity and access, perimeter, network, compute, application, data. Keep **CIA** in mind: confidentiality (least privilege, just-in-time), integrity (no unauthorized change), availability (e.g. DDoS protection).

**Microsoft Defender for Cloud** (formerly Azure Security Center) is the security hub: **secure score**, recommendations, compliance against standards, and enhanced plans with just-in-time VM access and threat protection, including non-Azure machines. **Microsoft Sentinel** (Azure Sentinel on the board) is a cloud **SIEM** and **SOAR** built on Log Analytics: it collects signals, detects and hunts threats, and automates responses with Logic Apps.

| **Keyword**                      | **What it means / when to pick it**                                               |
|----------------------------------|-----------------------------------------------------------------------------------|
| **Defense in depth**             | Layers: physical → identity → perimeter → network → compute → application → data. |
| **CIA triad**                    | Confidentiality, integrity, availability.                                         |
| **Microsoft Defender for Cloud** | Security posture (secure score), recommendations and workload protection.         |
| **Microsoft Sentinel**           | SIEM + SOAR: collect, detect, investigate and auto-respond.                       |

**Exam angle:** Improve and measure security posture = Defender for Cloud. Correlate logs and respond to threats = Sentinel.

## Renamed or retired since this video (2022)

Learn the new names: the current exam uses them. Old names can still appear in practice questions.

| **On the board / in the video**     | **Today**                                                                                     | **Note**                                                                                                             |
|-------------------------------------|-----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| **Azure Active Directory (AAD)**    | Microsoft Entra ID                                                                            | Same service, new name. Azure AD Connect → Microsoft Entra Connect.                                                  |
| **Azure Security Center**           | Microsoft Defender for Cloud                                                                  | Video already mentions the rename.                                                                                   |
| **Azure Sentinel**                  | Microsoft Sentinel                                                                            | Same SIEM/SOAR.                                                                                                      |
| **Cognitive Services**              | Azure AI services                                                                             | Prebuilt AI models.                                                                                                  |
| **Azure Blueprints**                | Retiring 31 Jan 2027                                                                          | Phased retirement started 31 Jul 2026. Replaced by deployment stacks and template specs. Not in the current outline. |
| **DDoS Basic / Standard**           | DDoS infrastructure protection (free) / DDoS Network Protection and DDoS IP Protection (paid) | Same idea: free platform-wide protection vs. tuned, paid protection.                                                 |
| **Blob tiers hot / cool / archive** | Hot / cool / cold / archive                                                                   | A cold tier was added between cool and archive.                                                                      |
| **Azure Germany cloud**             | Closed                                                                                        | Remaining sovereign clouds: Azure China (21Vianet) and Azure Government.                                             |

## On the current exam but not covered in this video

The skills outline was updated in July 2026. These items are listed there but the video doesn't teach them, so cover them with Microsoft Learn or Savill's full course.

| **Topic**                                         | **One-line meaning**                                                                                                    |
|---------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| **Azure Arc**                                     | Manage servers, Kubernetes and data services outside Azure (on-premises, other clouds) as if they were Azure resources. |
| **Microsoft Purview**                             | Data governance and compliance: discover, classify and protect data across your estate.                                 |
| **Azure DNS**                                     | Host DNS domains in Azure.                                                                                              |
| **Application Insights**                          | Part of Azure Monitor; monitors application performance and usage.                                                      |
| **AzCopy / Storage Explorer**                     | Command-line / GUI tools for copying data into and out of storage.                                                      |
| **Azure Migrate / Azure Data Box**                | Assess and migrate on-premises servers / ship large data offline on a physical device.                                  |
| **Entra Domain Services**                         | Managed domain (Kerberos, LDAP, Group Policy) without running domain controllers.                                       |
| **External identities, passwordless, Zero Trust** | Let partners/customers sign in (B2B/B2C); sign in without passwords; "never trust, always verify".                      |
| **Cost Management**                               | Analyse spend, set budgets and alerts in the portal.                                                                    |

## AZ-900 exam tips

- Weights: cloud concepts 25–30%, architecture & services 35–40%, management & governance 30–35%. Spend most of your time on the middle domain.

- The exam tests **which service fits a requirement**, not configuration. For each service, know its primary use case in one sentence.

- Classic pairs to keep apart: **AZ vs region pair**, **RBAC vs Policy**, **VPN vs ExpressRoute**, **NSG vs Azure Firewall**, **service endpoint vs private endpoint**, **Functions vs Logic Apps**, **ACI vs AKS**, **SQL DB vs SQL MI**, **IoT Hub vs IoT Central**, **Service Health vs Azure status**.

- Inheritance: RBAC, Policy, budgets and locks inherit down the scopes; **tags do not**.

- Use **current names** (Entra ID, Defender for Cloud, Microsoft Sentinel, Azure AI services), and don't spend time on Blueprints, which is retiring.

- On the day: split your time evenly, mark hard questions and return, never leave blanks, eliminate obvious wrong answers. Azure names are meant to be intuitive (e.g. "prevent accidental deletion" → resource lock).
