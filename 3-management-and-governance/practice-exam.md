# Practice exam · Part 3 · Describe Azure management and governance

[🏠 Home](../README.md)

Questions written from the notes in this part. Each set has its own answer key, folded so it doesn't spoil the questions. Choose the single best answer. These are study questions, not real exam questions.

**Sets**

- [3.1 · Describe cost management in Azure](#31--describe-cost-management-in-azure)
- [3.2 · Describe features and tools in Azure for governance and compliance](#32--describe-features-and-tools-in-azure-for-governance-and-compliance)
- [3.3 · Describe features and tools for managing and deploying Azure resources](#33--describe-features-and-tools-for-managing-and-deploying-azure-resources)
- [3.4 · Describe monitoring tools in Azure](#34--describe-monitoring-tools-in-azure)

## 3.1 · Describe cost management in Azure

Study first: [3.1](3.1-cost-management.md)

This mock exam is for practice only. Allow 25 minutes to answer the 20 questions below. Each question is worth 1 point, and each has one best answer.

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

**5. Which statement about network traffic costs is correct?**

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

**11. When are credit alerts generated automatically?**

> A\) At 50% and 75% of a quota
>
> **B)** At 75% and 100% of a budget
>
> C\) At 90% and 100% of your Azure credit balance
>
> D\) Only when a subscription is cancelled

**12. Which customers can use department spending quota alerts?**

> A\) Free trial users
>
> B\) Pay-as-you-go customers only
>
> C\) Azure Marketplace vendors
>
> **D)** Enterprise Agreement customers

**13. What can a budget do in addition to sending alerts?**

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

**17. Which option best fits a production workload that runs 24/7 with stable resource needs?**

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

**19. What is the main risk of using Azure Spot Virtual Machines?**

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

## 3.2 · Describe features and tools in Azure for governance and compliance

Study first: [3.2](3.2-governance-and-compliance.md)

This mock exam is for practice only. Allow 25 minutes to answer the 20 questions below. Each question is worth 1 point, and each has one best answer.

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

**10. Which example shows Azure Policy automatically remediating a noncompliant resource?**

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

**13. The Enable Monitoring in Azure Security Center initiative is an example of what?**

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

## 3.3 · Describe features and tools for managing and deploying Azure resources

Study first: [3.3](3.3-managing-and-deploying.md)

This mock exam is for practice only. Allow 25 minutes to answer the 20 questions below. Each question is worth 1 point, and each has one best answer.

**1. Which tool is a web-based, unified console that gives you a graphical interface for managing Azure?**

> A\) Azure CLI
>
> B\) Azure portal
>
> C\) Azure Arc
>
> D\) Bicep

**2. Which statement about Azure Cloud Shell is correct?**

> A\) It must be installed on Windows before you can use it
>
> B\) It supports only Bash commands
>
> C\) It needs separate credentials from your Azure sign-in
>
> D\) It is a browser-based shell that supports both Azure PowerShell and the Azure CLI

**3. What are the commands you run in Azure PowerShell called?**

> A\) Cmdlets
>
> B\) Templates
>
> C\) Modules
>
> D\) Initiatives

**4. What is the main difference between Azure PowerShell and the Azure CLI?**

> A\) Azure PowerShell can manage Azure resources but the Azure CLI cannot
>
> B\) The Azure CLI works only inside the Azure portal
>
> C\) The syntax: Azure PowerShell uses PowerShell commands and the Azure CLI uses Bash commands
>
> D\) The Azure CLI runs only on Linux

**5. On which operating systems can you install the Azure CLI?**

> A\) Windows, Linux and macOS
>
> B\) Windows only
>
> C\) Linux only
>
> D\) None; it runs only in Azure Cloud Shell

**6. How should you treat recommendations from Azure Copilot?**

> A\) Apply them directly to production without review
>
> B\) Ignore them because an AI assistant cannot understand Azure
>
> C\) Validate them, confirm permissions and review deployment changes before applying them
>
> D\) Use them only for billing questions

