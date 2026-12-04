# Describe features and tools in Azure for governance and compliance

[← Back to Describe Azure management and governance](README.md) · [Repo home](../README.md)

> **Source:** Microsoft Learn module [Describe features and tools in Azure for governance and compliance](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-azure-for-governance-compliance/) · study notes with summaries, diagrams and a mock exam.

## Describe the purpose of Microsoft Purview

Microsoft Purview is a family of data governance, risk and compliance solutions that gives you a single, unified view of your data. It brings together insights about your **on-premises, multicloud and software-as-a-service (SaaS)** data, and it keeps you current on your data landscape through three **capabilities**:

- **Automated data discovery:** finds the data you hold without manual inventory work.

- **Sensitive data classification:** labels data according to how sensitive it is.

- **End-to-end data lineage:** shows where data came from and how it has moved.

Two main solution areas make up Microsoft Purview: **risk and compliance**, and **unified data governance**.

<img src="images/module-2-governance-and-compliance/image5.png" width="401" alt="Diagram showing Microsoft Purview processing data from multiple sources into risk and compliance and unified data governance solutions." />

### Microsoft Purview risk and compliance solutions

Microsoft 365 is a core component of the Purview risk and compliance solutions. Services such as Microsoft Teams, OneDrive and Exchange are among those Purview uses to manage and monitor your data. By doing so, it helps your team:

- **Protect:** sensitive data across clouds, apps and devices.

- **Identify:** data risks and manage regulatory compliance requirements.

- **Get started:** begin working toward regulatory compliance.

### Unified data governance

Purview's data governance capabilities cover data stored in **Azure, in SQL and Hive databases, on-premises** and even in **other clouds** such as Amazon S3. They help your team:

- **Map your data:** create an up-to-date map of your entire data estate, including data classification and end-to-end lineage.

- **Find sensitive data:** identify where sensitive data is stored in your estate.

- **Enable discovery:** give data consumers a secure environment in which to find valuable data.

- **Gain insight:** generate insights about how your data is stored and used.

- **Control access:** manage access to the data in your estate securely and at scale.

## Describe the purpose of Azure Policy

Azure Policy is an Azure service for creating, assigning and managing policies that **control or audit your resources**. Its rules apply to your **resource** configurations so that they **stay compliant** with your standards, and it can **alert** you when a configuration changes.

<img src="images/module-2-governance-and-compliance/image6.png" width="451" alt="Diagram showing Azure Policy flow from policy grouping through initiative assignment, scope inheritance, and resource evaluation." />

### How does Azure Policy define policies?

You can define **individual** policies and groups of related policies, known as initiatives. Azure Policy **evaluates** your **resources**, **highlights** those that are **not compliant**, and can also **prevent** noncompliant resources from being **created**.

- **Scope:** policies can be set on a specific **resource, resource group, subscription** and so on.

- **Inheritance:** a policy set at a high level applies automatically to everything within it. A policy on a resource group, for example, reaches every resource created in that group.

- **Built-in definitions:** policy and initiative definitions come built in for Storage, Networking, Compute, Security Center and Monitoring.

- **Continuous evaluation:** a policy that allows only certain VM sizes is invoked when you create or resize a VM, and Azure Policy also **evaluates** VMs created **before** the policy existed.

- **Remediation:** in some cases, Azure Policy **fixes** noncompliant resources **automatically**, for example by adding a missing AppName tag. You keep control because resources can be marked as exceptions.

- **Azure DevOps:** Azure Policy applies the policies of continuous integration and delivery pipelines for the pre-deployment and post-deployment phases of your applications.

### Policy guardrails for AI-assisted changes

If your teams use Copilot recommendations or agent-like automation, Azure Policy still enforces your standards. You can require allowed locations, required tags, approved resource SKUs and security baseline controls no matter how a change was proposed. Teams can move faster with AI assistance while changes stay compliant with organizational and regulatory requirements.

### What are Azure Policy initiatives?

An initiative groups related policies so you can track your compliance state against a larger goal. The initiative definition contains all of the related policy definitions.

