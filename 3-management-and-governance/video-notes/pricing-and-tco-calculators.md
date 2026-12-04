# Azure pricing and TCO calculators

[← Back to Describe Azure management and governance](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure pricing and TCO calculators — John Savill](https://www.youtube.com/watch?v=pE-bf8i5blU&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3&index=60)

*AZ-900 study notes · from John Savill's video (built from the transcript, no whiteboard)*

## Diagram

<img src="images/pricing-and-tco-calculators/da3aea58b18be9ec8558e941375559063382e774.png" width="540" alt="Diagram" />

*Pricing calculator (teal) vs TCO calculator (purple). Solid = from the video, dashed = added context.*

## Summary

Azure has two free web calculators for estimating cost before you commit. The pricing calculator estimates what a set of Azure resources will cost. You add each service you plan to use (virtual machines, disks, storage transactions, internet egress) and describe how it's configured and how much it runs: region, Windows or Linux, VM size, how many instances, and either the hours per month or a reserved instance (billed 100% of the time). It produces an estimate you can export, save and share, and you can add support plans and licensing programs. The estimate is only as good as what you put in, so you need to know your architecture first.

The Total Cost of Ownership (TCO) calculator answers a different, business question: how much will I save by moving from my own datacenter to Azure? You describe your current on-premises workloads (servers, databases, storage and network bandwidth), adjust assumptions such as licensing benefits you can bring, geo-redundant storage, burstable B-series VMs, electricity and labour costs, and it compares on-premises cost with Azure cost over a period (five years by default). It includes costs the pricing calculator ignores, like power, cooling, buildings and staff, and reminds you that migrating has its own up-front cost (retooling, training) that the savings should outweigh.

## AZ-900 exam tips

- Pricing calculator = estimate the cost of Azure resources you plan to deploy. TCO calculator = compare current on-premises cost with running the same workloads in Azure. Expect a scenario question asking which one to use.

- Keywords: "on-premises", "savings", "migrate", "datacenter", "electricity" or "labour" point to TCO. "Estimate monthly cost", "VM size", "region" or "new solution" point to the pricing calculator.

- Inputs that change a pricing-calculator estimate are the same cost factors AZ-900 tests: resource type and size, region, OS/licensing, hours running, reserved instances, storage redundancy, transactions and outbound (egress) bandwidth. Inbound data is free; egress beyond the free allowance is charged and varies by region.

- TCO steps: define workloads, adjust assumptions, view report. The report period defaults to five years and can be changed.

- Both are free and need no Azure subscription. Neither is a bill: for actual spending, budgets and alerts, use Azure Cost Management.

- Current Azure: the TCO calculator is still live and on the January 2024 skills outline ("compare the pricing calculator and the TCO calculator"). For real migrations Microsoft now recommends the Azure Migrate business case, which builds the TCO from discovered server data. Know it exists, but answer exam questions with "TCO calculator". Check the skills list for your exam date, since one newer version only mentions the pricing calculator.