**7. What does Azure Arc extend to hybrid and multicloud environments?**

> A\) Azure datacenters, so they physically exist on-premises
>
> B\) Azure management and governance, so resources outside Azure can be managed from Azure
>
> C\) Azure Cloud Shell, so it runs on mobile devices
>
> D\) Azure cost reporting for Azure-only resources

**8. Which of the following can Azure Arc manage outside of Azure?**

> A\) Only virtual networks
>
> B\) Only storage accounts
>
> C\) Only Azure App Service web apps
>
> D\) Servers, Kubernetes clusters, Azure data services and SQL Server

**9. A company runs workloads in Azure, in an on-premises datacenter and in another public cloud. It wants consistent governance, policy and inventory tracking across all three from Azure. Which service should it use?**

> A\) Azure Cloud Shell
>
> B\) Bicep
>
> C\) Azure Arc
>
> D\) The Azure portal alone

**10. Azure Arc simplifies management by projecting your existing non-Azure resources into which service?**

> A\) Azure Resource Manager
>
> B\) Azure Cloud Shell
>
> C\) Azure CLI
>
> D\) A Bicep module

**11. What is Azure Resource Manager?**

> A\) A tool for estimating the cost of Azure resources
>
> B\) A browser-based shell for running commands
>
> C\) A service that only monitors the health of resources
>
> D\) The deployment and management service for Azure, used to create, update and delete resources

**12. When you send a request from any Azure tool, API or SDK, what does Azure Resource Manager do with it?**

> A\) Sends it straight to the datacenter without any checks
>
> B\) Authenticates and authorizes it, then sends it to the Azure service that takes the action
>
> C\) Rejects it unless it came from the Azure portal
>
> D\) Converts it into a Bicep file

**13. Why do you see consistent results and capabilities across all Azure management tools?**

> A\) Each tool keeps its own copy of the Azure services
>
> B\) All requests are handled through the same API
>
> C\) Azure Cloud Shell caches the results of every tool
>
> D\) The Azure portal overrides the other tools

**14. What is an Azure Resource Manager template?**

> A\) A JSON file that declaratively defines what you want to deploy to Azure
>
> B\) A PowerShell script that lists step-by-step deployment commands
>
> C\) A report that shows your monthly Azure costs
>
> D\) An extension that adds features to Cloud Shell

**15. What is the benefit of defining dependencies between resources in a Resource Manager template?**

> A\) It lowers the price of the resources
>
> B\) It deletes unused resources automatically
>
> C\) It applies tags to every resource
>
> D\) Resources are deployed in the correct order

**16. What does infrastructure as code (IaC) mean?**

> A\) Writing application code that runs on virtual machines
>
> B\) Buying hardware by submitting code to a vendor
>
> C\) Managing infrastructure through code and templates instead of manual configuration
>
> D\) Clicking through the portal to create each resource

**17. Which statement best describes the declarative syntax of Resource Manager templates?**

> A\) You write step-by-step deployment commands
>
> B\) You can deploy the template only once
>
> C\) You must list the deployment order by hand
>
> D\) You define what to deploy instead of writing step-by-step commands

**18. What is Bicep?**

> A\) A browser-based shell tool
>
> B\) A service for managing hybrid environments
>
> C\) A declarative language for deploying Azure resources through Azure Resource Manager that is generally simpler than JSON templates
>
> D\) A tool for tracking Azure spending

**19. What does it mean that Bicep files are idempotent?**

> A\) Deploying the same file repeatedly keeps deployments consistent
>
> B\) The file can be deployed only once
>
> C\) The file must be converted to JSON by hand before use
>
> D\) The file cannot be reused in other deployments

**20. In Bicep, which feature lets you reuse logic by organizing deployments into reusable components?**

> A\) Dashboards
>
> B\) Modules
>
> C\) Cmdlets
>
> D\) Custom locations

### Answer key

<details>
<summary><b>Show answers and explanations</b></summary>

