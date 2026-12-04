# Reliability and Predictability in Azure

[← Back to Describe cloud concepts](../README.md) · [Repo home](../../README.md)

> **Video:** [Reliability and Predictability in Azure — John Savill](https://www.youtube.com/watch?v=kD2YqdDaO1w&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/reliability-and-predictability/3cb9e7916c7c132a85cd38e9141c34ed15cb6c77.png" width="540" alt="Diagram" />

*The two lists from the board, with a composite SLA example and RPO/RTO added. Solid = on the board, dashed = added context.*

## Summary

Reliability means your service keeps working even when something underneath it breaks. Azure still runs on physical servers and disks, so a node or a whole rack can fail, but the platform heals itself: a VM on a failed node is automatically redeployed to healthy hardware. Storage always keeps at least three copies of your data, and can spread them across availability zones or copy them to another region. Auto scale adds instances when load rises and removes them when it drops, so you have the capacity you need without paying for idle machines. Each service has an SLA, a financially backed uptime commitment. Combining services gives a composite SLA, which is lower than any single service's SLA when every part has to be up.

Azure's built-in resilience covers a datacenter, not a whole region, so you still have to design for failure: run in more than one region (active-active, active-passive, or backups to another region), chosen by how much data you can afford to lose (RPO) and how quickly you must be back up (RTO). You also have to monitor your own app, for example with Application Insights, alerts and action groups, because Azure being healthy doesn't mean your app is. Predictability means knowing in advance what you'll get. SKUs have fixed sizes and limits (ACU for CPU, memory, IOPS, throughput, network), and APIs, tools and regional pricing all behave consistently. You keep that predictability on your side by deploying with templates (ARM JSON, Bicep, Terraform), automating tasks with PowerShell, the CLI or event-driven automation, and using DevOps CI/CD pipelines instead of people clicking buttons.

## AZ-900 exam tips

- Reliability = recovering from failures and keeping the service up; predictability = knowing performance and cost in advance and getting the same result every time. These are two of the 'benefits of cloud' topics in AZ-900.

- Storage redundancy: data is always stored 3 times in the primary region (LRS or ZRS). GRS and GZRS add 3 more copies in a secondary region, 6 in total.

- SLA = Microsoft's financially backed uptime commitment. Composite SLA for services that all must work = multiply them: 99.95% × 99.99% ≈ 99.94%, which is lower than either one on its own.

- Design for failure: Azure heals node and rack failures for you, but surviving a regional outage is your job (multi-region). RPO = how much data you can lose; RTO = how long you can be down.

- Predictability of performance comes from SKUs (VM size → ACU, memory, IOPS, throughput); predictability of cost comes from published per-region pricing (use the pricing calculator and TCO calculator).

- Templates and automation (ARM/Bicep/Terraform, PowerShell, CLI, CI/CD) remove human click-variation, so deployments are repeatable and predictable.
