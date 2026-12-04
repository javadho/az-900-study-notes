# Describe cost management in Azure

[← Back to Describe Azure management and governance](README.md) · [Repo home](../README.md)

> **Source:** Microsoft Learn module [Describe cost management in Azure](https://learn.microsoft.com/en-us/training/modules/describe-cost-management-azure/) · study notes with summaries, diagrams and a mock exam.

## Describe factors that can affect costs in Azure

With Azure you pay for IT resources as you use them instead of buying and maintaining your own infrastructure. Whether it is compute, storage or networking, you rent what you need and release it when you are done, so your costs follow your actual usage. Several factors determine how much you pay:

- **Resource type:** the kind of resource and the settings you choose.

- **Consumption:** how much of the resource you use in a billing cycle.

- **Maintenance:** how well you keep your environment tidy.

- **Geography:** the region where a resource runs and where data travels.

- **Subscription type:** the allowances and credits that come with your subscription.

- **Azure Marketplace:** third-party solutions that carry vendor charges.

<img src="images/module-1-cost-management/image1.png" width="371" alt="Diagram showing six factors that affect Azure costs: resource type, consumption, maintenance, geography, subscription type, and Azure Marketplace." />

### Resource type

The **type of resource**, its **configuration** and the **Azure region** all influence the price. When you provision a resource, Azure meters how much of it you use and bills you on that usage.

**Examples**

- **Storage account:** the price depends on the type of data stored (for example, blob storage for files and images), how fast you need access, how many backup copies you keep and which region you choose. Creating the same account in another region, or changing a setting, can change the cost.

- **Virtual machine (VM):** you weigh operating system or software licensing, the processor and number of cores, attached storage and the network interface. As with storage, the same VM can cost different amounts in different regions.

### Consumption

Pay-as-you-go is the cloud payment model where you pay only for the resources you use during a billing cycle. Use more compute and you pay more; use less and you pay less. It gives you maximum flexibility. Azure also offers discount options for workloads you can plan for:

- **Reservations:** commit to specific resources for a one- or three-year term to lower the cost. They can apply to services such as virtual machines, databases and storage.

- **Savings Plan:** commit to an **hourly** spend amount on eligible **compute** services for one or three years instead of tying yourself to one VM type. Azure applies the best available price as you use the services.

- **Spot Pricing:** use spare Azure capacity at a lower price. This Azure Spot Virtual Machines suits workloads that can handle **interruptions** (pause, restart, or retry without serious consequences), such as batch data processing, because Azure can evict them when it needs the capacity back.

<img src="images/module-1-cost-management/image2.png" width="511" alt="Comparison chart of four Azure pricing options: pay-as-you-go, reservations, savings plan, and spot pricing." />

### Maintenance

The cloud lets you adjust **resources** quickly as demand changes, and **resource groups** help keep them organized. To control costs, you also need to maintain the environment. Provisioning a VM, for example, also provisions storage and networking, and these extras may not be removed when you deprovision the VM. Watching your resources and removing those you no longer need keeps cloud costs down.

### Geography

Most Azure resources must be deployed to a region. Because Azure infrastructure is spread around the world, you can deploy centrally, close to your customers, or somewhere in between. Prices differ by location because the cost of power, labour, taxes and fees varies, so the same resource can cost more in one region than in another.

Network traffic is affected by geography too. Moving data within Europe, for example, costs less than moving it from Europe to Asia or South America.

#### Network traffic

- **Billing zones:** a geographical grouping of Azure regions used only for data-transfer pricing.

- **Bandwidth:** data moving into and out of Azure datacenters. Some inbound transfers are free, while outbound transfers are priced by zone.

**Note: **Billing zones are **not** the same thing as **availability zones**.

### Subscription type

Some subscription types include usage allowances that affect cost. An Azure free trial, for example, gives you credit to spend during your first 30 days, free access to a number of products for 12 months, and more than 25 products that are always free (depending on resource and region availability).

### Azure Marketplace

Azure Marketplace lets you buy Azure-based solutions from third-party vendors, such as a preconfigured web server, a VM with specialized software installed or a managed backup service. You may pay for the Azure services involved and for the vendor's service or expertise, and the vendor sets the billing structure.

Every solution in Azure Marketplace is certified and must comply with Azure policies and standards, although the certification rules can vary by solution type.

## Explore the pricing calculator

The pricing calculator helps you estimate what Azure resources will cost. You use it online by building out a configuration. The **Total Cost of Ownership (TCO)** calculator has been **retired**, so the pricing calculator is the estimating tool to know.

### Pricing calculator

The calculator gives an estimated cost for provisioning resources in Azure. You can price individual resources, build out a whole solution, or start from an example scenario to see the likely Azure spend. It covers **compute**, **storage** and the associated **network** costs, and lets you compare storage options such as type, access tier and redundancy.

**Note:** The pricing calculator is **for information only**. Prices are estimates, nothing is provisioned when you add resources to it, and you are not charged for anything you select.

### Practical example

If you are planning a new web application, you could model one App Service plan, a managed database and the storage options you need, then compare monthly estimates across regions, service tiers and redundancy options before you deploy anything.

Teams often use this estimate as the baseline for budget approval and revisit it when architecture decisions change, so planned spend stays in line with what is actually built.

## Describe the Microsoft Cost Management tool

Because you can provision Azure resources anywhere in the world, quickly, you can also create them by accident and not notice until the invoice arrives. Cost Management is a set of tools that helps organizations analyze, monitor and manage Azure costs so that surprise does not happen.

### What is Cost Management?

Cost Management lets you quickly check the cost of Azure resources, create alerts based on spending, and set budgets that can automate resource management.

<img src="images/module-1-cost-management/image3.png" width="441" alt="Diagram showing the three pillars of Cost Management: cost analysis, cost alerts, and budgets." />

### Cost analysis

It is the feature that gives you a quick **visual** of your Azure costs. You can **view** total cost by billing cycle, region, resource and more, and see aggregated costs by subscription, resource group or service to learn where money is going and spot spending trends. Accumulated costs over time help you estimate monthly, quarterly or yearly trends against a budget.

Typical tasks include spotting a sudden spend increase after a deployment, finding idle resources in nonproduction subscriptions, and checking that tagging and budgets are working as intended.

### Cost alerts

Cost alerts give you one place to check every alert type that Cost Management can raise. There are three:

- Budget alerts

- Credit alerts

- Department spending quota alerts

#### Budget alerts

Budget alerts tell you when spending reaches or passes a threshold you define. You can create budgets in the Azure portal or with the Azure Consumption API. In the portal, **budgets** are defined **by cost**; with the **API**, you can also define them **by consumption usage**. Alerts are generated automatically when the conditions are met, appear in cost alerts, and trigger an email to the people on the budget's recipient list.

For example, you might set an alert at 80% of a monthly dev/test budget so your team can investigate and right-size resources before costs go over target.

#### Credit alerts

Credit alerts warn you when your Azure Prepayment (previously called monetary commitment) is being used up. Azure Prepayment is for organizations with Enterprise Agreements (EAs). Alerts are generated automatically at 90% and 100% of your Azure credit balance, appear in cost alerts, and are emailed to the account owners.

#### Department spending quota alerts

These alerts are specific to Enterprise Agreement customers. They notify you when a department's spending reaches a fixed threshold of its quota, such as 50 or 75 percent. Quotas are configured in the Azure portal, and each threshold that is met creates an email to the department owners and an entry in cost alerts.

The table below compares the three alert types.

| **Alert type**                  | **Triggered when**                                                   | **Who is notified**                   | **Who it applies to**          |
|---------------------------------|----------------------------------------------------------------------|---------------------------------------|--------------------------------|
| Budget alert                    | Spending reaches a threshold you set                                 | People on the budget's recipient list | Any Azure customer             |
| Credit alert                    | Azure Prepayment hits 90% and 100%                                   | Account owners                        | Enterprise Agreement customers |
| Department spending quota alert | Department spending hits a quota threshold (for example, 50% or 75%) | Department owners                     | Enterprise Agreement customers |

### Budgets

A budget is a spending limit you set for Azure. You can base it on a subscription, resource group, service type or other criteria. Each budget has a budget alert level; when spending hits that level, an alert appears in cost alerts and, if configured, an email is sent.

Budgets can also trigger automation that suspends or changes resources when a threshold is reached. For instance, you can automatically shut down nonproduction resources once a budget threshold is hit.

## Describe the purpose of tags

As your cloud usage grows, staying organized matters more. A good tagging strategy helps you understand your cloud usage and manage costs. You can already group related resources in their own subscriptions or in resource groups; resource tags are another way. Tags are metadata, extra information about a resource, and that metadata is useful for:

<img src="images/module-1-cost-management/image4.png" width="406" alt="Diagram showing six resource tag use cases: resource management, cost management, operations, security, governance, and automation." />

- **Resource management:** find and act on resources tied to specific workloads, environments, teams and owners.

- **Cost management and optimization:** group resources to report on costs, allocate internal cost centres, track budgets and forecast spending.

- **Operations management:** group resources by how critical their availability is, which helps you define service-level agreements (SLAs), the uptime or performance guarantees between you and your users.

- **Security:** classify data by security level, such as public or confidential.

- **Governance and regulatory compliance:** identify resources that meet governance or compliance requirements, such as ISO 27001, and support standards enforcement, for example requiring every resource to carry an owner or department tag.

- **Workload optimization and automation:** see all the resources that make up a complex deployment, for example by tagging each with its workload or application name and running automated tasks on them with tools such as Azure DevOps.

A practical starter set of tags for many teams is Environment, Owner, CostCenter and Workload. Together they support everyday tasks such as filtering costs, finding service owners and scoping automation. For example, an online store could apply Environment=Production, Owner=WebTeam, CostCenter=CC-1042 and Workload=OnlineStore to supported resources such as virtual machines, an App Service app, an Azure SQL database, a storage account and a Key Vault. Not all Azure resource types support tags, so check support for each resource type.

### How do I manage resource tags?

You can add, change or delete tags through the Azure portal, PowerShell, the Azure CLI, Azure Resource Manager templates or the REST API.

Azure Policy can enforce tagging rules, for example by requiring certain tags on new resources as they are provisioned, or by reapplying tags that were removed.

**Note:** Resources **do not inherit** tags from their subscription or resource group. A tag applied at one level does not automatically appear at another, which lets you build different tagging schemes at each level.

A tag is a **name and value pair**, and you can assign one or more tags to each Azure resource.

| **Name**    | **Value**                                                                                        |
|-------------|--------------------------------------------------------------------------------------------------|
| AppName     | The name of the application the resource belongs to                                              |
| CostCenter  | The internal cost centre code                                                                    |
| Owner       | The technical or service owner responsible for the resource                                      |
| Environment | An environment name, such as Prod, Dev or Test                                                   |
| Impact      | How important the resource is to operations, such as Mission-critical, High-impact or Low-impact |

You do not have to require every tag on every resource. You might decide that only mission-critical resources carry the Impact tag, so any resource without it is treated as not mission-critical.

## Describe cost optimization options in Azure

After you estimate and monitor costs, the next step is choosing the right pricing option for each workload profile.

### Reservations

Reservations suit stable, predictable workloads. You commit to specific resource capacity for one or three years, and Azure applies discounted pricing to the matching usage.

### Azure savings plan for compute

This is another commitment-based option for compute. Rather than committing to a particular VM family or instance type, you commit to an hourly spend amount for one or three years, and the savings apply to eligible compute usage.

### Spot pricing

Spot Virtual Machines run on unused Azure capacity at reduced prices. They fit interruptible workloads best, because Azure can reclaim that capacity when it needs it.

### Decision guide

A quick way to decide:

- **Reservations:** choose them for **predictable**, long-running workloads with **stable resource** needs.

- **Azure savings plan for compute:** choose it when usage is **steady** but you need **flexibility** across compute services.

- **Spot pricing:** choose it for **fault-tolerant** or interruptible workloads where **the lowest cost matters most**.

| **Option**                     | **Commitment**                         | **Best for**                                     | **Trade-off**                      |
|--------------------------------|----------------------------------------|--------------------------------------------------|------------------------------------|
| Reservations                   | One or three years, specific resources | Stable, predictable, long-running workloads      | Least flexible                     |
| Azure savings plan for compute | One or three years, hourly spend       | Steady usage that shifts across compute services | Commitment to a spend level        |
| Spot pricing                   | None                                   | Interruptible, fault-tolerant workloads          | Azure can evict the VM at any time |

For example, a production SQL workload running 24/7 might suit reservations, a mixed web and API workload that moves among compute services might suit a savings plan, and batch rendering or restartable test jobs are common Spot candidates.

Review these choices regularly as usage patterns change. A workload that starts out interruptible may become business-critical and need to move from Spot to a more predictable pricing model. Likewise, a workload that becomes more stable can move from on-demand usage to a commitment model for better long-term cost efficiency.

## Summary: why and when to use each cost management tool

Managing Azure costs comes down to four jobs: understand what drives the price, estimate before you build, watch spending once you are running, and pick the pricing model that fits each workload. The trade-off throughout is flexibility against savings: the more you commit, or the more interruption you accept, the less you pay.

### Where cost management fits in the Azure ecosystem

- **Factors that affect cost:** what you provision and how you use it sets your bill. Know these before you plan a deployment.

  - **Resource type and consumption:** different resources and settings cost different amounts, and pay-as-you-go charges follow your usage.

  - **Maintenance:** remove resources you no longer need, because leftovers keep billing.

  - **Geography:** prices vary by region, and data leaving Azure is priced by billing zone.

  - **Subscription type and Azure Marketplace:** free allowances and credits lower cost, while third-party solutions add vendor charges.

- **Pricing calculator:** an online tool for estimating the cost of resources before you deploy. Use it to compare regions and tiers and to support budget approval. The figures are estimates and nothing is provisioned.

- **Microsoft Cost Management:** the tools for watching spend after you deploy.

  - **Cost analysis:** visual breakdowns of cost by subscription, resource group, service or time period. Use it to spot sudden increases.

  - **Cost alerts:** one place for budget, credit and department spending quota alerts, so you hear about overspending early.

  - **Budgets:** spending limits that can send alerts or trigger automation, such as shutting down nonproduction resources.

- **Tags:** name and value labels on resources. Use them to group costs by owner, environment or cost centre, and enforce them with Azure Policy. Tags are not inherited from subscriptions or resource groups.

- **Cost optimization options:** pricing models matched to the shape of a workload.

  - **Reservations:** a one- or three-year commitment to specific resources for a discount. Use them for stable, predictable, long-running workloads.

  - **Azure savings plan for compute:** a one- or three-year commitment to an hourly spend. Use it when usage is steady but moves across compute services.

  - **Spot pricing:** spare capacity at the lowest price, which Azure can take back. Use it for fault-tolerant or restartable jobs.

- **Choosing between them:** Reservations give a discount for the least flexibility, a savings plan trades some discount for flexibility across compute, and Spot is cheapest but can be interrupted. Stay on pay-as-you-go when usage is unpredictable, and review the choice as workloads change.

## AZ-900 Mock Exam — Cost management

This mock exam is for practice only. Allow 25 minutes to answer the 20 questions below. Each question is worth 1 point, and each has one best answer.

### Questions

**1. Why can the same resource cost different amounts in different Azure regions?**

> **A)** The cost of power, labour, taxes and fees varies by location
>
> B\) Each region uses a different pricing calculator
>
> C\) Resources in some regions are not metered
>
> D\) Each region requires a different subscription type

