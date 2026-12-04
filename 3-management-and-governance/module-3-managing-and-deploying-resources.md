# Describe features and tools for managing and deploying Azure resources

[← Back to Describe Azure management and governance](README.md) · [Repo home](../README.md)

> **Source:** Microsoft Learn module [Describe features and tools for managing and deploying Azure resources](https://learn.microsoft.com/en-us/training/modules/describe-features-tools-manage-deploy-azure-resources/) · study notes with summaries, diagrams and a mock exam.

## Describe tools for interacting with Azure

To get the most out of Azure, you need a way to interact with your environment: the management groups, subscriptions, resource groups and resources it contains. Azure offers several tools for this, and many teams add an AI assistant on top:

- **Azure portal:** a web-based console with a graphical interface.

- **Azure Cloud Shell:** a browser-based shell you open from the portal.

- **Azure PowerShell:** command-line management with PowerShell cmdlets.

- **Azure Command Line Interface (CLI):** command-line management with Bash-style commands.

- **Copilot in Azure:** an AI assistant that helps with common operations tasks.

```mermaid
flowchart LR
    portal["Azure portal<br/>(web GUI)"] --> arm
    shell["Azure Cloud Shell<br/>(browser shell)"] --> arm
    ps["Azure PowerShell<br/>(cmdlets)"] --> arm
    cli["Azure CLI<br/>(az commands)"] --> arm
    copilot["Copilot in Azure<br/>(natural language)"] --> arm
    shell -. runs .-> ps
    shell -. runs .-> cli
    arm["Azure Resource Manager<br/>authenticates, authorizes, deploys"] --> res["Your Azure resources"]
```
*Diagram added for the GitHub version: every management tool sends its request through Azure Resource Manager; Cloud Shell is where PowerShell and the CLI can run in the browser.*

### AI-assisted operations with Copilot in Azure

Copilot in Azure is an AI assistant that helps administrators work faster by giving contextual guidance in natural language. It can help you explore services, understand configuration options and draft commands or scripts. Depending on your environment, some workflows can even be agent-like, where the assistant helps coordinate multi-step tasks.

**Note:** Treat Copilot as an operational assistant. Always validate its recommendations, confirm permissions and review deployment changes before applying them in production.

### What is the Azure portal?

The Azure portal is a web-based, unified console that offers a graphical alternative to command-line tools. With it, you can:

- **Build, manage and monitor:** everything from simple web apps to complex cloud deployments.

- **Create custom dashboards:** for an organized view of your resources.

- **Configure accessibility options:** for the best experience.

The portal is designed for resiliency and continuous availability. It has a presence in every Azure datacenter, so it withstands individual datacenter failures and avoids network slowdowns by being close to users. It also updates continuously without downtime for maintenance.

### Azure Cloud Shell

Azure Cloud Shell is a browser-based shell for creating, configuring and managing Azure resources. You open it from the portal by selecting the Cloud Shell icon.

<img src="images/module-3-managing-and-deploying-resources/image8.png" width="672" alt="Diagram showing the five Azure management tools: Azure portal, Cloud Shell, Azure PowerShell, Azure CLI, and Copilot in Azure." />

Cloud Shell stands out for three reasons:

- **No installation:** it runs in the browser, so there is nothing to install or configure locally.

- **Already signed in:** it uses your Azure credentials, so it knows who you are and what permissions you have.

- **Your choice of shell:** it supports both Azure PowerShell and the Azure CLI (which uses Bash).

### What is Azure PowerShell?

Azure PowerShell is a shell where developers, DevOps engineers and IT professionals run commands called cmdlets (command-lets). These commands call the Azure REST API to perform management tasks. You can run a cmdlet on its own for a one-off change, or combine cmdlets to orchestrate larger jobs such as:

- **Routine operations:** the setup, teardown and maintenance of one resource or several connected resources.

- **Full deployments:** deploying an entire infrastructure, which may contain dozens or hundreds of resources, from imperative code.

Saving the commands in a script makes the process repeatable and automatable. Besides Cloud Shell, you can install Azure PowerShell on Windows, Linux and macOS.

### What is the Azure CLI?

The Azure CLI does the same jobs as Azure PowerShell; the main difference is the syntax. PowerShell uses PowerShell commands, while the Azure CLI uses Bash commands. It handles single tasks or complex operations through code, and it can be installed on Windows, Linux and macOS or used through Cloud Shell. Because the two are so similar, the choice mostly comes down to which language you know best.

The table below compares the tools side by side.

| **Tool**          | **How you use it**                              | **Best for**                                                     |
|-------------------|-------------------------------------------------|------------------------------------------------------------------|
| Azure portal      | Web-based graphical interface                   | Visual management, dashboards and learning your way around Azure |
| Azure Cloud Shell | Browser-based shell, nothing to install         | Running quick commands from anywhere, already signed in          |
| Azure PowerShell  | PowerShell cmdlets on Windows, Linux and macOS  | Scripting and automation if you know PowerShell                  |
| Azure CLI         | Bash-style commands on Windows, Linux and macOS | Scripting and automation if you prefer Bash                      |
| Copilot in Azure  | Natural-language AI assistant                   | Exploring services and drafting commands (validate before use)   |

## Describe the purpose of Azure Arc

Managing hybrid and multicloud environments can get complicated quickly. Azure has tools to provision, configure and monitor Azure resources, but what about on-premises resources in a hybrid setup, or resources in another public cloud? Azure Arc works with Azure Resource Manager to **extend Azure's governance** and monitoring to those environments. It gives you one consistent management platform across Azure, on-premises datacenters and other clouds.

<img src="images/module-3-managing-and-deploying-resources/image9.png" width="672" alt="Diagram showing Azure Arc extending unified management across Azure, on-premises, and multicloud environments." />

Azure Arc gives you a centralized, unified way to:

- **Manage everything together:** by projecting your existing non-Azure resources into Azure Resource Manager.

- **Treat outside resources like Azure ones:** managing multicloud and hybrid virtual machines, Kubernetes clusters and databases as if they were running in Azure.

- **Use familiar tools:** applying Azure services and management capabilities wherever the resources live.

- **Blend old and new practices:** continuing traditional ITOps while introducing DevOps practices for cloud-native patterns.

- **Use custom locations:** as an abstraction layer on top of Azure Arc-enabled Kubernetes clusters and cluster extensions.

### Practical scenario

Imagine your organization runs workloads in Azure, in an on-premises datacenter and in another public cloud. With Azure Arc, operations teams can apply consistent governance, policy and inventory tracking across all three from Azure, instead of juggling a separate set of tools for each environment.

### What can Azure Arc do outside of Azure?

Azure Arc can currently manage these resource types when they are hosted outside of Azure:

- **Servers:** physical or virtual machines running outside Azure.

- **Kubernetes clusters:** container platforms running anywhere.

- **Azure data services: Azure-based data services** running on your own infrastructure.

- **SQL Server:** instances of SQL Server hosted outside Azure.

- **Virtual machines (preview):** a capability that was still in preview when the module was written.

## Describe Azure Resource Manager and Azure ARM templates

Azure Resource Manager is the deployment and management service for Azure. It is the management layer you use to create, update and delete resources in your Azure account, so it is involved whenever you do anything with your resources.

When you send a request from any Azure tool, API or SDK, Resource Manager receives it, authenticates and authorizes it, and then passes it to the Azure service that takes the action. Because every request goes through the same API, you see consistent results and capabilities in all the tools.

<img src="images/module-3-managing-and-deploying-resources/image10.png" width="672" alt="Diagram showing the Azure Resource Manager request flow from management tools through authentication to Azure services." />

### Azure Resource Manager benefits

With Azure Resource Manager, you can:

- **Use declarative templates:** manage your infrastructure with templates rather than scripts. A Resource Manager template is a JSON file that defines what you want to deploy.

- **Work with groups:** deploy, manage and monitor all the resources for your solution together rather than one by one.

- **Re-deploy with confidence:** redeploy your solution throughout the development life cycle and get a consistent state each time.

- **Define dependencies:** so resources are deployed in the correct order.

- **Apply access control:** because role-based access control (RBAC) is built natively into the management platform.

- **Apply tags:** to organize your subscription and support cost reporting.

### Infrastructure as code

Infrastructure as code (IaC) means **managing infrastructure through code and templates instead of manual configuration**. At a fundamentals level, you can start with Azure CLI or Azure PowerShell and grow into repeatable environment deployments with Azure Resource Manager templates and Bicep.

### Azure Resource Manager templates

Azure Resource Manager templates describe the Azure resources you want in declarative JSON. Azure validates the template before deployment and then creates the resources in the right order, in parallel where possible. You define the desired end state, and Resource Manager handles the deployment. Templates can also call PowerShell or Bash scripts when setup steps are needed before or after resource creation.

Templates give you several key benefits:

- **Declarative syntax:** define what to deploy instead of writing step-by-step commands.

- **Repeatable results:** reuse the same template across environments for consistent outcomes.

- **Orchestration:** Resource Manager handles dependency order and parallel deployment automatically.

- **Modularity:** split templates into reusable components and nested templates.

- **Extensibility:** add deployment scripts when extra setup actions are needed.

### Bicep

Bicep is a declarative language for deploying Azure resources through Azure Resource Manager. Compared with JSON templates, Bicep is **generally simpler and more concise**. Its benefits include:

- **Support for current Azure resources:** Bicep tracks Azure resource types and API versions.

- **Simple syntax:** it is easier to read and write than the equivalent JSON template.

- **Repeatable deployments:** Bicep files are idempotent, so lifecycle deployments stay consistent.

- **Built-in orchestration:** Resource Manager handles dependencies and parallel deployment.

- **Modularity:** reuse logic by organizing deployments into Bicep modules.

## Summary: why and when to use each management and deployment tool

Managing and deploying Azure resources comes down to three jobs: choosing how you interact with Azure, extending that management beyond Azure, and deploying resources the same way every time. The trade-off is convenience against repeatability. Graphical tools are quick to pick up, while code-based tools take more effort up front but let you automate and repeat your work.

### Where management and deployment tools fit in the Azure ecosystem

- **Tools for interacting with Azure:** the ways you talk to your Azure environment. Pick the one that matches the task and your skills.

  - **Azure portal:** a web console with a graphical interface. Use it to explore, learn, build dashboards and make one-off changes.

  - **Azure Cloud Shell:** a browser-based shell that is already signed in. Use it for quick commands from any device with nothing to install.

  - **Azure PowerShell:** cmdlets for managing resources. Use it for scripts and automation if you already know PowerShell.

  - **Azure CLI:** Bash-style commands that do the same work as PowerShell. Use it for scripts and automation if you prefer Bash.

  - **Copilot in Azure:** an AI assistant that explains options and drafts commands. Use it to speed up operations, but always validate its suggestions first.

- **Azure Arc:** extends Azure management and governance to servers, Kubernetes clusters and data services running on-premises or in other clouds. Use it when your estate is hybrid or multicloud and you want one consistent view.

- **Azure Resource Manager:** the management layer behind every Azure request, giving consistent results, access control and tagging. You use it whenever you deploy or manage resources, and it is the foundation for deploying them as a group.

  - **Azure Resource Manager templates:** declarative JSON files that describe what to deploy. Use them for repeatable, ordered deployments across environments.

  - **Bicep:** a simpler, more concise language for the same declarative deployments. Use it when you want easier-to-read infrastructure as code.

- **Choosing between them:** use the portal and Copilot for quick, visual or guided work, PowerShell or the CLI when you want scripts you can repeat, Azure Arc when resources live outside Azure, and templates or Bicep when you need the same environment deployed consistently.

## AZ-900 Mock Exam — Management and deployment

This mock exam is for practice only. Allow 25 minutes to answer the 20 questions below. Each question is worth 1 point, and each has one best answer.

### Questions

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

**6. How should you treat recommendations from Copilot in Azure?**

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

