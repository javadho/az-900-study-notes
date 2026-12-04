# Final review: exam facts and cheat sheet

[🏠 Home](README.md)

One page for the last days before the exam. Every row links to the note that explains it, so details live in one place only.

## The exam

| | |
|---|---|
| **Exam** | AZ-900: Microsoft Azure Fundamentals → *Microsoft Certified: Azure Fundamentals* |
| **Skills outline** | As of **20 July 2026** (minor changes to compute & networking, management & deployment tools, and monitoring) |
| **Length** | 45 minutes, proctored, may include interactive questions |
| **Passing score** | 700 on Microsoft's scaled 1–1,000 score |
| **Price** | Set by country (USD 99 in the US) |
| **Renewal** | Fundamentals certifications don't expire |
| **Retakes** | First retake allowed 24 hours after a failed attempt |
| **Free practice** | New **Practice Assessment** on AI Skills Navigator ([aka.ms/AZ900-PA](http://aka.ms/AZ900-PA)) · [Exam sandbox](https://aka.ms/examdemo) to try the question types |

<sub>Sources: [Azure Fundamentals certification page](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/) · [AZ-900 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900) · [Exam scoring](https://learn.microsoft.com/en-us/credentials/certifications/exam-scoring-reports)</sub>

```mermaid
pie showData title AZ-900 weight per part (midpoint %)
    "Part 1 · Cloud concepts (25–30%)" : 27.5
    "Part 2 · Architecture & services (35–40%)" : 37.5
    "Part 3 · Management & governance (30–35%)" : 32.5
```

## Pairs the exam loves to mix up

| Pair | The difference in one line | Study |
|---|---|---|
| Availability zone vs second region | Zones survive a **datacenter** failure; a second region survives a **regional** outage | [2.1](2-architecture-and-services/2.1-core-architecture.md#describe-azure-physical-infrastructure) |
| Availability zones vs availability set | Separate datacenters in a region (99.99%) vs separate racks in one datacenter (99.95%) | [2.1](2-architecture-and-services/2.1-core-architecture.md#whiteboard-regions-region-pairs-and-availability-zones) |
| Scale up vs scale out | Bigger VM (vertical) vs more VMs (horizontal) | [1.2](1-cloud-concepts/1.2-cloud-benefits.md#scalability) |
| Reservation vs savings plan vs Spot | Fixed resource for 1–3 years vs fixed hourly spend across compute vs cheap spare capacity that can be evicted | [3.1](3-management-and-governance/3.1-cost-management.md#describe-cost-optimization-options-in-azure) |
| RBAC vs Azure Policy vs resource lock | **Who** may act vs **what** may exist vs **no delete/change** even if allowed | [3.2](3-management-and-governance/3.2-governance-and-compliance.md#describe-the-purpose-of-azure-policy) |
| Conditional Access vs Azure Policy | Decides **sign-ins** vs governs **resource settings** | [2.4](2-architecture-and-services/2.4-identity-access-security.md#describe-azure-conditional-access) |
| Authentication vs authorization | Who are you (Entra ID) vs what may you do (RBAC) | [2.4](2-architecture-and-services/2.4-identity-access-security.md#whiteboard-authentication-mfa-and-conditional-access) |
| B2B guest vs customer identity | Partner in **your** tenant with their own login vs consumer in a **separate** external tenant | [2.4](2-architecture-and-services/2.4-identity-access-security.md#describe-azure-external-identities) |
| Entra ID vs Entra Domain Services | Cloud identity with web protocols vs managed domain with Kerberos/LDAP and domain join | [2.4](2-architecture-and-services/2.4-identity-access-security.md#describe-azure-directory-services) |
| Zero Trust vs defense in depth | Never trust a request by default vs layers of protection around data | [2.4](2-architecture-and-services/2.4-identity-access-security.md#describe-the-zero-trust-model) |
| ACI vs AKS vs Container Apps | One container, no orchestration vs full Kubernetes vs serverless containers | [2.2](2-architecture-and-services/2.2-compute-and-networking.md#describe-azure-containers) |
| Functions vs Logic Apps | Write code vs design a workflow from connectors | [1.1](1-cloud-concepts/1.1-cloud-computing.md#describe-serverless) |
| VPN Gateway vs ExpressRoute | Encrypted over the internet (P2S one device, S2S a site) vs private circuit that skips the internet | [2.2](2-architecture-and-services/2.2-compute-and-networking.md#describe-azure-expressroute) |
| Service endpoint vs private endpoint | Subnet reaches the service's **public** endpoint vs service gets a **private IP** in your VNet | [2.2](2-architecture-and-services/2.2-compute-and-networking.md#whiteboard-virtual-networks-nsgs-and-endpoints) |
| NSG vs Azure Firewall vs WAF | Free L3/L4 rules vs managed L3–L7 firewall vs L7 web attack protection | [2.4](2-architecture-and-services/2.4-identity-access-security.md#whiteboard-defense-in-depth-azure-firewall-and-ddos-protection) |
| Pricing calculator vs Cost Management | Estimate **before** deploying vs track **actual** spend, budgets, alerts | [3.1](3-management-and-governance/3.1-cost-management.md#explore-the-pricing-calculator) |
| Azure Status vs Service Health vs Resource Health | All of Azure vs the services/regions **you** use vs **one** resource | [3.4](3-management-and-governance/3.4-monitoring.md#describe-azure-service-health) |
| Advisor vs Azure Monitor | Recommendations (cost, security, reliability…) vs collecting metrics/logs and alerting | [3.4](3-management-and-governance/3.4-monitoring.md) |
| Control plane vs data plane | Managing the resource (ARM: locks, RBAC apply) vs the data inside it | [3.2](3-management-and-governance/3.2-governance-and-compliance.md#whiteboard-resource-locks) |
| Arc vs Azure VMware Solution | Manage resources **outside** Azure from Azure vs run your VMware workloads **in** Azure | [1.1](1-cloud-concepts/1.1-cloud-computing.md#define-cloud-models) |

## Numbers to remember

| Fact | Number |
|---|---|
| Domain weights | 25–30% · 35–40% · 30–35% |
| Region latency perimeter · pair distance | ~2 ms round trip · usually 300+ miles apart |
| Zones in a zone-enabled region | at least 3 |
| VM SLAs | 99.99% across zones · 99.95% availability set · 99.9% single VM on Premium SSD |
| Management groups | 6 levels deep (not counting root) · up to 10,000 per tenant |
| Storage copies | LRS 3 · ZRS 3 across zones · GRS/GZRS 6 (3 more in the paired region) |
| Blob tier minimum days | cool 30 · cold 90 · archive 180 |
| Reserved IPs per subnet | 5 (a /24 gives 251) |
| NSG rule priority | 100–4096, lower runs first |
| Commitments | reservations and savings plans: 1 or 3 years |
| Dedicated Host maintenance window | up to 35 days |
| Data Box | Disk 7 TB × up to 5 · Data Box 120 TB · Data Box 525 TB |
| Azure Firewall subnet | AzureFirewallSubnet, /26 |

## Old name → current name

Exams use current names; older practice questions may use the old ones.

| Old name | Current name |
|---|---|
| Azure Active Directory (Azure AD), Azure AD Connect, Azure AD DS, Azure AD Premium P1/P2 | **Microsoft Entra ID**, Entra Connect, **Entra Domain Services**, Entra ID P1/P2 |
| Azure AD B2C | **Microsoft Entra External ID** (external tenant); B2C not sold to new customers since 1 May 2025 |
| Azure Security Center · Azure Security Benchmark | **Microsoft Defender for Cloud** · Microsoft cloud security benchmark |
| Azure Sentinel · Cognitive Services | Microsoft Sentinel · Azure AI services |
| Copilot in Azure | **Azure Copilot** (since November 2025, now with agents) |
| Azure Migrate | **Azure Catalyst** (2026; outline still says Azure Migrate) |
| Azure Stack HCI | **Azure Local** |
| Windows Virtual Desktop | Azure Virtual Desktop |
| DDoS Basic · DDoS Standard | DDoS **Infrastructure** Protection (free) · DDoS **Network** Protection (paid) |
| Blob tiers hot / cool / archive | hot / cool / **cold** / archive |
| Purview data catalog | Unified Catalog (governance features moving into Microsoft Fabric) |

<sub>Sources: [Azure Catalyst](https://azure.microsoft.com/en-us/products/catalyst) · [Azure Copilot](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/-/4469664) · other renames are sourced in the notes where they appear, and in John Savill's [2027 study cram](https://www.youtube.com/watch?v=ukzA54oxToc&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3).</sub>

## Retired or not in the July 2026 outline

Low priority: skip these unless a practice test asks.

- **TCO calculator:** retired; the pricing calculator is the estimating tool to know ([3.1](3-management-and-governance/3.1-cost-management.md#explore-the-pricing-calculator)).
- **Azure Blueprints:** retires 31 January 2027; replaced by deployment stacks and template specs ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/governance/blueprints/blueprint-retirement-faq)).
- **Data Box Heavy**, Entra **Permissions Management**, Purview **Data Sharing** and **Basic public IPs:** retired.
- **SLAs and composite SLAs, support plans, service lifecycle, Azure Marketplace, IoT, AI, DevOps and big data services:** in older outlines and older practice questions, not in the current one.

## Newer features you may hear about

From John Savill's [2027 study cram](https://www.youtube.com/watch?v=ukzA54oxToc&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3). The exam mostly tests generally available features, so recognize these but don't study them.

- **Blob smart tier** (generally available): moves data between hot, cool and cold automatically.
- **Blob turbo tier** and **Spot plus** (preview, November 2026).

## On exam day

- The exam asks **which service fits a scenario**. For each service, know its one-line use case.
- Azure names are meant to be intuitive ("prevent accidental deletion" → resource lock). Eliminate the obviously wrong answers first.
- Split your time evenly, mark hard questions for review, and never leave a blank.
- If you don't pass, use the score report to target weak areas, then retake.

<sub>Tips from John Savill's [2027 study cram](https://www.youtube.com/watch?v=ukzA54oxToc&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3) and [Study Cram Reloaded](https://www.youtube.com/watch?v=tQp1YkB2Tgs&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3).</sub>
