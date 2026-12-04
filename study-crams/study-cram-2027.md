# AZ-900 Study Cram 2027 — summary

[← Study crams](README.md) · [Repo home](../README.md)

Video: [AZ-900 Study Cram 2027 (John Savill)](https://www.youtube.com/watch?v=ukzA54oxToc&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3&index=65)

Whiteboard: [AZ-900-Whiteboard-2027.png (GitHub)](https://raw.githubusercontent.com/johnthebrit/CertificationMaterials/main/whiteboards/AZ-900-Whiteboard-2027.png)

*AZ-900 study notes · from John Savill's 2027 study cram whiteboard · checked against the July 2026 skills outline*

## Contents

1\. What cloud computing is

2\. Availability zones and availability sets

3\. Consumption, elasticity and cost

4\. Shared responsibility: IaaS, PaaS, SaaS

5\. Managing Azure: tools, infrastructure as code and the control plane

6\. Types of cloud: public, multicloud, private, hybrid

7\. Subscriptions and getting started

8\. Microsoft Entra ID: tenant, identities and SSO

9\. Authentication: passwords → MFA → passkeys

10\. External identities and Conditional Access

11\. Zero Trust, defense in depth, managed identity and Key Vault

12\. Subscriptions, management groups and resource groups

13\. Tags, locks and service groups

14\. Virtual machines, spot and scale sets

15\. Containers: ACI, AKS and Azure Container Apps

16\. App Service and serverless

17\. Networking

18\. DNS

19\. Storage accounts, redundancy and access tiers

20\. Azure Disks

21\. Moving data into Azure

22\. Microsoft Purview

23\. Monitoring

24\. Azure Service Health and Azure Advisor

New names and newer features in this video

Covered in the 2022 cram but dropped here

On the current exam but light or missing in this video

AZ-900 exam tips

## The whole picture

The 2027 cram is tighter than the 2022 one and follows the current exam closely. It starts with **what the cloud is**: regions, availability zones, **elasticity** and scaling, **consumption-based** cost, and the **shared responsibility** shift from IaaS to PaaS to SaaS. Then it covers how you **manage and govern** Azure (portal, CLI, Copilot, infrastructure as code, Policy through ARM) and the **types of cloud** (public, multicloud with Arc, private with Azure Local, hybrid).

Next is **identity and security**: the Entra tenant, SSO, Entra Connect, passkeys, external identities, Conditional Access, Zero Trust, defense in depth, managed identity and Key Vault. Then the **structure** (management groups, subscriptions, resource groups, tags, locks) and the **services**: VMs to serverless, networking, DNS, storage, disks, data migration and Purview. It ends with **monitoring**, Service Health and Advisor. The map below groups everything by exam domain; each section after it explains one area with a keyword table and the exam angle.

<img src="images/study-cram-2027/image1.png" width="620" alt="Diagram" />

*The whole 2027 whiteboard grouped by exam domain (weights from the current AZ-900 skills outline).*

## 1. What cloud computing is

Cloud computing delivers computing services that you reach mostly over the internet (though not only over the public internet). They run in Microsoft datacenters grouped into **regions** all over the world, and each region shows its location, the products available there, and its compliance certifications.

Having many regions matters for three reasons: **sovereignty** (rules about where data is stored or even processed, e.g. it must stay in the EU), **performance** (distance adds **latency**, so put services near users), and **resilience** (one flood can't take out a service spread across places).

Every cloud starts with the same three building blocks: **compute** (servers, GPUs for AI inferencing), **networking** and **storage**. Its real power is the many services built on top of them: databases (SQL, Cosmos DB, MySQL, PostgreSQL), analytics, integration, AI (prebuilt APIs or Azure ML for your own models), security, IoT, DevOps and migration. You use those instead of reinventing them, and build only what makes your solution different.

| **Keyword**                      | **What it means / when to pick it**                                                       |
|----------------------------------|-------------------------------------------------------------------------------------------|
| **Region**                       | A set of datacenters in one geography. Choose it for sovereignty, latency and resilience. |
| **Data sovereignty / residency** | Rules about where data must be stored or processed.                                       |
| **Latency**                      | Time for data to travel. Closer to users = lower latency = better experience.             |
| **Compute, networking, storage** | The base primitives every other cloud service builds on.                                  |

**Exam angle:** "Keep data in the EU" = pick an EU region (sovereignty). "Faster for global users" = deploy in regions near them.

## 2. Availability zones and availability sets

Most regions are split into **availability zones**. Your subscription sees three: AZ1, AZ2 and AZ3 (even if the region physically has more). Each AZ has **independent power, cooling and networking** and is usually a separate set of datacenters, so a fire or power cut only takes out one AZ.

To benefit, run **at least two instances** (ideally three), one per AZ, and ideally use more than one region too. A single VM can't use multiple zones.

**Availability sets** are older: th**ey spread VMs across racks (**fault domains**, always 3) and **update domains** (up to 20, for planned updates) inside one datacenter.** They only protect against a rack failure, so availability zones are preferred**.**

| **Keyword**                | **What it means / when to pick it**                                           |
|----------------------------|-------------------------------------------------------------------------------|
| **Availability zone (AZ)** | Separate datacenter(s) in a region with their own power, cooling and network. |
| **Availability set**       | Spreads VMs over racks in one datacenter. Survives a rack failure only.       |
| **Fault domain**           | A rack with its own power and switch. Availability sets use 3.                |
| **Update domain**          | Group updated together during planned maintenance (up to 20).                 |

**Exam angle:** "Survive a datacenter failure" = availability zones. Availability sets only protect against a rack failure.

## 3. Consumption, elasticity and cost

The cloud is **consumption-based**: you pay per second a VM runs, average storage used per month, network traffic, or AI inferencing done. That is **OpEx** (operational expenditure), unlike on-premises **CapEx**, where you buy capacity up front for your busiest day and depreciate it.

Savill's pizza-shop example: on-premises you must buy for Super Bowl Sunday (4× a normal day) and leave it idle the rest of the year. In the cloud you use **elasticity**: add instances when busy (on a schedule, or when CPU or queue length rises) and remove them when quiet. Adding or removing instances is **horizontal scaling**. Making one VM bigger (more CPU or memory) is **vertical scaling**, which usually needs a **shutdown and resize**.

More instances spread across AZs and regions also give **high availability** and **reliability** (**keep working and recover from failures**), and scaling keeps performance **predictable**. Costs depend on **resource type**, **consumption**, how **efficiently** you run (stopping and scaling), **tier**, **size**, region, **Marketplace** software charges and your **subscription type**. Estimate them with the **pricing calculator**.

To cut costs by committing: a **savings plan for compute** commits to a **fixed spend per hour** acr**oss a broad range of compute services worldwide**; **reservations** commit to a **specific resource type** in a **specific region**. Both are 1- or 3-year terms.

| **Keyword**                  | **What it means / when to pick it**                                              |
|------------------------------|----------------------------------------------------------------------------------|
| **Consumption-based**        | Pay for what you use, when you use it.                                           |
| **CapEx vs OpEx**            | CapEx = buy assets up front and depreciate. OpEx = pay as you operate (cloud).   |
| **Elasticity**               | Automatically add and remove resources to match demand.                          |
| **Horizontal scaling**       | Scale out/in: add or remove instances. Also adds resilience.                     |
| **Vertical scaling**         | Scale up/down: make one instance bigger or smaller; usually needs a restart.     |
| **High availability**        | Service keeps running during disruptions: 2+ instances, spread out.              |
| **Reliability**              | Ability to recover from failures and keep functioning (incl. regional failover). |
| **Predictability**           | Consistent performance (via scaling) and cost you can estimate.                  |
| **Pricing calculator**       | Estimate the cost of resources before deploying.                                 |
| **Savings plan for compute** | Commit to hourly compute spend, broad services, global, 1–3 years.               |
| **Reservation**              | Commit to a specific resource type in a specific region, 1–3 years.              |

**Exam angle:** Horizontal = more instances; vertical = bigger instance. **Flexible commitment across compute** = savings plan; **specific resource and region** = reservation.

## 4. Shared responsibility: IaaS, PaaS, SaaS

Think of a full solution as layers: physical datacenter, host and hypervisor (Hyper-V in Azure), operating system (Windows or Linux, including Microsoft's own **Azure Linux**), network controls, applications and their runtimes, identity and access, and finally your data, devices and accounts (users, apps and now AI agents). On-premises, you own every layer.

- **IaaS** (a VM in the cloud): Microsoft runs the datacenter, network, hosts and hypervisor; you own everything inside the VM (OS, patching, backup, middleware, network setup), with plenty of Azure tools to help.

- **PaaS** (App Service, AKS, serverless): Microsoft runs the OS too; runtime, network controls and identity become **shared**, depending on the service.

- **SaaS** (Microsoft 365, Dynamics 365): Microsoft runs almost everything. You **always** own your data, devices and accounts.

The further right you go, the less responsibility you have, but also the less flexibility (you can't log in to the OS and install anything). Go as far right as the workload allows.

<img src="images/study-cram-2027/image2.png" width="560" alt="Diagram" />

*Purple = you, amber = shared (depends on the service), teal = Microsoft.*

| **Keyword**               | **What it means / when to pick it**                                                    |
|---------------------------|----------------------------------------------------------------------------------------|
| **IaaS**                  | Infrastructure as a service. You manage the OS and everything above it. Most flexible. |
| **PaaS**                  | Platform as a service. Microsoft manages the OS; some layers are shared.               |
| **SaaS**                  | Software as a service. A complete business app that is always kept up to date.         |
| **Always yours**          | Data, devices and accounts, in every model.                                            |
| **Hyper-V / Azure Linux** | Azure's hypervisor / Microsoft's own Linux distribution for VMs and containers.        |

**Exam angle:** **Who patches the OS? You in IaaS, Microsoft in PaaS and SaaS. Who owns the data? Always you**.

## 5. Managing Azure: tools, infrastructure as code and the control plane

Ways to manage Azure:

- the **portal** (intuitive; good for looking, not for making changes),

- the **Azure CLI** (Bash style),

- **Azure PowerShell** (cross-platform, great for scripts),

- **REST APIs**, and

- **Cloud Shell** (CLI or PowerShell in the browser, already signed in as you, with durable storage in a storage account and nothing to install).

- **Azure Copilot** adds AI to troubleshoot, deploy, optimize and look things up in the docs.

For deployments, use **infrastructure as code (IaC)**. It is **declarative** (you **describe the end state**, not the steps) and **idempotent** (you can rerun it safely; it fixes **configuration drift** instead of failing). Formats: **Bicep** (native, human friendly), **ARM JSON templates**, and **Terraform** (third party, works across clouds).

Every management request goes through **Azure Resource Manager (ARM)**, the control plane, and nothing bypasses it. That is why **Azure Policy** can be enforced there: self-service users are kept within your governance rules. On-premises an IT ops person checked each request; in the cloud you set up governance and policies **before** anything else.

| **Keyword**                          | **What it means / when to pick it**                                          |
|--------------------------------------|------------------------------------------------------------------------------|
| **Azure portal**                     | Web UI. Good to explore; avoid for changes at scale.                         |
| **Azure CLI / Azure PowerShell**     | Command-line tools for scripting and automation.                             |
| **Cloud Shell**                      | Browser-based CLI and PowerShell, pre-authenticated, no install.             |
| **Azure Copilot**                    | AI assistant in the portal for troubleshooting, deployment and optimization. |
| **Infrastructure as code (IaC)**     | Define resources in files. Declarative and idempotent.                       |
| **Bicep / ARM template / Terraform** | Azure-native IaC / JSON form ARM uses / multi-cloud third party.             |
| **Azure Resource Manager (ARM)**     | The control plane every management action goes through.                      |
| **Governance & compliance**          | Company and regulatory standards; enforced with Policy and IaC.              |

**Exam angle:** Repeatable deployment without drift = infrastructure as code. Browser shell with no install = Cloud Shell.

## 6. Types of cloud: public, multicloud, private, hybrid

- **Public cloud** (Azure, AWS, GCP): available to the general public and shared by many customers, isolated from each other by software (hypervisor, network, storage).

- Using more than one public cloud is **multicloud**, chosen for features, locations, commercial reasons, or resilience against a whole-cloud issue. It adds operational and security complexity.

- **Private cloud** runs on infrastructure dedicated to you (your datacenter or a colo) with cloud features like self-service and pooling, but limited to the capacity you bought.

- **Hybrid cloud** combines private and public, e.g. keep regulated or mainframe-anchored work on-premises and burst peaks to Azure.

**Azure Arc** extends the Azure control plane (ARM) to things outside Azure, such as servers, Kubernetes clusters and services running on them, so you get consistent tagging, identity, updates and policy acr**oss clouds and on-premises.**

Azure Local is Microsoft's private-cloud option: partner hardware running Azure Local software (OS, hypervisor, storage), managed through Arc, and able to run **air-gapped**.

| **Keyword**       | **What it means / when to pick it**                                           |
|-------------------|-------------------------------------------------------------------------------|
| **Public cloud**  | Shared, multi-tenant, available to anyone. Azure is one.                      |
| **Multicloud**    | Using more than one public cloud provider.                                    |
| **Azure Arc**     | Extends ARM to servers, Kubernetes and services outside Azure.                |
| **Private cloud** | Cloud-style capabilities on infrastructure dedicated to you.                  |
| **Hybrid cloud**  | Private + public together; e.g. burst peaks to Azure.                         |
| **Azure Local**   | Azure's private-cloud stack on partner hardware; uses Arc; can be air-gapped. |

**Exam angle:** Manage on-premises or other-cloud servers from Azure = Azure Arc. Using AWS and Azure together = multicloud.

## 7. Subscriptions and getting started

You need a **subscription** to use Azure. Normally it's **pay-as-you-go**. To learn, the **free account** gives a credit to spend in the first 30 days, some services free for 12 months, and 65+ always-free services (the video quotes \$200). Students get a smaller credit plus free developer tools. Check the Azure free account page for current amounts.

| **Keyword**       | **What it means / when to pick it**                                         |
|-------------------|-----------------------------------------------------------------------------|
| **Subscription**  | What you create resources in; billing and access boundary.                  |
| **Pay-as-you-go** | Pay for what you use, no commitment.                                        |
| **Free account**  | Starter credit for 30 days + 12-month free services + always-free services. |

**Exam angle:** Know the free account's three parts: short-term credit, 12-month free services, always-free services.

## 8. Microsoft Entra ID: tenant, identities and SSO

An **Entra tenant** (also called a **directory**) is the home for all your identities. A business using Microsoft 365 already has one; an individual gets one created automatically, with a default domain you can replace with a custom one. It holds users**, **service principals** (apps), **agent identities** (AI agents), **groups**, **devices** and **policies.

Many cloud services and even on-premises apps can trust the tenant for authentication. That gives **single sign-on**: one account and one strong credential for many services, and when someone leaves you disable one account instead of 50.

Entra Connect syncs users from on-premises **AD DS** to Entra; AD is the **source of authority** today, though that is starting to move to Entra or to HR systems. **Entra Domain Services** creates a managed domain from your tenant for cloud apps that still need Kerberos or LDAP when AD DS isn't available or reachable. Kerberos is the ticket-based protocol that proves who a user is, and LDAP is how apps look up users, groups and attributes in a directory; both are older on-premises protocols, used by legacy apps. Modern cloud apps instead use OAuth 2.0, OpenID Connect or SAML with Entra ID.

| **Keyword**                  | **What it means / when to pick it**                                                |
|------------------------------|------------------------------------------------------------------------------------|
| **Entra tenant / directory** | Your organization's identity home: users, apps, agents, groups, devices, policies. |
| **Service principal**        | Identity for an application.                                                       |
| **Agent identity**           | Identity for an AI agent.                                                          |
| **Single sign-on (SSO)**     | Sign in once, use many Entra-integrated services.                                  |
| **Entra Connect**            | Syncs identities from on-premises AD DS to Entra ID.                               |
| **Source of authority**      | The system where accounts are created and owned (AD today, moving to Entra/HR).    |
| **Entra Domain Services**    | Managed domain (Kerberos, LDAP) for legacy apps in the cloud.                      |

**Exam angle:** Legacy app in Azure needs Kerberos but no domain controllers = **Entra Domain Services**. Sync on-premises AD to the cloud = Entra Connect.

## 9. Authentication: passwords → MFA → passkeys

**Passwords** alone are too weak. **MFA** needs two or more of: something you **know** (PIN), **have** (phone, token, USB key) and **are** (biometric). MFA is far better but can still be **phished**: a user can be tricked into approving a sign-in for an attacker or typing a code into a fake site.

**Passkeys** use public-key cryptography **bound to a device** and **to a specific site**. They need proximity (phone via Bluetooth/NFC, a USB key, or the PC's TPM), so an attacker can't get you to approve them remotely, and they won't work on a look-alike site. They are **phishing-resistant** and still strong authentication (the device you have, unlocked by a PIN or biometric).

<img src="images/study-cram-2027/image3.png" width="560" alt="Diagram" />

*The authentication journey on the 2027 board.*

| **Keyword**      | **What it means / when to pick it**                                            |
|------------------|--------------------------------------------------------------------------------|
| **MFA**          | Two or more factor types: know, have, are.                                     |
| **Phishing**     | Tricking a user into authenticating for an attacker or on a fake site.         |
| **Passkey**      | Phishing-resistant, device- and site-bound credential using public-key crypto. |
| **Passwordless** | Signing in without a password, e.g. passkeys, Windows Hello.                   |

**Exam angle:** Strongest, phishing-resistant sign-in = passkeys.

## 10. External identities and Conditional Access

To work with people from another company without creating accounts for them, use **B2B**: they appear in your tenant as an **external identity** (guest) but sign in with their own identity provider (another Entra tenant, Gmail, etc.), and you give that object access. **B2B direct connect** (between tenants) is mainly for Teams shared channels. For your **customers**, **create a separate Entra tenant** for consumer accounts with customizable sign-up and sign-in flows; never put them in your organization's tenant.

**Conditional Access** runs every time an identity asks for a token. You target** users, roles, guests or agents and specific apps**, **check **conditions (user risk, sign-in risk, insider risk from Purview, device platform, location, app), then grant** or **block access, or **require things like MFA, **phishing-resistant MFA (passkey)** or a **compliant device. It is a different thing from Azure Policy.

| **Keyword**                    | **What it means / when to pick it**                                           |
|--------------------------------|-------------------------------------------------------------------------------|
| **B2B collaboration**          | Guest/external identity in your tenant; signs in at their own IdP.            |
| **B2B direct connect**         | Tenant-to-tenant trust, mainly for Teams shared channels.                     |
| **Customer (external) tenant** | Separate tenant for consumer sign-up and sign-in.                             |
| **Conditional Access**         | If these signals, then grant/block or require MFA, passkey, compliant device. |

**Exam angle:** Partner users with their own accounts = B2B. Require a passkey from risky sign-ins = Conditional Access (not Azure Policy).

## 11. Zero Trust, defense in depth, managed identity and Key Vault

**Zero Trust** principles:

- **verify explicitly** (authenticate every request using many signals, so evidence → risk → policy → control),

- **least privilege** (only the permissions needed right now; elevate just in time with **Privileged Identity Management**) and

- **assume breach** (segment the network, encrypt everything, minimize public endpoints, gather signals to detect and disrupt).

**Defense in depth** stacks layers:

- **physical** (building and hardware access),

- **identity & access** (passkeys, least privilege, auditing, Conditional Access),

- **perimeter** (firewalls, DDoS protection),

- **network** (segment, deny by default),

- **compute** (patch with safe, ringed rollout; lock down RDP/SSH),

- **application** ("shift left": find code and dependency issues early) and

- **data**.

Avoid secrets entirely with **managed identities**: an identity that belongs to an Azure resource, so a VM can be granted access to a data source with no stored secret. If you must have secrets, keys or certificates, store them in **Azure Key Vault**: **secrets** you **write and read back**, **keys** used **inside the vault and normally not exportable**, and **certificates** (X.509) with **lifecycle and renewal**.

For data: **discover** it, **classify and label** it, then **protect** it: always encrypted at rest in Azure, encrypted in transit (TLS 1.2+), with strong access controls. Microsoft **Defender** products cover the whole stack.

| **Keyword**                              | **What it means / when to pick it**                                       |
|------------------------------------------|---------------------------------------------------------------------------|
| **Zero Trust**                           | Verify explicitly, least privilege, assume breach.                        |
| **Privileged Identity Management (PIM)** | Just-in-time, time-limited elevation of privilege.                        |
| **Defense in depth**                     | Layers: physical → identity → perimeter → network → compute → app → data. |
| **Shift left**                           | Find security problems earlier in the development lifecycle.              |
| **Managed identity**                     | Built-in identity for an Azure resource; no secrets to store.             |
| **Azure Key Vault**                      | Secure store for secrets, keys and certificates.                          |
| **Encryption at rest / in transit**      | Stored data always encrypted in Azure / TLS 1.2+ on the wire.             |

**Exam angle:** "Never trust, always verify" = Zero Trust. App needs a DB connection with no stored credential = managed identity. Must store a secret = Key Vault.

## 12. Subscriptions, management groups and resource groups

Every resource lives in a **subscription**, which is mainly a billing boundary and a default access-control** boundary**. Use separate subscriptions for workloads, departments or environments (dev/test). A subscription **trusts **exactly one Entra tenant, and **only identities from that tenant** can be given roles on it.

Group subscriptions into **management groups**. Each tenant has one **tenant root group**; under it you can build up to **6 levels** (not counting the root), up to 10,000 management groups. Each management group or subscription **has **only one parent.

Inside a subscription, **resource groups** hold resources that **share a **lifecycle (created, run and decommissioned together) and usually the **same permissions and policies**. A resource is in exactly one resource group, resource groups can't be nested, and **they are not a boundary of use: a VM in one RG can use a VNet in another**.

A **role assignment** = **an identity** (user, group, managed identity) + a role (a set of actions, e.g. Owner, Contributor) + **a **scope.

RBAC, Azure Policy (control or audit, grouped into **initiatives** such as regulatory baselines; e.g. allowed regions, no expensive SKUs in dev, require private endpoints or TLS) and budgets (alerts on actual or forecast spend, part of **Cost Management**) can be applied at **management group**, **subscription** and **resource group** level. They are **inherited**, and the effective result is the **sum**. Keep permissions narrow high up and get more specific nearer the resources. **Budgets can't be set on a single resource.**

<img src="images/study-cram-2027/image4.png" width="560" alt="Diagram" />

*Where each governance setting can be applied, and whether it inherits.*

| **Keyword**                   | **What it means / when to pick it**                                |
|-------------------------------|--------------------------------------------------------------------|
| **Subscription**              | Billing + default access boundary. Trusts one Entra tenant.        |
| **Tenant root group**         | Top management group; one per tenant.                              |
| **Management group**          | Groups subscriptions; up to 6 levels below root; one parent each.  |
| **Resource group**            | Container for resources with a common lifecycle. No nesting.       |
| **Role assignment**           | Identity + role + scope.                                           |
| **RBAC**                      | Role-based access control: who can do what.                        |
| **Azure Policy / initiative** | Enforce or audit rules at the control plane / a group of policies. |
| **Budget / Cost Management**  | Spend thresholds and alerts; cost analysis by dimension and time.  |

**Exam angle:** Apply a policy to many subscriptions at once = assign it at a management group. RBAC, Policy and budgets inherit down.

## 13. Tags, locks and service groups

**Tags** are key:value metadata (owner, project, cost center, environment, security level) on subscriptions, resource groups and resources, but not management groups. A resource can have up to about 50. Tags are not inherited**;** use Policy to require or copy them.

**Locks** apply at subscription, resource group and resource level (**not management group**) and are inherited. **CanNotDelete**: read and modify, but no delete. **ReadOnly**: read only. Remove the lock before the action. Locks **only affect the **control plane (managing the resource), not the **data plane** (using it): a read-only storage account still lets you create or delete blobs.

**Service groups** are logical folders for viewing your estate; one resource can appear in several, regardless of where it is deployed. The **Service Trust Portal** has Microsoft's security, privacy and compliance information.

| **Keyword**                     | **What it means / when to pick it**                             |
|---------------------------------|-----------------------------------------------------------------|
| **Tag**                         | Key:value metadata. Sub, RG or resource. Not inherited.         |
| **CanNotDelete lock**           | Can read and modify, can't delete.                              |
| **ReadOnly lock**               | Can read only; no modify or delete.                             |
| **Control plane vs data plane** | Managing a resource via ARM vs using what it does (e.g. blobs). |
| **Service group**               | Logical grouping of resources for visibility only.              |
| **Service Trust Portal**        | Microsoft compliance reports and privacy/security information.  |

**Exam angle:** Prevent accidental deletion = CanNotDelete lock. Locks don't stop data-plane actions. Tags don't inherit.

## 14. Virtual machines, spot and scale sets

A VM's **shape** comes from vCPUs (Intel, AMD or ARM), memory, remote-storage throughput, network bandwidth, GPUs, local temp disk and disk controller. Ratios define the **family**: **A** entry level, **B** burstable (a CPU baseline that earns credits to burst), **D** general purpose, **F** compute optimized, **E** memory optimized, **L** storage optimized (large fast local NVMe), **N** GPU, **H** HPC. A capital **C** sub-family means confidential (encrypted in use). Lowercase letters add features: **a** AMD, **p** ARM, **d** local temp disk, **s** premium storage. Then comes a version number.

Pick the family for the workload (database → E, domain controller → D, cache → L), then size it, and prefer several smaller VMs. **Spot** VMs use spare capacity cheaply but can be **evicted**; good for resumable, non-urgent jobs like rendering. **Spot plus** (preview) costs a bit more and aims for at least an hour of runtime; evictions in the first hour aren't charged.

**VM scale sets** add and remove identical VMs with scaling rules (CPU above 80% → add 2; below 20% → remove 1; queue depth). **Azure Virtual Desktop** builds on this to give users a full desktop or a single app.

| **Keyword**               | **What it means / when to pick it**                                                         |
|---------------------------|---------------------------------------------------------------------------------------------|
| **VM family**             | Shape of CPU/memory/storage. B burstable, D general, E memory, F compute, L storage, N GPU. |
| **Burstable (B-series)**  | Baseline CPU; banks credits to burst.                                                       |
| **Confidential VM (C)**   | Data encrypted while in use.                                                                |
| **Spot VM**               | Cheap spare capacity; can be evicted. For interruptible work.                               |
| **Spot plus (preview)**   | Pricier than Spot, aims for 60+ minutes; no charge if evicted in the first hour.            |
| **VM scale set (VMSS)**   | Group of VMs with autoscale rules.                                                          |
| **Azure Virtual Desktop** | Hosted desktops or apps for users.                                                          |

**Exam angle:** Interruptible batch job, lowest cost = Spot VM. Automatically add VMs when busy = VM scale set.

## 15. Containers: ACI, AKS and Azure Container Apps

A VM runs a full OS per instance; a container** shares the host's kernel but runs in its own isolated sandbox** (namespaces, process list, resource limits). Containers **start from an **image** made of **layers that packages the app, dependencies and runtime (but not the kernel). The format started **with Docker** and is now the **OCI** standard, so code runs the same everywhere ("works on my machine" goes away).

- **Azure Container Instances (ACI)**: run one or more containers quickly with no VMs or orchestration.

- **Azure Kubernetes Service (AKS)**: managed Kubernetes orchestration; Microsoft runs the control plane, and your **node pools** are VMs that host the containers (**pods**).

- **Azure Container Apps (ACA)**: sits on top of AKS and hides it, adding advanced scaling, Dapr for **microservices**, better networking and app lifecycle.

| **Keyword**              | **What it means / when to pick it**                                                |
|--------------------------|------------------------------------------------------------------------------------|
| **Container**            | Isolated app sandbox sharing the host OS kernel. Lighter than a VM.                |
| **Container image**      | Layered package of app + dependencies (OCI standard).                              |
| **ACI**                  | Run containers quickly, no orchestration.                                          |
| **AKS**                  | Managed Kubernetes; you manage node pools.                                         |
| **Azure Container Apps** | Serverless-style containers on AKS for microservices, without managing Kubernetes. |

**Exam angle:** **Simple container fast = ACI. Full Kubernetes control = AKS. Microservices without managing Kubernetes = Container Apps.**

## 16. App Service and serverless

**Azure App Service** is the original **PaaS**: a fully managed platform for web apps and REST API apps on Windows or Linux. Apps share capacity in an **App Service plan**. Deploy code (.NET, Java, Node.js, Python) or **a container image**. It includes **load balancing, autoscaling, built-in authentication and **deployment slots (warm up and test in staging, swap to production, swap back if there's a problem).

With **VMs, containers and App Service** you still **pay for provisioned capacity**. **Serverless** is **event-driven** (HTTP request, queue message, timer) and you pay only for **work done**. **Azure Functions** runs your **code**, with **input and output bindings** to other data. **Logic Apps** is **low-code**: a graphical designer with a big library of prebuilt connectors to Azure, third-party and on-premises systems, and it can call a Function.

| **Keyword**          | **What it means / when to pick it**                         |
|----------------------|-------------------------------------------------------------|
| **App Service**      | Managed PaaS for web apps and APIs.                         |
| **App Service plan** | The shared capacity your apps run on.                       |
| **Deployment slots** | Staging and production slots you can swap.                  |
| **Serverless**       | Event-driven; pay only for execution.                       |
| **Azure Functions**  | Serverless code triggered by events; input/output bindings. |
| **Logic Apps**       | Low-code workflows using prebuilt connectors.               |

**Exam angle:** Web app with zero-downtime swaps = App Service deployment slots. Run code on an event = Functions; no-code workflow = Logic Apps.

## 17. Networking

A **virtual network (VNet)** lives in one subscription and one region, so four regions means at least four VNets. It has one or more private IPv4 address spaces (IPv6 optional for dual stack) and is divided into **subnets**. A **VM** isn't placed directly in a network: it **attaches to a **network interface card (NIC), and the **NIC attaches to a subnet** and gets its IP from it.

You can give a NIC a **public IP**, but usually you expose services through a **load balancer** with the public IP and several VMs behind it (or Application Gateway / WAF). **Network security groups (NSGs)** are **sets of allow/deny rules** (e.g. allow HTTPS from the internet to subnet 1) **applied to subnets**.

**Peering** connects VNets across regions and subscriptions; **address ranges must not overlap**. A **VPN gateway** connects one machine (**point-to-site**) or a whole office or datacenter (**site-to-site**), encrypted but over the internet. **ExpressRoute** is private: an ExpressRoute gateway maps to a circuit at a peering (meet-me) location on **Microsoft's backbone**, and a provider supplies the last mile to you. Private peering reaches your VNets; Microsoft services like Dynamics 365 can be reached privately too. ExpressRoute Global Reach links your own locations through Microsoft's backbone. The two gateway types are separate.

<img src="images/study-cram-2027/image5.png" width="560" alt="Diagram" />

*VNet building blocks and the two ways to connect your locations.*

| **Keyword**                   | **What it means / when to pick it**                                       |
|-------------------------------|---------------------------------------------------------------------------|
| **Virtual network (VNet)**    | Private network in one region and one subscription.                       |
| **Subnet**                    | Slice of the VNet's address space.                                        |
| **NIC**                       | Attaches a VM to a subnet; gets the IP.                                   |
| **Public IP / load balancer** | Expose to the internet, ideally via a load balancer in front of many VMs. |
| **NSG**                       | Allow/deny rules controlling traffic flow, usually on subnets.            |
| **VNet peering**              | Connect VNets (any region or subscription); no overlapping IPs.           |
| **VPN gateway**               | Encrypted tunnel over the internet: point-to-site or site-to-site.        |
| **ExpressRoute**              | Private connection via a peering location; not over the internet.         |
| **ExpressRoute Global Reach** | Connect your own sites to each other over Microsoft's backbone.           |

**Exam angle:** One laptop to Azure = point-to-site VPN. Office to Azure over the internet = site-to-site VPN. Private, no internet = ExpressRoute.

## 18. DNS

DNS turns friendly names into IP addresses. Azure DNS** hosts **public zones (e.g. your company domain, made authoritative so anyone on the internet can resolve it). Azure Private DNS zones are linked to **VNets**; VMs can register automatically and resolve each other privately.

| **Keyword**           | **What it means / when to pick it**                                                   |
|-----------------------|---------------------------------------------------------------------------------------|
| **Azure DNS**         | Host public DNS zones in Azure.                                                       |
| **Azure Private DNS** | Private zones linked to VNets for **internal** name resolution. |

**Exam angle:** Host your public domain's records in Azure = Azure DNS. Name resolution inside VNets = Private DNS.

## 19. Storage accounts, redundancy and access tiers

A **storage account** lives in one region; nearly always choose **general purpose v2**. Its services:

- **Blob** (**block** for unstructured files like documents, images and video; **page** for random access like OS disks; **append** for logs and audit trails),

- **Files** (SMB for Windows, NFS for Linux),

- **Queues** (messages) and

- **Tables** (basic NoSQL, now less used).

**Performance**: **premium** (SSD) or **standard** (HDD); there is also a special premium files account.

**Redundancy**: there are always 3 copies. **LRS** keeps them in one AZ, **ZRS** across 3 AZs, **GRS** adds 3 copies in the **paired region** (same geopolitical area, hundreds of miles away), and **GZRS** combines ZRS with the paired copy (not spread across AZs on the paired side). RA- versions give read access to the copy through a separate endpoint (**not for Files**). Premium never offers geo-redundancy**: LRS or ZRS only**.

**Access tiers** (standard blob and Data Lake): **hot**, **cool**, **cold** and **archive** (offline; rehydrate before use). Hotter means more for storage, less per access. Minimum stays: cool 30 days, cold 90, archive 180 (you pay for that time even if you delete early). **Move data automatically with **lifecycle management rules or smart tier (automatic, no rules). **Turbo** (preview) puts a chosen share of data on SSD.

<img src="images/study-cram-2027/image6.png" width="560" alt="Diagram" />

*Green dots = copies in the primary region; purple dots = asynchronous copies in the paired region.*

| **Keyword**                           | **What it means / when to pick it**                                  |
|---------------------------------------|----------------------------------------------------------------------|
| **General purpose v2**                | Standard storage account type for almost everything.                 |
| **Block / page / append blob**        | Files and media / random-access disks / logs.                        |
| **Azure Files**                       | Managed SMB and NFS shares.                                          |
| **Queue / Table**                     | Messaging / simple NoSQL.                                            |
| **Premium vs standard**               | SSD vs HDD. Premium has no geo-redundancy.                           |
| **LRS / ZRS**                         | 3 copies in one AZ / across 3 AZs.                                   |
| **GRS / GZRS**                        | Plus 3 copies in the paired region. RA- = readable secondary.        |
| **Hot / cool / cold / archive**       | Frequent → rare access. Archive is offline. Minimums 30/90/180 days. |
| **Lifecycle management / smart tier** | Rule-based / automatic movement between tiers.                       |

**Exam angle:** Survive an AZ failure = ZRS. Survive a region failure = GRS/GZRS. Keep 7 years, can wait hours = archive.

## 20. Azure Disks

**Azure Disks** (formerly managed disks) are used mainly by **VMs** and are **page** blobs behind the scenes. Types, from slowest to fastest: **Standard HDD**, **Standard SSD**, **Premium SSD**, **Premium SSD v2** and **Ultra Disk**. For the first three, performance grows roughly **in line with** size. For **Premium SSD v2** and **Ultra**, you set capacity and separately dial **IOPS** and **throughput**, and can change them while the disk is in use. IOPS is how many read or write operations a disk handles per second (key for databases with many small requests); throughput is how much data it moves per second, in MB/s (key for large transfers like backups).

| **Keyword**                                   | **What it means / when to pick it**                      |
|-----------------------------------------------|----------------------------------------------------------|
| **Standard HDD / Standard SSD / Premium SSD** | Performance scales with disk size.                       |
| **Premium SSD v2 / Ultra Disk**               | Set IOPS and throughput independently; change them live. |

**Exam angle:** Need very high IOPS without buying a huge disk = Premium SSD v2 or Ultra Disk.

## 21. Moving data into Azure

**Online** (over the network):

- **Azure Catalyst** (formerly **Azure Migrate**) uses AI to discover, assess and migrate servers, databases and apps together.

- **Azure Storage Mover** orchestrates large-scale copy jobs.

- **AzCopy** is a command-line tool for copies you drive yourself.

- **Azure File Sync** keeps Windows file servers in sync through an Azure file share and can tier cold data to the cloud.

**Offline**:

- **Azure Data Box** is a device shipped to you (120 TB or 525 TB usable). You copy data onto it and it's shipped back and imported into your storage account (block blob, page blob, Azure Files).

- **Data Box Disk** suits smaller jobs (about 7 TB usable per the video). Use offline when the network would take too long or you don't have the bandwidth.

| **Keyword**                                 | **What it means / when to pick it**                                     |
|---------------------------------------------|-------------------------------------------------------------------------|
| **Azure Catalyst (formerly Azure Migrate)** | Discover, assess and migrate servers, databases and apps, with AI help. |
| **Azure Storage Mover**                     | Managed, orchestrated large-scale migration jobs.                       |
| **AzCopy**                                  | Command-line copy to/from storage.                                      |
| **Azure File Sync**                         | Sync Windows file servers with Azure Files; cloud tiering.              |
| **Azure Data Box / Data Box Disk**          | Ship physical devices for offline transfer of large data.               |

**Exam angle:** Huge data, slow or no network = Data Box. Assess and migrate servers = Azure Catalyst (Azure Migrate).

## 22. Microsoft Purview

Data can be in storage accounts, other clouds, SaaS apps or on-premises. You can't protect what you don't know about, so discover it, classify it (apply **labels** such as confidential or PII), then protect it with information protection and **data loss prevention (DLP)**. **Microsoft Purview** is Microsoft's solution to govern and protect data across all of these.

| **Keyword**           | **What it means / when to pick it**                                      |
|-----------------------|--------------------------------------------------------------------------|
| **Microsoft Purview** | Data governance and protection: discover, classify/label, protect (DLP). |

**Exam angle:** Discover and classify sensitive data across the estate = Microsoft Purview.

## 23. Monitoring

Resources constantly produce telemetry. **Entra** has sign-in, audit and provisioning logs and Identity Protection risk signals. Azure's **activity log** records every control-plane action (create, modify, delete) and can be filtered per resource. Most resources emit **metrics** (time-series values like CPU %) by default.

Other logs must be turned on with **diagnostic settings**, which choose what to collect and where to send it: **Log Analytics** (Azure Monitor Logs; query and analyse), a **storage account** (cheapest, long-term, harder to use) or **Event Hub** (publish/subscribe to external tools and partner SIEMs). Visualize with dashboards. Security tools like **Defender** gather signals from everywhere into a workspace to detect and disrupt threats.

| **Keyword**                 | **What it means / when to pick it**                          |
|-----------------------------|--------------------------------------------------------------|
| **Activity log**            | Record of control-plane operations in Azure.                 |
| **Metrics**                 | Time-series numbers, collected by default.                   |
| **Diagnostic settings**     | Choose resource logs/metrics and send them to a destination. |
| **Log Analytics workspace** | Store and query logs (Azure Monitor Logs).                   |
| **Event Hub**               | Stream logs to external systems (publish/subscribe).         |

**Exam angle:** Who deleted a resource? = activity log. Collect and query resource logs = diagnostic settings → Log Analytics.

## 24. Azure Service Health and Azure Advisor

**Service Health** (under Monitor) shows current Azure service issues, upcoming **planned maintenance**, security advisories and the health of your own resources, and can send **health alerts**.

**Azure Advisor** points out problems and less-than-ideal configurations in five categories: **reliability** (e.g. not using AZs), **security** (e.g. public endpoints), **performance** (throttling, bottlenecks), **operational excellence** (workflow and deployment improvements) and **cost** (e.g. an idle, oversized VM). Check it often.

| **Keyword**              | **What it means / when to pick it**                                                  |
|--------------------------|--------------------------------------------------------------------------------------|
| **Azure Service Health** | Personalized Azure issues, planned maintenance, advisories, resource health; alerts. |
| **Azure Advisor**        | Recommendations: reliability, security, performance, operational excellence, cost.   |

**Exam angle:** Upcoming maintenance affecting your services = Service Health. Recommendations to cut cost or improve reliability = Advisor.

## New names and newer features in this video

Use these names. Preview features are worth recognizing but are unlikely to be tested: the exam mostly covers generally available features.

| **Name**            | **Status**                 | **Note**                                                                                                                    |
|---------------------|----------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| **Azure Catalyst**  | New name for Azure Migrate | Existing Azure Migrate projects keep working. The exam outline may still say "Azure Migrate": treat them as the same thing. |
| **Azure Local**     | Formerly Azure Stack HCI   | Microsoft's private/hybrid cloud on partner hardware, managed via Arc.                                                      |
| **Azure Disks**     | Formerly managed disks     | Same service; Savill uses the new name.                                                                                     |
| **Spot plus**       | Preview (Nov 2026)         | Spot tier aiming for 60+ minutes of runtime; free if evicted in the first hour.                                             |
| **Blob turbo tier** | Preview (Nov 2026)         | SSD-backed performance for part of a standard account's data.                                                               |
| **Blob smart tier** | Generally available        | Moves data between hot, cool and cold automatically, no lifecycle rules needed.                                             |
| **Azure Copilot**   | In the portal              | AI help for troubleshooting, deploying and optimizing Azure.                                                                |

## Covered in the 2022 cram but dropped here

These are no longer listed in the current skills outline, so they are lower priority. Your 2022 notes cover them if a practice test asks.

| **Topic**                                      | **One-line meaning**                                             |
|------------------------------------------------|------------------------------------------------------------------|
| **SLAs and composite SLAs**                    | Uptime commitments; more dependent services = lower overall SLA. |
| **TCO calculator**                             | Compare on-premises cost with Azure.                             |
| **Azure Blueprints**                           | Retiring January 2027.                                           |
| **Databases, IoT, AI, DevOps, data analytics** | Service tour items not in the current outline.                   |
| **Azure Hybrid Benefit**                       | Reuse existing Windows Server/SQL licenses in Azure.             |

## On the current exam but light or missing in this video

| **Topic**                        | **One-line meaning**                                                          |
|----------------------------------|-------------------------------------------------------------------------------|
| **Application Insights**         | Part of Azure Monitor: application performance and usage monitoring.          |
| **Azure Monitor alerts**         | Alert rules on metrics/logs that trigger action groups (email, SMS, webhook). |
| **Azure Storage Explorer**       | Free GUI tool to browse and move storage data.                                |
| **Microsoft Defender for Cloud** | Security posture (secure score), recommendations and workload protection.     |

## AZ-900 exam tips

- Weights: cloud concepts 25–30%, architecture & services 35–40%, management & governance 30–35%.

- The exam asks **which service fits a scenario**. For every keyword table, be able to say its one-line use case.

- Pairs to keep apart: **AZ vs availability set**, **horizontal vs vertical scaling**, **savings plan vs reservation**, **Conditional Access vs Azure Policy**, **B2B vs customer tenant**, **ACI vs AKS vs Container Apps**, **Functions vs Logic Apps**, **VPN (P2S/S2S) vs ExpressRoute**, **Azure DNS vs Private DNS**, **control plane vs data plane**, **Service Health vs Advisor**.

- Where things apply: RBAC/Policy/budgets at MG, sub, RG (inherited). Locks and tags at sub, RG, resource only (locks inherit; **tags don't**).

- Premium storage = LRS/ZRS only. Archive is offline. Minimum days: cool 30, cold 90, archive 180.

- Savill's advice: names aren't designed to trick you, so eliminate obvious wrong answers and pick the most logical one. If you fail, use the score report to target weak areas. Do the free Microsoft Learn course, practice assessment and exam sandbox.