1\. B — The Azure portal is the web-based, unified console with a graphical interface.

2\. D — Cloud Shell runs in the browser and supports both Azure PowerShell and the Azure CLI (Bash).

3\. A — Azure PowerShell runs commands called cmdlets (command-lets).

4\. C — Both tools do the same work; the difference is the syntax, PowerShell versus Bash.

5\. A — The Azure CLI can be installed on Windows, Linux and macOS, and is also available through Cloud Shell.

6\. C — Copilot is an operational assistant, so you should validate its recommendations, confirm permissions and review changes before production.

7\. B — Azure Arc extends Azure management and governance to hybrid and multicloud environments.

8\. D — Arc can manage servers, Kubernetes clusters, Azure data services, SQL Server and (in preview) virtual machines outside Azure.

9\. C — Azure Arc provides consistent governance, policy and inventory tracking across Azure, on-premises and other clouds.

10\. A — Arc projects non-Azure resources into Azure Resource Manager so they can be managed like Azure resources.

11\. D — Azure Resource Manager is the deployment and management layer used to create, update and delete resources.

12\. B — Resource Manager authenticates and authorizes each request, then passes it to the Azure service.

13\. B — Every tool sends its requests through the same API, so results are consistent.

14\. A — A Resource Manager template is a JSON file that defines the resources to deploy.

15\. D — Declared dependencies make Resource Manager deploy resources in the correct order.

16\. C — IaC manages infrastructure through code and templates rather than manual configuration.

17\. D — Declarative syntax means you describe the desired result instead of writing step-by-step commands.

18\. C — Bicep is a declarative language for deploying resources through Resource Manager, and it is simpler than JSON templates.

19\. A — Idempotent Bicep files give consistent results across repeated lifecycle deployments.

20\. B — Bicep modules let you reuse logic by splitting deployments into components.

</details>

## 3.4 · Describe monitoring tools in Azure

Study first: [3.4](3.4-monitoring.md)

This mock exam is for practice only. Allow 25 minutes to answer the 20 questions below. Each question is worth 1 point, and each has one best answer.

**1. Which Azure service evaluates your resources and recommends ways to improve reliability, security, performance and cost?**

> A\) Azure Monitor
>
> B\) Azure Advisor
>
> C\) Azure Service Health
>
> D\) Application Insights

**2. Which of the following is a category of Azure Advisor recommendations?**

> A\) Networking
>
> B\) Governance
>
> C\) Availability
>
> D\) Operational Excellence

**3. What can you do with an Azure Advisor recommendation?**

> A\) Act on it right away, postpone it or dismiss it
>
> B\) Only view it, because Advisor cannot be acted on
>
> C\) Apply it only after 24 hours have passed
>
> D\) Dismiss it, but never postpone it

**4. Which Azure Advisor category helps you reduce your Azure spending?**

> A\) Reliability
>
> B\) Performance
>
> C\) Cost
>
> D\) Security

**5. Which Azure Advisor category detects threats and vulnerabilities that could lead to breaches?**

> A\) Security
>
> B\) Performance
>
> C\) Operational Excellence
>
> D\) Cost

**6. How can you narrow down the recommendations shown on the Azure Advisor dashboard?**

> A\) Only by Azure region
>
> B\) Only by virtual machine size
>
> C\) By subscription, resource group or service
>
> D\) You cannot filter the dashboard

**7. Which Azure Service Health view gives you a global picture of Azure health across all services and regions?**

> A\) Resource Health
>
> B\) Service Health
>
> C\) Azure Monitor
>
> D\) Azure Status

**8. You want to know whether a specific virtual machine has a problem, and whether the cause is on Azure's side or yours. Which view should you use?**

> A\) Azure Status
>
> B\) Resource Health
>
> C\) Service Health
>
> D\) Azure Advisor

**9. Which view shows outages, planned maintenance and health advisories for the services and regions you actually use?**

> A\) Azure Status
>
> B\) Resource Health
>
> C\) Service Health
>
> D\) Application Insights

