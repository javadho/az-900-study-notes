# Part 2 · Describe Azure architecture and services (35–40%)

[← Part 1 · Cloud concepts](../1-cloud-concepts/README.md) · [Repo home](../README.md) · Next: [Part 3 · Management and governance →](../3-management-and-governance/README.md)

```mermaid
flowchart TB
    core["Core architecture<br/>regions · zones · datacenters<br/>management groups › subscriptions › resource groups › resources"]
    core --> compute["Compute<br/>VMs · scale sets · AVD<br/>containers · Functions · App Service"]
    core --> net["Networking<br/>VNets · peering · DNS<br/>VPN Gateway · ExpressRoute · endpoints"]
    core --> storage["Storage<br/>blobs · files · queues · disks · tables<br/>tiers · redundancy · migration"]
    core --> id["Identity, access, security<br/>Entra ID · MFA · Conditional Access<br/>RBAC · Zero Trust · Defender for Cloud"]
```

## Notes in this part

Each Microsoft Learn module note ends with a 20-question mock exam (answers are folded so they don't spoil the questions).

| # | Note | Mock exam |
|---|---|---|
| 1 | [Core architectural components of Azure](module-1-core-architectural-components.md) | ✔ |
| 2 | [Azure compute services](module-2-compute-services.md) | ✔ |
| 3 | [Azure networking services](module-3-networking-services.md) | ✔ |
| 4 | [Azure storage services](module-4-storage-services.md) | ✔ |
| 5 | [Azure identity, access, and security](module-5-identity-access-security.md) | ✔ |

## Skills measured → where to study

| Skill measured | Notes | Video notes (John Savill) |
|---|---|---|
| **Core architectural components** | | |
| Regions, region pairs, sovereign regions | [Module 1](module-1-core-architectural-components.md#describe-azure-physical-infrastructure) | [Regions and region pairs](video-notes/regions-and-region-pairs.md) |
| Availability zones | [Module 1](module-1-core-architectural-components.md#physical-infrastructure) | [Availability zones](video-notes/availability-zones.md) |
| Azure datacenters | [Module 1](module-1-core-architectural-components.md#physical-infrastructure) | — |
| Resources and resource groups | [Module 1](module-1-core-architectural-components.md#azure-resources-and-resource-groups) | [Resource groups](video-notes/resource-groups.md) |
| Subscriptions | [Module 1](module-1-core-architectural-components.md#azure-subscriptions) | [Subscriptions and resource groups](video-notes/subscriptions-and-resource-groups.md) |
| Management groups and the hierarchy | [Module 1](module-1-core-architectural-components.md#azure-management-groups) | [Management groups](video-notes/management-groups.md) |
| **Compute and networking** | | |
| Compare compute types (containers, VMs, functions) | [Module 2](module-2-compute-services.md) | [Compute services](video-notes/compute-services.md) |
| VM options: VMs, scale sets, availability sets, Azure Virtual Desktop | [Module 2](module-2-compute-services.md#describe-azure-virtual-machines) | [Dedicated Host](video-notes/dedicated-host.md) |
| Resources required for VMs | [Module 2](module-2-compute-services.md#vm-resources-and-sizing) | [VM resources](video-notes/virtual-machine-resources.md) |
| Application hosting options | [Module 2](module-2-compute-services.md#describe-application-hosting-options) | — |
| Virtual networking: VNets, subnets, peering, DNS, VPN Gateway, ExpressRoute | [Module 3](module-3-networking-services.md) | [Virtual networking](video-notes/virtual-networking.md) · [VNets and NSGs](video-notes/virtual-networks-and-nsgs.md) · [Azure Firewall](video-notes/azure-firewall.md) · [DDoS Protection](video-notes/ddos-protection.md) |
| Public and private endpoints | [Module 3](module-3-networking-services.md) | [Private vs service endpoints](video-notes/private-vs-service-endpoints.md) |
| **Storage** | | |
| Storage services, tiers, redundancy, account options | [Module 4](module-4-storage-services.md) | [Storage accounts](video-notes/storage-accounts.md) |
| Moving files: AzCopy, Storage Explorer, File Sync | [Module 4](module-4-storage-services.md#identify-azure-file-movement-options) | — |
| Migration: Azure Migrate, Data Box | [Module 4](module-4-storage-services.md#identify-azure-data-migration-options) | [Data migration options](video-notes/data-migration-options.md) |
| **Identity, access, and security** | | |
| Directory services: Entra ID, Entra Domain Services | [Module 5](module-5-identity-access-security.md#describe-azure-directory-services) | [Microsoft Entra overview](video-notes/microsoft-entra-overview.md) · [Directory services](video-notes/directory-services.md) |
| Authentication: SSO, MFA, passwordless | [Module 5](module-5-identity-access-security.md#describe-azure-authentication-methods) | [Authentication vs authorization](video-notes/authentication-vs-authorization.md) |
| External identities | [Module 5](module-5-identity-access-security.md#describe-azure-external-identities) | [Entra External ID](video-notes/entra-external-id.md) |
| Conditional Access | [Module 5](module-5-identity-access-security.md#describe-azure-conditional-access) | [Conditional Access and MFA](video-notes/conditional-access-and-mfa.md) |
| Azure RBAC | [Module 5](module-5-identity-access-security.md#describe-azure-role-based-access-control) | [RBAC](video-notes/rbac.md) |
| Zero Trust | [Module 5](module-5-identity-access-security.md#describe-the-zero-trust-model) | [Zero Trust](video-notes/zero-trust.md) |
| Defense in depth | [Module 5](module-5-identity-access-security.md#describe-defense-in-depth) | [Defense in depth](video-notes/defense-in-depth.md) |
| Microsoft Defender for Cloud | [Module 5](module-5-identity-access-security.md#describe-microsoft-defender-for-cloud) | [Defender for Cloud](video-notes/defender-for-cloud.md) |

**Extra video notes (useful, not separate exam objectives):** [Azure Key Vault](video-notes/key-vault.md) · [Azure database options](video-notes/database-options.md) · Serverless is now a Part 1 objective: see [Functions vs Logic Apps](../1-cloud-concepts/video-notes/serverless-functions-vs-logic-apps.md).

— = no John Savill video note yet. See [COVERAGE.md](../COVERAGE.md).
