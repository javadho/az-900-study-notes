# Part 3 · Describe Azure management and governance (30–35%)

[← Part 2 · Architecture and services](../2-architecture-and-services/README.md) · [Repo home](../README.md)

```mermaid
flowchart LR
    cost["Cost management<br/>cost factors · pricing calculator<br/>Cost Management · tags"] --> gov["Governance & compliance<br/>Purview · Azure Policy · resource locks"]
    gov --> deploy["Managing & deploying<br/>portal · Cloud Shell · CLI · PowerShell<br/>Azure Arc · IaC · ARM / Bicep"]
    deploy --> mon["Monitoring<br/>Advisor · Service Health<br/>Azure Monitor · Log Analytics · App Insights"]
    mon -. "recommendations feed back into" .-> cost
```

## Notes in this part

Each Microsoft Learn module note ends with a 20-question mock exam (answers folded).

| # | Note | Mock exam |
|---|---|---|
| 1 | [Cost management in Azure](module-1-cost-management.md) | ✔ |
| 2 | [Governance and compliance](module-2-governance-and-compliance.md) | ✔ |
| 3 | [Managing and deploying Azure resources](module-3-managing-and-deploying-resources.md) | ✔ |
| 4 | [Monitoring tools](module-4-monitoring-tools.md) | ✔ |

## Skills measured → where to study

| Skill measured | Notes | Video notes (John Savill) |
|---|---|---|
| **Cost management** | | |
| Factors that affect costs | [Module 1](module-1-cost-management.md#describe-factors-that-can-affect-costs-in-azure) | — |
| Pricing calculator | [Module 1](module-1-cost-management.md#explore-the-pricing-calculator) | [Pricing and TCO calculators](video-notes/pricing-and-tco-calculators.md) |
| Cost management capabilities | [Module 1](module-1-cost-management.md#describe-the-microsoft-cost-management-tool) | — |
| Purpose of tags | [Module 1](module-1-cost-management.md#describe-the-purpose-of-tags) | — |
| **Governance and compliance** | | |
| Microsoft Purview | [Module 2](module-2-governance-and-compliance.md#describe-the-purpose-of-microsoft-purview) | [Microsoft Purview](video-notes/microsoft-purview.md) |
| Azure Policy | [Module 2](module-2-governance-and-compliance.md#describe-the-purpose-of-azure-policy) | [Azure Policy](video-notes/azure-policy.md) |
| Resource locks | [Module 2](module-2-governance-and-compliance.md#describe-the-purpose-of-resource-locks) | [Resource locks](video-notes/resource-locks.md) |
| **Managing and deploying resources** | | |
| Azure portal | [Module 3](module-3-managing-and-deploying-resources.md#what-is-the-azure-portal) | — |
| Cloud Shell, Azure CLI, Azure PowerShell | [Module 3](module-3-managing-and-deploying-resources.md#azure-cloud-shell) | — |
| Azure Arc | [Module 3](module-3-managing-and-deploying-resources.md#describe-the-purpose-of-azure-arc) | — |
| Infrastructure as code | [Module 3](module-3-managing-and-deploying-resources.md#infrastructure-as-code) | — |
| Azure Resource Manager and ARM templates | [Module 3](module-3-managing-and-deploying-resources.md#describe-azure-resource-manager-and-azure-arm-templates) | — |
| **Monitoring** | | |
| Azure Advisor | [Module 4](module-4-monitoring-tools.md#describe-the-purpose-of-azure-advisor) | — |
| Azure Service Health | [Module 4](module-4-monitoring-tools.md#describe-azure-service-health) | — |
| Azure Monitor: Log Analytics, alerts, Application Insights | [Module 4](module-4-monitoring-tools.md#describe-azure-monitor) | — |

— = no John Savill video note yet. This part has the most gaps; see [COVERAGE.md](../COVERAGE.md) for the videos to cover next.