**2. In the pay-as-you-go model, what happens if you use less compute during a billing cycle?**

> A\) You pay the same amount as last cycle
>
> **B)** You pay less
>
> C\) Azure charges a penalty fee
>
> D\) Your subscription is cancelled

**3. Which option lets you commit to an hourly spend amount instead of a specific VM type?**

> A\) Reservations
>
> B\) Azure Spot Virtual Machines
>
> **C)** Azure savings plan for compute
>
> D\) Azure Marketplace

**4. What is a billing zone?**

> A\) A group of datacenters within one region
>
> B\) A separate site inside a region with its own power
>
> C\) A department's spending limit
>
> **D)** A geographical grouping of Azure regions used for data-transfer pricing

5.** Which statement about network traffic costs is correct?**

> **A)** Some inbound transfers are free, and outbound transfers are priced by zone
>
> B\) All inbound transfers are charged at the same rate as outbound
>
> C\) Outbound transfers are always free
>
> D\) Pricing is identical in every zone

**6. Why might deprovisioning a VM not remove all of its costs?**

> A\) Azure charges a termination fee
>
> **B)** Related resources such as storage and networking may remain provisioned
>
> C\) VMs keep billing for 30 days after deletion
>
> D\) Resource groups prevent deletion

**7. What can be included in the cost of a product bought through Azure Marketplace?**

