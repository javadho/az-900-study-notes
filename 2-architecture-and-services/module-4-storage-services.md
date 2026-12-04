# Describe Azure storage services

[← Back to Describe Azure architecture and services](README.md) · [Repo home](../README.md)

> **Source:** Microsoft Learn module [Describe Azure storage services](https://learn.microsoft.com/en-us/training/modules/describe-azure-storage-services/) · study notes with summaries, diagrams and a mock exam.

## Describe Azure storage accounts

A storage account gives your Azure Storage data a unique namespace that you can reach from anywhere in the world over HTTP or HTTPS.

<img src="images/module-4-storage-services/image27.png" width="479" alt="Diagram showing the layered anatomy of an Azure Storage Account, from the account namespace to its services and redundancy options." />

When you create a storage account, you first pick the account type. The type determines which storage services and redundancy options you get, and it affects the use cases the account suits. The redundancy options, covered later in this module, are:

- Locally redundant storage (LRS)

- Zone-redundant storage (ZRS)

- Geo-redundant storage (GRS)

- Geo-zone-redundant storage (GZRS)

- Read-access geo-redundant storage (RA-GRS)

- Read-access geo-zone-redundant storage (RA-GZRS)

### Storage account types

<img src="images/module-4-storage-services/image28.png" width="490" alt="Diagram comparing four Azure Storage account types: Standard general-purpose v2, Premium block blobs, Premium file shares, and Premium page blobs." />

### Storage account endpoints

The **account name combined with a service endpoint** forms the address you use to reach each service, which gives your data its own unique namespace. Each storage service has its own endpoint format:

<img src="images/module-4-storage-services/image29.png" width="484" alt="Diagram showing five Azure Storage service endpoints branching from a central storage account, each with its unique subdomain URL." />

## Describe Azure storage redundancy

Azure Storage keeps multiple copies of your data to protect against hardware failures, outages and regional disasters. Your redundancy choice sets the balance between cost, availability and durability. Three questions drive the decision:

- How is the data replicated in the primary region?

- Is it also replicated to a second, geographically distant region to guard against regional disasters?

- Does your application need read access to the replicated data in the secondary region if the primary region becomes unavailable?

### Redundancy in the primary region

Azure always keeps **three** copies of your data in the primary region. The two primary-region options are locally redundant storage (LRS) and zone-redundant storage (ZRS).

#### Locally redundant storage (LRS)

LRS copies your data **three times within a single datacenter** in the primary region and provides at least **11 nines of durability (99.999999999%)** over a given year. It is the **lowest-cost option** and protects against **server rack and drive failures**. Because every replica stays in one datacenter, a datacenter-level disaster can still cause data loss; choose ZRS, GRS or GZRS for stronger resilience.

<img src="images/module-4-storage-services/image30.png" width="484" alt="Diagram showing the structure used for locally redundant storage." />

#### Zone-redundant storage (ZRS)

In regions that support availability zones, ZRS replicates your data synchronously across **three** availability zones in the primary region, for at least **12 nines of durability (99.9999999999%)** over a year. Data stays readable and writable even if one zone becomes unavailable, although Azure may need to complete networking updates, such as DNS repointing, during recovery. Microsoft recommends ZRS for in-region high availability and for requirements that keep data within a country or region.

<img src="images/module-4-storage-services/image31.png" width="453" alt="Diagram showing ZRS, with a copy of data stored in each of three availability zones." />

### Redundancy in a secondary region

For higher durability, you can replicate data to a secondary region that is geographically distant from the primary. You choose the primary region when you create the account, and Azure assigns the paired secondary region **from the region pairs**. The two secondary-region options are geo-redundant storage (GRS) and geo-zone-redundant storage (GZRS). **GRS uses LRS in both regions**, while **GZRS uses ZRS in the primary region and LRS in the secondary**.

By default, data in the secondary region can't be read unless a failover occurs. If the primary region becomes unavailable, you can fail over so that the secondary region becomes the primary.

**Note:** Replication to the secondary region is asynchronous, so a primary-region failure can lose recent writes. The **gap between the latest primary writes and the last secondary write** is the recovery point objective (RPO). Azure Storage typically has an RPO of under 15 minutes, but there is no SLA on how long replication takes.

#### Geo-redundant storage (GRS)

GRS copies data synchronously **three** times in the primary region (LRS) and then asynchronously to the secondary region, where it is also held as LRS. It provides at least **16 nines of durability** over a year.

<img src="images/module-4-storage-services/image32.png" width="505" alt="Diagram showing GRS, with primary region LRS replicating data to LRS in a second region." />

#### Geo-zone-redundant storage (GZRS)

GZRS pairs zone-level resilience in the primary region with geo-replication. Data is copied across **three availability zones** in the primary region and replicated to the paired secondary region using **LRS**. Microsoft recommends GZRS for workloads that need **maximum consistency, availability and disaster recovery resilience**, and it is designed for at least **16 nines of durability** over a year.

<img src="images/module-4-storage-services/image33.png" width="505" alt="Diagram showing GZRS, with primary region ZRS replicating data to LRS in a second region." />

### Read access to data in the secondary region

GRS and GZRS protect against regional outages, but the **secondary copy isn't readable before a failover.** To read secondary-region data without failing over, enable read-access geo-redundant storage (RA-GRS) or read-access geo-zone-redundant storage (RA-GZRS). Remember that the secondary data may lag behind the primary because of the RPO.

### Redundancy options at a glance

The table summarizes how the options differ.

| **Option**         | **Where the copies live**                                 | **Durability over a year** | **Secondary readable?** |
|--------------------|-----------------------------------------------------------|----------------------------|-------------------------|
| LRS                | Three copies in one datacenter                            | At least 11 nines          | No secondary region     |
| ZRS                | Three availability zones in the primary region            | At least 12 nines          | No secondary region     |
| GRS                | LRS in the primary region and LRS in the secondary region | At least 16 nines          | Only after failover     |
| GZRS               | ZRS in the primary region and LRS in the secondary region | At least 16 nines          | Only after failover     |
| RA-GRS and RA-GZRS | Same replication as GRS and GZRS                          | Same as GRS and GZRS       | Yes, without failover   |

## Describe Azure storage services

Azure Storage offers five core data services:

- **Azure Blobs:** A massively scalable object store for text and binary data, including big data analytics through Data Lake Storage Gen2.

- **Azure Files:** Managed file shares for cloud or on-premises deployments.

- **Azure Queues:** A messaging store for reliable messaging between application components.

- **Azure Disks:** Block-level storage volumes for Azure VMs.

- **Azure Tables:** A NoSQL option for structured, non-relational data.

<img src="images/module-4-storage-services/image34.png" width="497" alt="Diagram showing five Azure Storage services: Azure Blobs, Azure Files, Azure Queues, Azure Disks, and Azure Tables with brief descriptions of each." />

### Benefits of Azure Storage

- **Durable and highly available:** Redundancy options protect data from hardware failures, outages and regional incidents.

- **Secure:** The service encrypts all data written to a storage account and gives you fine-grained control over who can access it.

- **Scalable:** Built to meet the storage and performance needs of today's applications at massive scale.

- **Managed:** Azure handles hardware maintenance, updates and critical issues for you.

- **Accessible:** Reach data globally over HTTP or HTTPS using REST APIs, SDKs, Azure CLI, Azure PowerShell, the Azure portal or Azure Storage Explorer.

### Azure Blobs

Azure Blob storage is an unstructured object store for large volumes of text or binary data, suited to large uploads, media content, **log files** and **analytics datasets**. Developers store objects as blobs while Azure manages the underlying infrastructure. Blob storage is ideal for:

- Serving images or documents directly to a browser.

- Storing files for distributed access.

- Streaming video and audio.

- Backup and restore, disaster recovery and archiving.

- Storing data for analysis by an on-premises or Azure-hosted service.

#### Accessing blob storage

You can reach blobs from anywhere in the world over HTTP or HTTPS, using URLs, the Azure Storage REST API, Azure PowerShell, Azure CLI or an Azure Storage client library. Client libraries exist for several languages, including .NET, Java, Node.js, Python, PHP and Ruby.

#### Blob storage access tiers

Because access patterns change over time, blob storage offers access tiers that trade storage cost against retrieval speed:

<img src="images/module-4-storage-services/image35.png" width="513" alt="Diagram showing four Blob Storage access tiers from Hot to Archive, with increasing minimum retention periods and decreasing storage costs." />

Keep these points in mind when choosing a tier:

- The hot, cool and cold tiers can be set at the **account level** (a default for the whole storage account); the archive tier can't.

- All four tiers can be set at the **blob level** (for an individual blob), during or after upload.

- The cool and cold tiers have lower storage costs but higher access costs and lower availability SLAs.

- The archive tier has the lowest storage cost but the highest rehydration latency and access cost.

### Azure Files

Azure Files provides fully managed cloud file shares that you reach through the industry-standard Server Message Block (SMB) or Network File System (NFS) protocols. Cloud and on-premises deployments can mount a share at the same time. SMB shares work with Windows, Linux and macOS clients, while **NFS** shares work with **Linux** and **macOS** clients. SMB shares can also be cached on Windows Servers with Azure File Sync for fast access close to where the data is used.

#### Azure Files key benefits

- **Shared access:** SMB and NFS support keeps existing applications compatible.

- **Fully managed:** No server hardware or OS patching to look after.

- **Scripting and tooling:** Manage shares with Azure CLI, Azure PowerShell, the Azure portal and Storage Explorer.

- **Resiliency:** Built for high availability.

- **Familiar programmability:** Applications can use standard file I/O APIs as well as Azure SDKs and REST APIs.

### Azure Queues

Azure Queue storage holds large numbers of messages for asynchronous processing. You reach queues through authenticated HTTP or HTTPS calls, and a queue can hold millions of messages, each up to 64 KB. Queue storage is often paired with Azure Functions so that messages trigger background actions.

### Azure Disks

Azure Disk storage (managed disks) provides block-level volumes for Azure VMs. The disks are virtualized and managed by Azure, which improves resiliency and simplifies operations.

### Azure Tables

Azure Table storage is a NoSQL store for large amounts of structured, non-relational data. You access it through authenticated calls from cloud and hybrid environments.

## Identify Azure data migration options

After choosing where your data will live, you need a way to get it into Azure. Azure supports real-time (online) migration of infrastructure, applications and data through Azure Migrate, and asynchronous (offline) migration of bulk data through Azure Data Box.

<img src="images/module-4-storage-services/image36.png" width="672" alt="Diagram comparing two Azure data migration approaches: Azure Migrate for online real-time migration and Azure Data Box for physical offline bulk data transfer." />

### Azure Migrate

Azure Migrate helps you move from an on-premises environment to the cloud. It acts as a hub for assessing and migrating your on-premises datacenter to Azure, and it provides:

- **Unified migration platform:** One portal to start, run and track your migration to Azure.

- **Range of tools:** Assessment and migration tools such **as Azure Migrate: Discovery and assessment** and **Azure Migrate: Server Migration**, plus integration with other Azure services and with **independent software vendor (ISV)** offerings.

- **Assessment and migration:** Assess and migrate your on-premises infrastructure from the same hub.

#### Integrated tools

Alongside ISV tools, the Azure Migrate hub includes integrated options for discovery and assessment, server migration, database migration and web app migration.

### Azure Data Box

Azure Data Box is a physical migration service for moving large amounts of data quickly, inexpensively and reliably. Microsoft ships you a proprietary Data Box storage device with up to 80 terabytes of usable capacity, carried to and from your datacenter by a regional carrier in a rugged protective case. You order the device in the Azure portal to import data into, or export data from, Azure. You then set it up through its local web UI, connect it to your network, copy your data and ship it back. For an import, the data uploads automatically once Microsoft receives the device, and the Data Box service tracks the whole process in the Azure portal.

#### Data Box use cases

Data Box suits very large datasets (often tens of terabytes or more) when network bandwidth is limited. Common scenarios include:

- One-time bulk migration of on-premises data to Azure.

- Periodic large uploads where online transfer is too slow.

- Exporting large datasets from Azure for recovery or regulatory needs.

After an import order is uploaded, the device's disks are wiped to NIST 800-88r1 standards. For an export order, the disks are erased once the device reaches the Azure datacenter.

## Identify Azure file movement options

Alongside large-scale tools such as Azure Migrate and Azure Data Box, Azure has tools for moving or working with **individual files or small groups of files**: AzCopy, Azure Storage Explorer and Azure File Sync.

<img src="images/module-4-storage-services/image37.png" width="528" alt="Diagram comparing three Azure file movement tools: AzCopy for command-line scripted tasks, Storage Explorer for visual GUI management, and Azure File Sync for bi-directional hybrid sync." />

### AzCopy

AzCopy is a **command-line** utility for copying blobs or files **to or from** a storage account. You can upload and download files, copy files between storage accounts and synchronize files. It can also be configured to move files between Azure and other cloud providers.

**Note:** AzCopy synchronizes in **one direction only**. You designate a source and a destination, and files are copied in that direction; it doesn't sync bi-directionally based on timestamps or other metadata.

### Azure Storage Explorer

Azure Storage Explorer is a standalone app with a graphical interface for managing files and blobs in a storage account. It runs on Windows, macOS and Linux, uses AzCopy behind the scenes, and lets you upload to Azure, download from Azure or move data between storage accounts.

### Azure File Sync

Azure File Sync lets you centralize your file shares in Azure Files while keeping the flexibility, performance and compatibility of a Windows file server. Once it is installed on a local Windows server, the server stays bi-directionally synced with the files in Azure, a bit like a miniature content delivery network. With Azure File Sync you can:

- Use any protocol available on Windows Server to access data locally, including SMB, NFS and FTPS.

- Keep as many caches as you need around the world.

- Replace a failed local server by installing Azure File Sync on a new server in the same datacenter.

- Configure cloud tiering so that frequently accessed files are cached locally while infrequently accessed files stay in the cloud until requested.

### Choosing a file movement tool

The table contrasts the three tools.

| **Tool**               | **How you use it**                       | **Sync behaviour**                        |
|------------------------|------------------------------------------|-------------------------------------------|
| AzCopy                 | Command line and scripts                 | One-way copy or sync                      |
| Azure Storage Explorer | Graphical app on Windows, macOS or Linux | Upload, download or move between accounts |
| Azure File Sync        | Installed on a local Windows server      | Bi-directional sync with Azure Files      |

## Summary: why and when to use each storage service

Azure storage services all keep your data safe, durable and reachable over the internet. They differ in the kind of data they hold and in how you trade cost against access speed, durability and control.

### Where storage fits in the Azure ecosystem

- **Storage accounts:** The container for your data in Azure. Each account has a unique name and its own endpoint for each service. Use the standard general-purpose v2 type for most needs, and a premium type when you need low latency or high performance.

- **Redundancy options:** Choose how many copies of your data Azure keeps and where it keeps them. More resilience costs more.

  - **Locally redundant storage (LRS):** Three copies in one datacenter. It is the cheapest option; use it for data that is easy to recreate.

  - **Zone-redundant storage (ZRS):** Copies spread across three availability zones in one region. Use it to stay online if a zone fails.

  - **Geo-redundant storage (GRS):** LRS in your region plus a copy in a paired region. Use it to survive a regional disaster.

  - **Geo-zone-redundant storage (GZRS):** ZRS in your region plus a copy in the paired region. Use it when you need the highest availability and resilience.

  - **Read-access options (RA-GRS and RA-GZRS):** The same as GRS and GZRS, but you can read the secondary copy before any failover. Use them when your app must keep reading during an outage.

- **Azure Blobs:** Object storage for unstructured data such as images, video, logs and backups. Use the hot, cool, cold or archive tier to match cost to how often you read the data.

- **Azure Files:** Managed file shares that use SMB or NFS. Use it to replace on-premises file servers or to share files between machines.

- **Azure Queues:** A message store for passing work between parts of an application. Use it to run background tasks, often triggered by Azure Functions.

- **Azure Disks:** Block volumes for Azure virtual machines. Use them whenever a VM needs a disk.

- **Azure Tables:** A NoSQL store for large amounts of structured, non-relational data. Use it when you need simple structured data without a relational database.

- **Azure Migrate:** A hub for assessing and moving servers, databases and web apps online. Use it for a full move from on-premises to Azure.

- **Azure Data Box:** A physical device, up to 80 TB, that Microsoft ships to you. Use it for one-time or recurring bulk transfers that are too big for your network connection.

- **AzCopy:** A command-line tool for copying blobs and files, one direction at a time. Use it for scripted uploads and downloads.

- **Azure Storage Explorer:** A graphical app for managing blobs and files. Use it when you prefer a visual tool to commands.

- **Azure File Sync:** Keeps a Windows file server and Azure Files in sync both ways. Use it for fast local access to files that live in the cloud.

- **Choosing between them:** Pick the storage service by the type of data (objects, files, messages, disks or tables). Pick the redundancy option by how much loss and downtime you can tolerate against what you want to pay. Pick the movement tool by the size of the data and whether you want online, scripted, visual or hybrid transfer.

## AZ-900 Mock Exam — Azure Storage Services

Practice exam based on the storage services topics in this document only; it is not a complete AZ-900 exam. Choose the single best answer for each question. Suggested time: 25 minutes. Score: 1 point per question.

### Questions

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

3.** Which naming rule applies to a storage account?**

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

8.** What does the recovery point objective (RPO) describe for geo-replicated storage?**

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

11.** Which service provides a messaging store for reliable communication between application components?**

> A\) Azure Disks
>
> B\) Azure Tables
>
> C\) Azure Files
>
> **D)** Azure Queues

12.** Which blob access tier suits data that is rarely accessed, kept for at least 180 days and has flexible latency needs?**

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

16.** What does Azure Migrate provide?**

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

18.** How does AzCopy synchronize files?**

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

20.** Which service keeps a local Windows file server bi-directionally synced with Azure Files and supports cloud tiering?**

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

17\. D — Azure Data Box ships a physical device of up to 80 TB for large transfers where online transfer is too slow.

18\. C — AzCopy sync is one-directional; it doesn't sync both ways based on timestamps or other metadata.

19\. A — Azure Storage Explorer is a standalone GUI app for Windows, macOS and Linux that runs AzCopy on the backend.

20\. B — Azure File Sync keeps the server and Azure Files in sync both ways and can tier infrequently used files to the cloud.

</details>

