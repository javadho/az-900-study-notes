# Describe monitoring tools in Azure

[← Back to Describe Azure management and governance](README.md) · [Repo home](../README.md)

> **Source:** Microsoft Learn module [Describe monitoring tools in Azure](https://learn.microsoft.com/en-us/training/modules/describe-monitoring-tools-azure/) · study notes with summaries, diagrams and a mock exam.

## Describe the purpose of Azure Advisor

Azure Advisor evaluates your Azure resources and makes **recommendations** to help you improve reliability, security, performance and cost efficiency. Think of it as a personalized best-practices guide built into the Azure portal. Each recommendation comes with a suggested action that you can take right away, postpone or dismiss.

You can also set up notifications so that Advisor alerts you when new recommendations appear. The Advisor dashboard shows recommendations for all of your subscriptions, and you can filter them by subscription, resource group or service.

### Recommendation categories

Advisor groups its recommendations into five categories:

- **Reliability:** helps keep your applications running by flagging configuration risks.

- **Security:** detects threats and vulnerabilities that could lead to breaches.

- **Performance:** identifies changes that can speed up your applications.

- **Operational Excellence:** suggests **workflow** and **deployment** improvements.

- **Cost:** finds ways to reduce your Azure spending.

**Note:** Advisor only recommends. It never changes your resources on its own, so you decide whether to act on, postpone or dismiss each recommendation.

## Describe Azure Service Health

Azure Service Health keeps you informed about the **health of Azure itself and of the specific resources you run**. It combines three views that narrow in scope from global down to individual resources.

<img src="images/module-4-monitoring-tools/image11.png" width="500" alt="Diagram showing three Azure Service Health views narrowing in scope: Azure Status, Service Health, and Resource Health." />

### Three health views

- **Azure Status:** gives you a **global** picture of Azure health across all services and regions. Check it when you hear about a widespread outage and want to know whether Azure is affected.

- **Service Health:** focuses on the **Azure services** and **regions** you actually use. Because you are signed in, it knows which services matter to you and shows outages, planned maintenance and health advisories for your environment. You can set up alerts so that you are notified automatically.

- **Resource Health:** zooms in on **individual resources**, such as one virtual machine. It tells you whether the resource is running normally or has a problem, and whether the cause is on Azure's side or yours.

Used together, these three views give you visibility from broad service events all the way down to a single resource. Historical alerts are also retained, so you can spot recurring trends.

| **Health view** | **Scope**                                | **What it tells you**                                                                 |
|-----------------|------------------------------------------|---------------------------------------------------------------------------------------|
| Azure Status    | All Azure services and regions worldwide | Whether a widespread Azure outage is under way                                        |
| Service Health  | The services and regions you use         | Outages, planned maintenance and health advisories that affect you                    |
| Resource Health | A single resource, such as one VM        | Whether that resource is healthy, and whether the problem is on Azure's side or yours |

### Operational value

When an event affects one of your workloads, Azure Service Health provides links to support so that you can respond quickly.

## Describe Azure Monitor

Azure Monitor is a platform for **collecting, analyzing and acting** on **data** from your Azure resources and applications. It works with **Azure, on-premises and multicloud** environments.

<img src="images/module-4-monitoring-tools/image12.png" width="532" alt="Diagram" />

Azure Monitor gathers **logs and metrics** from your applications, operating systems and network layers, stores that data centrally, and makes it available through dashboards, queries and alerts.

### Azure Log Analytics

Log Analytics is the tool in the Azure portal where you **write and run queries against the data that Azure Monitor collects.** You can do simple filtering, such as finding all errors in the last hour, or run advanced analytics to visualize trends over time.

### Azure Monitor Alerts

Alerts notify you when Azure Monitor detects that a condition you defined has been met. You create an alert rule that specifies the condition, and an action group that controls who is notified and what happens next.

Alerts can be metric-based or log-based. For example, a metric alert can send you an email when a VM's CPU stays above 80%, while a log alert can watch for a specific error pattern across multiple resources.

**Note:** Action groups are reusable. The same action group can be used by Azure Monitor, Azure Service Health and Azure Advisor.

### Application Insights

Application Insights is an Azure Monitor feature that **monitors the performance and usage of your web applications**, whether they run in Azure, on-premises or in another cloud. You can set it up by adding an SDK to your application code, or by enabling the Application Insights agent without any code changes.

Application Insights can monitor:

- Request rates, response times and failure rates

- Dependency calls and their performance

- Page load times, user counts and session trends

- Server performance counters such as CPU, memory and network usage

You can also set up availability tests that send synthetic requests to your application, so you know it is responding even during low-traffic periods.

## Summary: why and when to use each monitoring tool

Azure's monitoring tools answer three different questions: what could I improve, is Azure itself healthy, and what is my environment doing right now. The trade-off is ready-made guidance against detail. Advisor and Service Health give you quick answers with little setup, while Azure Monitor takes more effort but gives you the most control.

### Where monitoring tools fit in the Azure ecosystem

- **Azure Advisor:** a personalized best-practices guide built into the Azure portal. Use it to get recommendations on reliability, security, performance, operational excellence and cost, and then act on, postpone or dismiss each one. Reach for it when you want to improve an environment that already exists.

- **Azure Service Health:** tells you about the health of Azure and of the resources you run, from the global picture down to a single resource. Use it to find out whether a problem is yours or Azure's, and to plan around maintenance.

  - **Azure Status:** the global view of all services and regions. Use it when you hear about a widespread outage.

  - **Service Health:** the view for the services and regions you use, with outages, planned maintenance and health advisories. Use it to set up alerts for events that affect you.

  - **Resource Health:** the view for one resource, such as a VM. Use it to see whether a problem is on Azure's side or yours.

- **Azure Monitor:** a platform that collects, analyzes and acts on data from Azure, on-premises and multicloud environments. Use it when you need to know what your environment is actually doing.

  - **Azure Log Analytics:** the place to write and run queries against the data Azure Monitor collects. Use it to look for errors or trends.

  - **Azure Monitor Alerts:** alert rules and action groups that notify the right people when a condition is met. Use them to react quickly without watching dashboards.

  - **Application Insights:** monitors the performance and usage of web applications wherever they run. Use it to track response times, failures and availability.

- **Choosing between them:** use Advisor to improve what you have, Service Health to learn whether Azure is the cause of a problem, and Azure Monitor to collect and analyze detailed data and get alerted. The first two are quick, ready-made views, while Azure Monitor needs more setup but gives you the most control.

## AZ-900 Mock Exam — Monitoring tools

This mock exam is for practice only. Allow 25 minutes to answer the 20 questions below. Each question is worth 1 point, and each has one best answer.

### Questions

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