> A\) Only the Azure services you use
>
> B\) Only a one-time setup fee
>
> **C)** The Azure services plus the third-party vendor's service or expertise
>
> D\) A free 12-month trial credit

**8. The Total Cost of Ownership (TCO) calculator has been retired. Which tool should you use to estimate Azure costs before deploying?**

> A\) Cost analysis
>
> B\) Azure Policy
>
> C\) Budgets
>
> **D)** The pricing calculator

**9. What happens when you add resources to the pricing calculator?**

> **A)** Nothing is provisioned and you are not charged
>
> B\) The resources are provisioned in a trial subscription
>
> C\) You are charged immediately
>
> D\) A budget is created automatically

**10. Which Cost Management feature gives a quick visual of costs by billing cycle, region or resource?**

> A\) Budget alerts
>
> **B)** Cost analysis
>
> C\) Credit alerts
>
> D\) Resource tags

11.** When are credit alerts generated automatically?**

> A\) At 50% and 75% of a quota
>
> **B)** At 75% and 100% of a budget
>
> C\) At 90% and 100% of your Azure credit balance
>
> D\) Only when a subscription is cancelled

12.** Which customers can use department spending quota alerts?**

> A\) Free trial users
>
> B\) Pay-as-you-go customers only
>
> C\) Azure Marketplace vendors
>
> **D)** Enterprise Agreement customers