For example, the initiative Enable Monitoring in Azure Security Center monitors all available security recommendations for all Azure resource types in Azure Security Center. It contains over 100 policy definitions, including:

- **Monitor unencrypted SQL Database in Security Center:** monitors for unencrypted SQL databases and servers.

- **Monitor OS vulnerabilities in Security Center:** monitors servers that do not meet the configured OS vulnerability baseline.

- **Monitor missing Endpoint Protection in Security Center:** monitors servers that have no endpoint protection agent installed.

## Describe the purpose of resource locks

A resource lock prevents resources from being accidentally deleted or changed. Even with Azure role-based access control (Azure RBAC) in place, someone with the right level of access could still delete a critical cloud resource. Locks **stop deletion** or **updates**, depending on the lock type. You can apply a lock to an individual **resource**, a **resource group** or an entire **subscription**, and locks are **inherited**, so a lock on a resource group also applies to every resource inside it.

<img src="images/module-2-governance-and-compliance/image7.png" width="438" alt="Diagram showing the two resource lock types, Delete and ReadOnly, with their actions and inheritance behavior." />

### Types of resource locks

There are two types of resource lock: one that prevents users from deleting a resource, and one that prevents them from changing or deleting it. The table below compares them.

| **Lock type** | **Read the resource** | **Update the resource** | **Delete the resource** |
|---------------|-----------------------|-------------------------|-------------------------|
| Delete        | Yes                   | Yes                     | No                      |
| ReadOnly      | Yes                   | No                      | No                      |

A ReadOnly lock is similar to restricting every authorized user to the permissions of the Reader role.

### How do I manage resource locks?

You can manage resource locks from the Azure portal, PowerShell, the Azure CLI or an Azure Resource Manager template. In the Azure portal, go to the Locks section of a resource's Settings pane to view, add or delete locks.

### How do I delete or change a locked resource?

Locking helps prevent accidental changes, but you can still change a locked resource by following a two-step process: first remove the lock, then perform any action you have permission to perform.

**Note:** Resource locks apply regardless of RBAC permissions. Even the owner of a resource must remove the lock before doing the blocked activity.

## Describe the purpose of the Service Trust portal

The Microsoft Service Trust Portal gives you access to content, tools and other resources about Microsoft security, privacy and compliance practices. It contains details about how Microsoft implements the controls and processes that protect its cloud services and customer data.

To open some of the resources you must sign in with your Microsoft cloud services account (a Microsoft Entra work or school account) and accept the Microsoft non-disclosure agreement for compliance materials.

### Accessing the Service Trust Portal

You can reach the portal at https://servicetrust.microsoft.com/. Its features and content are available from the main menu:

- **Service Trust Portal:** a quick link back to the portal home page.

- **My Library:** lets you save (pin) documents for quick access and set up notifications when documents in your library are updated.

- **All Documents:** a single landing place for the documents on the portal, from which you can pin documents to My Library.

**Note: **Service Trust Portal reports and documents are available to download for at least 12 months after publishing, or until a new version of the document becomes available.

## Summary: why and when to use each governance and compliance service

Governance and compliance in Azure comes down to four jobs: know and protect your data, keep resource configurations within your standards, stop accidental changes and deletions, and see how Microsoft itself protects the platform. The trade-off throughout is control against convenience: the stricter the guardrail, the more steps it takes to make a legitimate change.

### Where governance and compliance fit in the Azure ecosystem

- **Microsoft Purview:** one view of your data wherever it lives: Azure, on-premises, other clouds and software as a service. Use it to find and classify data, trace where it came from and work toward compliance.

  - **Risk and compliance:** protects sensitive data across clouds, apps and devices and helps you manage regulatory requirements. Use it for Microsoft 365 data such as Teams, OneDrive and Exchange.

  - **Unified data governance:** maps your whole data estate and manages access to it. Use it to know where sensitive data sits and to let people find trustworthy data safely.

