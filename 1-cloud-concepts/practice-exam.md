# Practice exam · Part 1 · Describe cloud concepts

[🏠 Home](../README.md)

Questions written from the notes in this part. Each set has its own answer key, folded so it doesn't spoil the questions. Choose the single best answer. These are study questions, not real exam questions.

**Sets**

- [All of Part 1 (20 questions)](#all-of-part-1-20-questions)

## All of Part 1 (20 questions)

Covers [1.1](1.1-cloud-computing.md), [1.2](1.2-cloud-benefits.md) and [1.3](1.3-cloud-service-types.md).

**1. Which statement best describes cloud computing?**

> A\) Buying servers and hosting them in a colocation facility
>
> B\) Delivering computing services such as servers, storage and networking over the internet
>
> C\) Running all applications on employee laptops
>
> D\) Replacing every on-premises server with a physical appliance

**2. Under the shared responsibility model, which item is always the customer's responsibility, whatever the service type?**

> A\) The physical network
>
> B\) The operating system
>
> C\) The information and data stored in the cloud
>
> D\) The physical hosts

**3. Under the shared responsibility model, which item is always Microsoft's responsibility?**

> A\) User accounts and identities
>
> B\) Devices that connect to the cloud
>
> C\) Application code
>
> D\) The physical datacenter

**4. Your company runs workloads on Azure virtual machines. Who is responsible for patching the operating system?**

> A\) Your company
>
> B\) Microsoft
>
> C\) The hardware vendor
>
> D\) Nobody, because Azure VMs don't need patching

**5. What is a hybrid cloud?**

> A\) Two subscriptions in the same Azure region
>
> B\) A combination of a private cloud and a public cloud that work together
>
> C\) Using Azure and Microsoft 365 at the same time
>
> D\) A public cloud with more than one availability zone

**6. Regulations require a company to keep some data on hardware it owns, but it wants extra capacity from Azure during peak season. Which cloud model fits?**

> A\) Public cloud only
>
> B\) Private cloud only
>
> C\) Hybrid cloud
>
> D\) Software as a service

**7. Which Azure service lets you manage servers and Kubernetes clusters running on-premises and in other clouds from Azure?**

> A\) Azure Arc
>
> B\) Azure VMware Solution
>
> C\) Azure Migrate
>
> D\) Azure Advisor

**8. A company wants to move its existing VMware workloads to Azure without changing how they're managed. Which service should it use?**

> A\) Azure Virtual Desktop
>
> B\) Azure Arc
>
> C\) Azure Dedicated Host
>
> D\) Azure VMware Solution

**9. How is spending on public cloud services classified?**

> A\) Capital expenditure (CapEx)
>
> B\) Operational expenditure (OpEx)
>
> C\) Depreciated hardware cost
>
> D\) Fixed asset investment

**10. Which is a benefit of the consumption-based model?**

> A\) No up-front cost for hardware or datacenter space
>
> B\) A fixed monthly bill regardless of usage
>
> C\) You must buy capacity for peak demand in advance
>
> D\) Hardware becomes a company asset

**11. Your web app needs more capacity, so you add three more VM instances behind a load balancer. What is this called?**

> A\) Scaling up
>
> B\) Scaling down
>
> C\) Scaling out
>
> D\) Vertical scaling

**12. How does Microsoft express the expected uptime of an Azure service?**

> A\) In the Azure pricing calculator
>
> B\) In the Total Cost of Ownership (TCO) calculator
>
> C\) In Azure Policy
>
> D\) In a service-level agreement (SLA)

**13. Which cloud benefit describes the ability of a system to recover from failures and keep functioning?**

> A\) Elasticity
>
> B\) Reliability
>
> C\) Manageability
>
> D\) Agility

**14. Which tool supports *cost* predictability by estimating what a set of Azure resources will cost before you deploy them?**

> A\) Azure pricing calculator
>
> B\) Azure Service Health
>
> C\) Microsoft Entra ID
>
> D\) Azure Resource Locks

**15. Which is an example of management *of* the cloud (rather than management *in* the cloud)?**

> A\) Signing in to the Azure portal
>
> B\) Running an Azure CLI command
>
> C\) Resources scaling automatically based on demand
>
> D\) Calling a REST API

**16. A company wants to move its servers to Azure as they are, with full control of the operating system ("lift and shift"). Which service type fits?**

> A\) Software as a service (SaaS)
>
> B\) Platform as a service (PaaS)
>
> C\) Serverless
>
> D\) Infrastructure as a service (IaaS)

**17. Developers want to deploy a web app without managing virtual machines or operating systems. Which service type fits?**

> A\) Platform as a service (PaaS)
>
> B\) Infrastructure as a service (IaaS)
>
> C\) On-premises
>
> D\) Private cloud

**18. Your company uses Microsoft 365 for email. Which service type is it?**

> A\) IaaS
>
> B\) SaaS
>
> C\) PaaS
>
> D\) Hybrid cloud

**19. A rendering job can be stopped and restarted at any time, and the lowest possible price is what matters. Which pricing option fits?**

> A\) Reservations
>
> B\) Azure savings plan for compute
>
> C\) Pay-as-you-go
>
> D\) Spot virtual machines

**20. You want to run a small piece of code each time a file lands in Blob Storage, without managing servers, and pay only when it runs. What should you use?**

> A\) An Azure virtual machine scale set
>
> B\) Azure Virtual Desktop
>
> C\) Azure Functions
>
> D\) Azure Dedicated Host

### Answer key

<details>
<summary><b>Show answers and explanations</b></summary>

1\. B — Cloud computing is the delivery of computing services (servers, storage, databases, networking, software) over the internet.

2\. C — You always own your data, the devices allowed to connect, and your accounts and identities.

3\. D — The physical datacenter, network and hosts are always the provider's responsibility.

4\. A — VMs are IaaS, so the customer patches and maintains the operating system.

5\. B — Hybrid cloud combines private and public clouds so data and apps can move between them.

6\. C — Keeping regulated data on owned hardware while bursting to Azure is the classic hybrid case.

7\. A — Azure Arc extends Azure management to resources outside Azure.

8\. D — Azure VMware Solution runs VMware workloads natively in Azure.

9\. B — Cloud is pay-as-you-consume, so it's an operational expense.

10\. A — You avoid up-front hardware costs and pay only for what you use.

11\. C — Adding more instances is scaling out (horizontal). A bigger VM would be scaling up (vertical).

12\. D — SLAs state Microsoft's uptime and connectivity commitments.

13\. B — Reliability is the ability to recover from failure and keep working.

14\. A — The pricing calculator estimates the cost of resources before deployment, which makes costs predictable.

15\. C — Management *of* the cloud includes autoscaling, templates, monitoring and alerts. Portal, CLI, APIs and PowerShell are management *in* the cloud.

16\. D — Lift-and-shift onto VMs with full OS control is IaaS.

17\. A — PaaS lets developers deploy code without managing the OS or VMs.

18\. B — Microsoft 365 is ready-to-use software, so it's SaaS.

19\. D — Spot VMs use spare capacity at the deepest discount but can be evicted, which suits interruptible jobs.

20\. C — Azure Functions is serverless: event-triggered code, billed per execution on the consumption plan.

</details>