**10. When an event affects one of your workloads, what does Azure Service Health give you so that you can respond quickly?**

> A\) Links to support
>
> B\) Automatic failover to another region
>
> C\) An automatic service credit
>
> D\) An automatic redeployment of the workload

**11. What does Azure Service Health retain so that you can spot recurring trends?**

> A\) Billing invoices
>
> B\) Virtual machine snapshots
>
> C\) Application logs
>
> D\) Historical alerts

**12. Which environments can Azure Monitor work with?**

> A\) Azure only
>
> B\) Azure, on-premises and multicloud environments
>
> C\) On-premises environments only
>
> D\) Microsoft 365 only

**13. Which tool in the Azure portal do you use to write and run queries against the data that Azure Monitor collects?**

> A\) Log Analytics
>
> B\) Azure Status
>
> C\) Azure Advisor
>
> D\) Resource Health

**14. To set up an Azure Monitor alert, which two things do you create to define the condition and to control who is notified?**

> A\) A budget and a quota
>
> B\) A policy and an initiative
>
> C\) A lock and a tag
>
> D\) An alert rule and an action group

**15. Which type of alert can watch for a specific error pattern across multiple resources?**

> A\) Metric alert
>
> B\) Spending alert
>
> C\) Log alert
>
> D\) Credit alert

**16. Which services can reuse the same action group?**

> A\) Only Azure Monitor
>
> B\) Azure Monitor, Azure Service Health and Azure Advisor
>
> C\) Only Application Insights
>
> D\) No other service; each needs its own

**17. Which Azure Monitor feature monitors the performance and usage of your web applications, wherever they run?**

> A\) Resource Health
>
> B\) Azure Status
>
> C\) Azure Advisor
>
> D\) Application Insights

**18. How can you set up Application Insights?**

> A\) Add an SDK to your application code, or enable the agent without code changes
>
> B\) Install it from Azure Marketplace and restart the application
>
> C\) Create an Azure Policy assignment
>
> D\) Attach it to a virtual machine only

**19. What do Application Insights availability tests do?**

> A\) Estimate the cost of your application
>
> B\) Send synthetic requests to your application to confirm it is responding
>
> C\) Scan your application for security vulnerabilities
>
> D\) Back up your application data

**20. Which of the following can Application Insights monitor?**

> A\) Billing invoices
>
> B\) The management group hierarchy
>
> C\) Dependency calls and their performance
>
> D\) Subscription spending quotas

### Answer key

<details>
<summary><b>Show answers and explanations</b></summary>

1\. B — Advisor recommends improvements to reliability, security, performance and cost.

2\. D — Operational Excellence is one of Advisor's five categories.

3\. A — Each recommendation can be acted on, postponed or dismissed.

4\. C — The Cost category finds ways to reduce your Azure spending.

5\. A — Security detects threats and vulnerabilities that could lead to breaches.

6\. C — The dashboard can be filtered by subscription, resource group or service.

7\. D — Azure Status shows the health of all Azure services and regions worldwide.

8\. B — Resource Health covers one resource and shows whether the issue is Azure's or yours.

9\. C — Service Health shows outages, maintenance and advisories for the services you use.

10\. A — Service Health provides links to support so you can respond quickly.

11\. D — Historical alerts are retained so you can spot recurring trends.

12\. B — Azure Monitor works with Azure, on-premises and multicloud environments.

13\. A — Log Analytics is where you write and run queries against the data that Azure Monitor collects.

14\. D — The alert rule sets the condition; the action group controls who is notified.

15\. C — Log alerts can watch for an error pattern across multiple resources.

16\. B — Action groups are reusable across Azure Monitor, Azure Service Health and Azure Advisor.

17\. D — Application Insights monitors web application performance and usage anywhere.

18\. A — Add an SDK to your code, or enable the agent without code changes.

19\. B — Availability tests send synthetic requests to confirm your application responds.

20\. C — Application Insights can monitor dependency calls and their performance.

</details>