- **Azure Policy:** rules that control or audit how resources are configured, such as allowed regions, VM sizes or required tags. Use it to keep every resource, including older ones, within your standards. Policies are inherited and can fix some problems automatically.

  - **Initiatives:** groups of related policies that track compliance against a bigger goal. Use them instead of managing many single policies one by one.

- **Resource locks:** a safeguard that stops people from accidentally deleting or changing a resource, even when they have permission. Apply one to a resource, resource group or subscription and it is inherited.

  - **Delete lock:** people can still read and change the resource but cannot delete it. Use it for resources that are updated often but must never disappear.

  - **ReadOnly lock:** people can only read the resource. Use it for resources that should stay exactly as they are.

- **Service Trust Portal:** Microsoft's library of security, privacy and compliance reports. Use it when you need evidence of how Microsoft protects its cloud services, for example during an audit. Some content needs a Microsoft Entra work or school sign-in.

- **Choosing between them:** Purview is about your data, Azure Policy is about how resources are configured, locks protect resources from accidental change and the Service Trust Portal gives you evidence from Microsoft. A policy says what is allowed, while a lock blocks a change even from someone who would otherwise be allowed to make it.

## AZ-900 Mock Exam — Governance and compliance

This mock exam is for practice only. Allow 25 minutes to answer the 20 questions below. Each question is worth 1 point, and each has one best answer.

### Questions

**1. Which statement best describes Microsoft Purview?**

> A\) A service that estimates the cost of Azure resources
>
> **B)** A family of data governance, risk and compliance solutions that gives you a unified view of your data
>
> C\) A feature that prevents resources from being deleted
>
> D\) A portal that publishes Microsoft compliance reports

**2. Which three capabilities keep you up to date on your data landscape in Microsoft Purview?**

> A\) Resource locks, policy initiatives and billing zones
>
> B\) Cost analysis, budgets and alerts
>
> C\) Tagging, reservations and savings plans
>
> **D)** Automated data discovery, sensitive data classification and end-to-end data lineage

**3. What are the two main solution areas of Microsoft Purview?**

> **A)** Risk and compliance, and unified data governance
>
> B\) Cost management, and resource locks
>
> C\) Policy initiatives, and the Service Trust Portal
>
> D\) Data lineage, and billing zones

**4. Which services are examples of those that Purview risk and compliance solutions use to manage and monitor your data?**

> A\) Azure Spot Virtual Machines and Azure Marketplace
>
> B\) Resource locks and tags
>
> **C)** Microsoft Teams, OneDrive and Exchange
>
> D\) The pricing calculator and Cost Management

**5. Where can Purview unified data governance manage your data?**

> A\) Only in Azure
>
> **B)** Across Azure, SQL and Hive databases, on-premises and other clouds such as Amazon S3
>
> C\) Only in Microsoft 365
>
> D\) Only in on-premises datacenters

**6. What does Azure Policy do?**

> **A)** Creates, assigns and manages policies that control or audit your resources
>
> B\) Locks resources so they cannot be deleted
>
> C\) Publishes Microsoft compliance reports
>
> D\) Estimates the cost of resources before deployment

**7. What is an Azure Policy initiative?**

> A\) A lock applied to a subscription
>
> B\) A report in the Service Trust Portal
>
> C\) A budget alert
>
> **D)** A group of related policy definitions used to track compliance with a larger goal

**8. You set an Azure Policy on a resource group. What happens to resources created in that group?**

> A\) They are exempt from the policy
>
> B\) Only existing resources receive the policy
>
> **C)** They automatically receive the same policy because policies are inherited
>
> D\) They must be tagged before the policy applies

**9. What do you need to open some of the resources on the Service Trust Portal?**

> A\) A paid Azure subscription
>
> **B)** A Microsoft Entra work or school account sign-in and acceptance of the Microsoft non-disclosure agreement
>
> C\) An agent installed on your VMs
>
> D\) A ReadOnly lock on the subscription

10.** Which example shows Azure Policy automatically remediating a noncompliant resource?**

> A\) Deleting a subscription
>
> B\) Blocking all deletions in a resource group
>
> C\) Emailing the account owners
>
> **D)** Adding a required AppName tag when it is missing