13.** What can a budget do in addition to sending alerts?**

> A\) Trigger automation that suspends or changes resources
>
> B\) Move resources to a cheaper region
>
> **C)** Apply a Reservation automatically
>
> D\) Delete a subscription

**14. What is a resource tag?**

> A\) A billing zone identifier
>
> **B)** Metadata made of a name and a value that describes a resource
>
> C\) A type of budget alert
>
> D\) A VM licence

**15. Do resources inherit tags from their resource group or subscription?**

> A\) Yes, always
>
> B\) Only from the subscription
>
> **C)** No, a tag applied at one level does not automatically appear at another
>
> D\) Only when Reservations are used

**16. Which tool can enforce tagging rules, such as requiring an owner tag on new resources?**

> A\) The pricing calculator
>
> B\) Cost analysis
>
> C\) Azure Marketplace
>
> **D)** Azure Policy

17.** Which option best fits a production workload that runs 24/7 with stable resource needs?**

> **A)** Reservations
>
> B\) Spot pricing
>
> C\) Free trial credit
>
> D\) Budget alerts

**18. Which option is the best fit for a batch job that can be restarted if interrupted and needs the lowest cost?**

> A\) Reservations
>
> **B)** Spot pricing
>
> C\) Azure savings plan for compute
>
> D\) Azure Marketplace

