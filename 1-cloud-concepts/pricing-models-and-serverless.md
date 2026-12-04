# Compare cloud pricing models · Describe serverless

[← Back to Describe cloud concepts](README.md) · [Repo home](../README.md)

> **Why this note exists:** the AZ-900 skills outline (updated July 2026) lists *Compare cloud pricing models* and *Describe serverless* under **Describe cloud computing**. The Microsoft Learn module only touches pay-as-you-go, so this note fills the gap. Cost details go deeper in [Cost management](../3-management-and-governance/module-1-cost-management.md), and Azure Functions in [Compute services](../2-architecture-and-services/module-2-compute-services.md).

## Diagram

```mermaid
flowchart LR
    subgraph flexible["No commitment"]
        payg["Pay-as-you-go<br/>pay per second / hour used"]
        spot["Spot<br/>spare capacity, can be evicted"]
    end
    subgraph committed["1- or 3-year commitment"]
        res["Reservations<br/>specific resource, size, region"]
        sp["Savings plan for compute<br/>fixed hourly spend, any compute"]
    end
    subgraph licence["Reuse what you own"]
        ahb["Azure Hybrid Benefit<br/>existing Windows Server / SQL licences"]
    end
    payg -- "workload becomes steady" --> sp
    sp -- "workload is fixed and predictable" --> res
    payg -- "workload is interruptible" --> spot
```

*Pricing options from most flexible to most committed. Arrows show when you'd move a workload from one model to another.*

## Summary: cloud pricing models

The cloud runs on a **consumption-based model**: you rent capacity and pay for what you use, which makes cloud spending **OpEx**, not CapEx. Inside that model, Azure gives you several ways to pay, trading flexibility for discount.

| Model | What you commit to | Typical discount vs pay-as-you-go | Best for |
|---|---|---|---|
| **Pay-as-you-go** | Nothing. Billed per second, minute or hour of use | None (the baseline) | New, short-term, spiky or unpredictable workloads |
| **Reservations** (reserved instances) | A specific resource (for example a VM size in a region) for 1 or 3 years | Up to 72% for VMs | Stable, predictable, always-on workloads |
| **Azure savings plan for compute** | A fixed hourly spend for 1 or 3 years, usable across compute services | Roughly 11–65% | Steady spend that moves between VM sizes, regions or compute services |
| **Spot** | Nothing, but Azure can evict you when it needs the capacity back | Up to 90% | Batch jobs, rendering, dev/test, anything that can restart |
| **Azure Hybrid Benefit** | You already own Windows Server or SQL Server licences (with Software Assurance or a qualifying subscription) | Removes the licence part of the price | Migrating licensed on-premises servers |

Two more pricing facts that show up on the exam:

- **Free options.** An Azure free account comes with a credit to spend in the first 30 days, some popular services free for 12 months, and a set of services that are always free within limits.
- **Commitment is a business decision, not a technical one.** You don't change the VM to get a reservation discount; the discount is applied automatically to matching usage on your bill.

## Summary: serverless

**Serverless** means you run code or workflows without provisioning or managing any servers. Servers still exist, but the provider handles them completely: patching, capacity and scaling. Three properties define it:

1. **Event-driven.** Code runs when something happens: an HTTP request, a timer, a new file in storage, a message on a queue.
2. **Automatic scaling, including to zero.** Azure adds instances under load and removes them when idle.
3. **Pay per execution.** On consumption plans you're billed for executions and the time and memory they use, not for idle servers. This is the consumption-based model taken as far as it goes.

Serverless is best seen as a style of PaaS: you manage even less than with a regular web app.

| Azure serverless service | You provide | Use it when |
|---|---|---|
| **Azure Functions** | Code (C#, JavaScript, Python, Java, PowerShell…) | Small pieces of logic that react to events |
| **Azure Logic Apps** | A workflow designed visually, using connectors (low-code) | Integrating apps and services, automating business processes |
| **Azure Container Apps** | A container image | Microservices that should scale to zero without managing Kubernetes |

```mermaid
flowchart LR
    vm["Virtual machines<br/>you manage OS + app"] --> ctr["Containers<br/>you manage app + image"] --> app["App Service<br/>you manage app code"] --> fn["Serverless (Functions, Logic Apps)<br/>you manage only code / workflow"]
```

*Moving right: less to manage, less control, and billing moves closer to pure per-use.*

See John Savill's video note [Azure serverless: Functions vs Logic Apps](video-notes/serverless-functions-vs-logic-apps.md) for the comparison in more depth.

## AZ-900 exam tips

- "Stable workload, running 24/7 for years, lowest cost" → **Reservations**.
- "Commit to spend but stay flexible across VM types or compute services" → **Azure savings plan for compute**.
- "Can be interrupted", "batch", "fault-tolerant", "cheapest possible" → **Spot**.
- "Already own Windows Server / SQL Server licences" → **Azure Hybrid Benefit**.
- "No commitment, unpredictable usage" → **pay-as-you-go**.
- All of these are still **OpEx**. Owning your own hardware (even in a private cloud) is **CapEx**.
- "Run code in response to an event without managing servers" → **Azure Functions**. "Design a workflow with little or no code" → **Logic Apps**.
- Serverless ≠ no servers. It means *you* don't manage them, and you don't pay while nothing is running (on the consumption plan).

## Sources

- [AZ-900 study guide: skills measured](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900)
- [Describe the consumption-based model (Microsoft Learn)](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/6-describe-consumption-based-model)
- [Azure reservations pricing](https://azure.microsoft.com/en-us/pricing/reservations/)