**11. What does My Library on the Service Trust Portal let you do?**

> **A)** Save (pin) documents for quick access and get notified when they are updated
>
> B\) Apply locks to documents
>
> C\) Define policy initiatives
>
> D\) Map your data estate

**12. Why do teams using Copilot recommendations or agent-like automation still benefit from Azure Policy?**

> A\) Azure Policy is switched off for automated changes
>
> B\) It only audits changes made by people
>
> **C)** It enforces standards such as allowed locations and required tags however a change was proposed
>
> D\) It replaces the need for approvals

13.** The Enable Monitoring in Azure Security Center initiative is an example of what?**

> A\) A resource lock
>
> **B)** An initiative that contains over 100 policy definitions
>
> C\) A budget
>
> D\) An Azure Marketplace solution

**14. What is the purpose of a resource lock?**

> **A)** To prevent resources from being accidentally deleted or changed
>
> B\) To reduce the cost of a resource
>
> C\) To classify sensitive data
>
> D\) To download compliance documents

**15. At which levels can a resource lock be applied?**

> A\) Only an individual resource
>
> B\) Only a resource group
>
> C\) Only a subscription
>
> **D)** An individual resource, a resource group or an entire subscription

**16. What can authorized users do to a resource that has a Delete lock?**

> A\) Nothing at all
>
> B\) Read it only
>
> **C)** Read and modify it but not delete it
>
> D\) Delete it but not modify it

**17. Which lock type is similar to restricting all authorized users to the Reader role?**

> **A)** ReadOnly
>
> B\) Delete
>
> C\) Inherited
>
> D\) Initiative

**18. You own a resource that has a lock. What must you do before you can delete it?**

> A\) Nothing, because owners override locks
>
> B\) Ask Azure Policy for an exception
>
> C\) Delete the subscription
>
> **D)** Remove the lock first, then delete the resource

**19. Where in the Azure portal can you view, add or delete resource locks?**

> A\) The Cost analysis page
>
> B\) The Budgets page
>
> **C)** The Locks section of a resource's Settings pane
>
> D\) My Library on the Service Trust Portal

**20. What is the Service Trust Portal for?**

> A\) Applying policies to resources
>
> **B)** Providing content, tools and resources about Microsoft security, privacy and compliance practices
>
> C\) Locking resources against deletion
>
> D\) Mapping your data estate

### Answer key

<details>
<summary><b>Show answers and explanations</b></summary>


1\. B — Purview is a family of data governance, risk and compliance solutions with a single, unified view of your data.

2\. D — Discovery, classification and lineage are the capabilities the module names.

3\. A — Purview is made up of risk and compliance solutions and unified data governance solutions.

4\. C — Microsoft 365 services such as Teams, OneDrive and Exchange are core to the risk and compliance solutions.

5\. B — It covers on-premises, multicloud and SaaS data, including other clouds such as Amazon S3.

6\. A — Azure Policy enforces rules on resource configurations so they stay compliant with your standards.

7\. D — An initiative groups related policies so you can track compliance against a bigger goal.

8\. C — Policies are inherited by everything within the scope where they are set.

9\. B — Some resources require authentication and acceptance of the Microsoft NDA for compliance materials.

10\. D — The module gives adding a missing AppName tag as an example of remediation.

11\. A — My Library lets you pin documents and receive update notifications.

12\. C — Policy guardrails apply no matter how a change was proposed.

13\. B — It groups more than 100 policy definitions that monitor security recommendations.

14\. A — Locks guard against accidental deletion or modification.

15\. D — Locks can be applied at any of these scopes and are inherited.

16\. C — A Delete lock blocks deletion only.

17\. A — A ReadOnly lock allows reading but not updating or deleting.

18\. D — Locks apply regardless of RBAC permissions, so even an owner must remove the lock first.

19\. C — Locks are managed from the Locks section under a resource's Settings.

20\. B — It gives access to details of how Microsoft protects its cloud services and customer data.

</details>