19.** What is the main risk of using Azure Spot Virtual Machines?**

> A\) A one-year lock-in
>
> B\) They cannot use storage
>
> C\) Azure can evict them when it needs the capacity back
>
> **D)** They require an hourly spend commitment

**20. A workload becomes more stable over time. What does the module suggest?**

> A\) Move it from a commitment model to Spot pricing
>
> B\) Remove its tags
>
> C\) Switch to a free trial
>
> **D)** Shift from on-demand usage to a commitment model for better long-term efficiency

### Answer key

<details>
<summary><b>Show answers and explanations</b></summary>


1\. A — Prices reflect local costs such as power, labour, taxes and fees.

2\. B — You pay only for what you use in each billing cycle.

3\. C — A savings plan commits you to an hourly spend on eligible compute for one or three years.

4\. D — Billing zones are used for data-transfer pricing and are different from availability zones.

5\. A — Inbound data can be free, while outbound data is priced by zone.

6\. B — Extra resources created with the VM may not be removed with it, so you must clean them up.

7\. C — You may pay for Azure services and for the vendor, whose billing structure applies.

8\. D — The pricing calculator estimates the cost of resources you plan to provision.

9\. A — The calculator is informational only and its prices are estimates.

10\. B — Cost analysis lets you view and explore costs in several ways.

11\. C — Credit alerts fire at 90% and 100% of the Azure Prepayment balance.

12\. D — These alerts are specific to Enterprise Agreement customers.

13\. A — Budgets can trigger automation, such as shutting down nonproduction resources.

14\. B — Tags are name and value pairs that help organize resources and manage costs.

15\. C — Tags are not inherited, so you can design different schemes at each level.

16\. D — Azure Policy can require tags and reapply tags that were removed.

17\. A — Reservations suit stable, predictable, long-running workloads.

18\. B — Spot pricing suits interruptible workloads where lowest cost is the priority.

19\. C — Spot uses unused capacity, which Azure can reclaim.

20\. D — Stable workloads can benefit from commitment pricing.

</details>

