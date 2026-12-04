# Describe Azure compute services

[← Back to Describe Azure architecture and services](README.md) · [Repo home](../README.md)

> **Source:** Microsoft Learn module [Describe Azure compute services](https://learn.microsoft.com/en-us/training/modules/describe-azure-compute-networking-services/) · study notes with summaries, diagrams and a mock exam.

This module introduces you to Azure compute services and related innovation options. You learn about core compute choices such as virtual machines, containers, and Azure Functions. You also review application hosting options with Azure App Service and fundamentals of Azure AI, machine learning, and IoT/Edge services.

## Describe Azure virtual machines

Azure Virtual Machines (VMs) run virtualized servers in Azure as infrastructure as a service (IaaS). You control the operating system (OS) and installed software, so VMs suit workloads that need:

- Total control over the OS.

- The ability to run custom software.

- Custom hosting configurations.

VMs remove the need to buy and maintain physical hardware, but you still manage patching, updates, and configuration inside the VM. You can deploy them quickly from prebuilt images, which are templates that already include an OS and tools such as web hosting components.

### Examples of when to use VMs

- **Testing and development:** Create different OS and app configurations quickly, then remove the VM when testing ends.

- **Cloud application hosting:** Run applications in Azure and scale capacity up or down as demand changes.

- **Datacenter extension:** Extend an on-premises network into Azure and host workloads in a connected virtual network.

- **Disaster recovery:** Keep failover capacity in Azure to run critical workloads if your primary site is unavailable.

- **Lift and shift migration:** Move existing server workloads with minimal application redesign.

### VM resources and sizing

When you provision a VM, you choose:

- **Size:** Purpose, number of processor cores, and amount of RAM.

- **Storage disks:** Hard disk drives, solid-state drives, and so on.

- **Networking:** Virtual network, public IP address, and port configuration.

#### VM size families

Azure groups VM sizes into families so you can choose based on workload needs.

| **Family** | **Typical focus**         | **Example use**                               |
|------------|---------------------------|-----------------------------------------------|
| B-series   | Burstable, cost-efficient | Dev/test workloads with occasional CPU spikes |
| D-series   | General purpose           | Web servers, small-to-medium app servers      |
| E-series   | Memory optimized          | In-memory databases, analytics workloads      |
| F-series   | Compute optimized         | CPU-intensive application tiers               |
| M-series   | Large memory footprint    | Large enterprise databases                    |
| L-series   | Storage optimized         | High-throughput storage and data processing   |
| N-series   | GPU enabled               | AI training and inference, graphics workloads |

#### VM options

<img src="images/module-2-compute-services/image10.png" width="672" alt="Key VM sizing dimensions: vCPU, RAM, Disk, Network, Premium SSD support, and hardware generation." />

Within a size, you can adjust:

- **vCPU count:** Compute capacity for concurrent and CPU-bound workloads.

- **RAM:** How much working data the VM can keep in memory.

- **Disk configuration:** Storage capacity, IOPS, and throughput.

- **Network throughput:** Data transfer performance in and out of the VM.

- **Premium SSD support:** Whether the size supports premium managed disks.

- **Hardware generation:** The platform generation, which can affect baseline performance.

#### Reading a VM name

A VM name shows its **family**, **vCPU** **count**, **features**, and **hardware generation**. For example, Standard_D2s_v5 breaks down as:

- **D:** The VM family (general purpose).

- **2:** The number of vCPUs.

- **s:** Supports Premium SSD storage.

- **v5:** The hardware generation for that family.

Start by selecting a family that matches workload behaviour, then choose the size that meets performance needs and scale as demand grows.

### Scale and resiliency options for VMs

You can run single VMs for testing, development, or minor tasks. To get high availability, scalability, and redundancy, group VMs using scale sets and availability sets.

#### Virtual machine scale sets

Scale sets create and manage groups of identical, load-balanced VMs. Without them, you must manually keep configuration consistent, monitor utilization, and adjust instance counts. Scale sets centralize configuration, scale out or in automatically based on demand or schedules, and integrate with load balancing to distribute traffic efficiently.

#### Virtual machine availability sets

Availability sets improve VM resiliency inside a region by reducing the chance that one maintenance event or hardware failure affects all your VMs. They group VMs by:

- **Update domain:** VMs that can be rebooted together during planned maintenance.

- **Fault domain:** VMs that share a potential power or network failure point.

**Note:** In regions that support availability zones, zone-based designs are often preferred because they provide broader failure isolation. Availability sets add no cost; you pay only for the VM instances.

## Describe Azure Virtual Desktop

Azure Virtual Desktop is a desktop and application virtualization service. Users securely access Windows desktops and apps from many device types and locations, while the desktops and apps stay in the cloud instead of on local devices.

### When to use Azure Virtual Desktop

<img src="images/module-2-compute-services/image11.png" width="345" alt="Diagram showing users connecting through Microsoft Entra ID to a host pool." />Use Azure Virtual Desktop when a team needs centralized desktop and app access across distributed users, contractors, or hybrid workers. For example, a support team can use standardized cloud-hosted desktops, so every shift has the same tools, access policies, and security controls.

For a full desktop experience for many users with centralized management, it is often easier to operate than building separate VM-based desktop environments for each user group.

**Key points**

- Centralizes desktop and app delivery in Azure and integrates with Microsoft Entra ID for identity and access control.

- Reduces data exposure on local devices because apps and data can remain in Azure-hosted sessions.

- Supports single-session and multi-session Windows experiences, depending on user and workload needs.

## Describe Azure containers

Virtual machines reduce costs compared with physical hardware, but each VM is still limited to a single operating system. If you want to run multiple instances of an application on a single host, containers are an excellent choice.

### What are containers?

Containers are a virtualization environment. You can run multiple containers on a single physical or virtual host, and unlike with VMs, you don't manage an operating system for each container. Containers are lightweight and designed to be created, scaled out, and stopped dynamically, so you can respond to changes in demand and restart quickly after a crash or hardware interruption.

**Note:** Docker is one of the most popular container engines, and Azure supports it.

### Virtual machines compared with containers

| **Aspect**           | **Virtual machines**                                   | **Containers**                                                                |
|----------------------|--------------------------------------------------------|-------------------------------------------------------------------------------|
| Operating system     | Each VM runs its own OS that you connect to and manage | You don't manage an OS for each container                                     |
| Weight and agility   | Deployed as demand increases                           | Lighter-weight and more agile                                                 |
| Responding to change | Add VMs as demand grows                                | Created, scaled out, and stopped dynamically; restart quickly after a failure |

### Container options in Azure

- Azure Container Instances**:** The fastest and simplest way to run a container in Azure, without managing VMs or adopting extra services. A platform as a service (PaaS) offering: you upload your containers and the service runs them.

- <img src="images/module-2-compute-services/image12.png" width="312" alt="Diagram showing Azure containers arranged from faster start on the left to deeper orchestration on the right." />Azure Container Apps**:** Similar to Container Instances, with no container management overhead. Also PaaS, with **built-in load balancing and scaling** so your design can adapt to changing demand.

- Azure Kubernetes Service (AKS)**:** A container orchestration service that manages the lifecycle of containers. It simplifies management of a fleet of containers.

Azure Container Instances compared with Azure Container Apps:

| **Feature**        | **Azure Container Instances (ACI)**                              | **Azure Container Apps (ACA)**                                  |
|--------------------|------------------------------------------------------------------|-----------------------------------------------------------------|
| **Service model**  | PaaS; runs containers without managing VMs                       | PaaS; serverless containers, no cluster management              |
| **Best for**       | Simple, short-lived or burst workloads (batch jobs, quick tests) | Microservices, web apps, and APIs                               |
| **Scaling**        | Little or no built-in scaling                                    | Built-in automatic scaling, including scale to zero             |
| **Load balancing** | Not built in                                                     | Built in                                                        |
| **Complexity**     | Fastest and simplest way to run a container                      | More app-level features, still no container management overhead |

### Use containers in your solutions

Containers are often used to build solutions with a microservice architecture, which breaks a solution into smaller, independent pieces. For example, you might split a website into one container for the front end, another for the back end, and a third for storage.

Each part can then be maintained, scaled, or updated independently. If the back end reaches capacity while the front end and storage aren't stressed, you can scale only the back end. You can also change the storage service or modify the front end without affecting other components.

## Describe Azure Functions

<img src="images/module-2-compute-services/image13.png" width="346" alt="Diagram showing event triggers activating the function runtime, which routes results to outputs like APIs, storage, and events." />

Azure Functions is an event-driven, serverless compute option that doesn't require you to maintain VMs or containers. Apps built on VMs or containers need those resources running to work; with Functions, an event wakes the function, so no resources stay provisioned when there are no events.

### Benefits of Azure Functions

Functions are ideal when you care only about the code running your service, not the underlying platform or infrastructure. They suit work that responds to a trigger and completes within seconds or less. Common triggers include:

- An event, often a REST request.

- A timer.

- A message from another Azure service.

Key benefits:

- **Automatic scaling:** Functions scale with demand, so they may be a good choice when demand is variable.

- **Pay for what you use:** Azure runs your code when it's triggered and deallocates resources when the function finishes. You're charged only for the CPU time used while the function runs.

### Stateless and stateful functions

- **Stateless (default):** The function behaves as if it restarts every time it responds to an event.

- **Stateful (**Durable Functions**):** The runtime passes a context through the function to track prior activity.

**Note:** Functions are also a general compute platform for running any type of code. If your app's needs change, you can deploy the project in an environment that isn't serverless to manage scaling, run on virtual networks, or isolate the functions completely.

## Describe AI, machine learning, and IoT/Edge services in Azure

Azure includes service categories that help you build intelligent and connected solutions without starting from scratch.

### Azure AI services

Azure AI services provide prebuilt capabilities for common AI scenarios, such as language, speech, vision, and document processing. You add intelligent features through APIs instead of training your own model first.

Azure OpenAI Service supports generative AI scenarios, such as chat and content generation, with built-in security and governance controls.

### Agentic AI patterns

Agentic applications combine an AI model with instructions, context, and tool use to complete multistep goals. In Azure, you usually build them by combining Azure AI services and Azure OpenAI Service with your own application logic.

**Note:** Treat agentic AI as an application pattern built from Azure AI capabilities, not as a separate compute service category.

### Azure Machine Learning

Use Azure Machine Learning to build, train, and manage custom machine learning models. It fits scenarios that require model development, experimentation, and lifecycle management.

### IoT and Edge services

Azure IoT services help you connect, monitor, and manage devices:

- Azure IoT Hub**:** Secure, bi-directional communication between cloud services and IoT devices.

- Azure IoT Central**:** A simplified software as a service (SaaS) IoT platform for solution builders.

- Azure IoT Edge**:** Extends cloud capabilities to edge devices so some workloads run closer to where data is generated.

A common flow starts with devices sending telemetry through **IoT Hub**. Cloud analytics then generate insights and model updates, which the **IoT Edge** runtime applies near the devices. **IoT Central** can simplify management of these connected-device scenarios.

<img src="images/module-2-compute-services/image14.png" width="445" alt="Diagram showing devices sending telemetry through IoT Hub to cloud analytics and IoT Edge runtime for local processing." />

### Choosing the right option

<img src="images/module-2-compute-services/image15.png" width="374" alt="Decision triad: AI services, Azure ML, and IoT services." />

| **If you need…**                                      | **Use**                |
|-------------------------------------------------------|------------------------|
| Prebuilt AI features exposed through APIs             | Azure AI services      |
| Custom model development and management               | Azure Machine Learning |
| A solution centred on connected devices and telemetry | Azure IoT services     |

## Describe application hosting options

VMs and containers are both excellent hosting solutions. VMs give you maximum control of the hosting environment and may be the most familiar method if you're new to the cloud. Containers let you isolate and individually manage different aspects of the hosting solution. Azure App Service is another option.

<img src="images/module-2-compute-services/image16.png" width="672" alt="Diagram showing hosting spectrum from VMs with more control, to containers, to App Service with less operational effort." />

| **Hosting option** | **Level of control**                  | **Operational effort** |
|--------------------|---------------------------------------|------------------------|
| Virtual machines   | Most control                          | More effort            |
| Containers         | Isolate and manage parts individually | Moderate effort        |
| Azure App Service  | Less control                          | Less effort            |

### Azure App Service

App Service is an HTTP-based service for building and hosting web apps, background jobs, mobile back ends, and RESTful APIs in the programming language of your choice, without managing infrastructure. It offers automatic scaling and high availability, supports Windows and Linux, and supports automated deployments from GitHub, Azure DevOps, or any Git repo for continuous deployment.

Supported languages and frameworks include .NET, .NET Core, Java, PHP, Python, and Node.js.

#### Types of apps in App Service

App Service hosts most common app styles on the same infrastructure, and they all share its benefits:

- **Web apps:** Host apps built with ASP.NET, ASP.NET Core, Java, Ruby, Node.js, PHP, or Python on Windows or Linux.

- **API apps:** Build REST-based web APIs in your choice of language and framework, with full Swagger support. You can publish them in Azure Marketplace and consume them from any HTTP- or HTTPS-based client.

- WebJobs**:** Run a program (.exe, Java, PHP, Python, or Node.js) or script (.cmd, .bat, PowerShell, or Bash) in the same context as a web, API, or mobile app, on a schedule or by a trigger. Often used for background tasks.

- **Mobile apps:** Quickly build a back end for iOS and Android apps, with SDK support for native iOS and Android, Xamarin, and React Native. With just a few actions in the Azure portal, you can store app data in a cloud-based SQL database, authenticate customers against common social providers, send push notifications, and run custom back-end logic in C# or Node.js.

App Service handles most infrastructure decisions for web-accessible apps:

- Deployment and management are integrated into the platform.

- Endpoints can be secured.

- Sites can be scaled quickly to handle high traffic loads.

- Built-in load balancing and traffic manager provide high availability.

## Summary: why and when to use each compute service

Azure compute services give you the computing power to run apps. The options trade control against effort: the more control you want, the more you manage yourself.

### Where compute fits in the Azure ecosystem

- **Azure Virtual Machines (VMs):** Virtual servers where you control the operating system and software. Use them for testing and development, hosting apps, extending your on-premises network, disaster recovery, and lift-and-shift migrations. Pick a VM family to match the workload (B, D, E, F, M, L or N series), then a size. Scale sets add or remove identical VMs automatically, and availability sets keep one failure from taking down all your VMs.

- **Azure Virtual Desktop:** Windows desktops and apps that run in the cloud and are reached from any device. Use it for remote, contractor or hybrid teams that need the same tools and controls, with data kept off local devices.

- **Containers:** Lightweight packages that run an app without a separate OS for each one. They start and scale quickly and suit microservices, where each part is updated and scaled on its own.

  - **Azure Container Instances (ACI):** The simplest way to run a container with no VMs to manage. Use it for short-lived or burst jobs and quick tests.

  - **Azure Container Apps (ACA):** Serverless containers with built-in load balancing and automatic scaling, including scale to zero. Use it for microservices, web apps and APIs.

  - **Azure Kubernetes Service (AKS):** Manages the lifecycle of a whole fleet of containers. Use it when you have many containers to coordinate.

- **Azure Functions:** Serverless code that runs only when an event triggers it, such as a web request, a timer or a message. You pay only for the CPU time used. Use it for short tasks that finish in seconds. Durable Functions add state when a workflow needs to remember earlier steps.

- **Azure AI services and Azure OpenAI Service:** Prebuilt AI for language, speech, vision and documents, plus generative AI such as chat. Use them to add intelligent features through APIs without training your own model. Agentic AI is an application pattern built from these services, not a separate compute service.

- **Azure Machine Learning:** Use it to build, train and manage your own custom machine learning models.

- **Azure IoT Hub, IoT Central and IoT Edge:** IoT Hub gives secure two-way communication with devices. IoT Central is a simpler, ready-made IoT platform. IoT Edge runs workloads on devices close to where data is produced. Use them for solutions built around connected devices and telemetry.

- **Azure App Service:** A managed platform for web apps, APIs, background jobs (WebJobs) and mobile back ends. Azure handles the infrastructure and provides scaling, load balancing, high availability and continuous deployment. Use it when you want to host a web-style app with the least effort.

- **Choosing between them:** VMs give the most control and need the most effort. Containers sit in the middle. App Service gives less control and needs less effort. Functions need the least infrastructure of all, because you only supply the code.

## AZ-900 Mock Exam — Azure Compute Services

Practice exam based on the compute services topics in this document only; it is not a complete AZ-900 exam. Choose the single best answer for each question. Suggested time: 25 minutes. Score: 1 point per question.

### Questions

**1. What type of service is Azure Virtual Machines?**

> A\) Software as a service (SaaS), where Microsoft manages the application
>
> B\) Infrastructure as a service (IaaS), where you control the OS and installed software
>
> C\) Serverless compute that runs only in response to events
>
> D\) A container orchestration service

**2. A company wants to move an existing server workload to Azure with minimal application redesign. Which VM use case is this?**

> A\) Disaster recovery
>
> B\) Datacenter extension
>
> C\) Lift and shift migration
>
> D\) Testing and development

**3. When you provision a VM, which resources do you choose?**

> A\) Size, storage disks, and networking
>
> B\) Trigger, runtime, and output
>
> C\) Host pool, session type, and profile
>
> D\) Region pair, tenant, and management group

**4. Which VM family is GPU enabled and suited to AI training and inference?**

> A\) B-series
>
> B\) E-series
>
> C\) L-series
>
> D\) N-series

**5. In the VM size name Standard_D2s_v5, what does “v5” indicate?**

> A\) The VM supports five virtual networks
>
> B\) The hardware generation for that family
>
> C\) The VM has five vCPUs
>
> D\) The VM supports Premium SSD storage

6.** Which feature creates and manages a group of identical, load-balanced VMs that can scale out or in automatically?**

> A\) Availability sets
>
> B\) Resource groups
>
> C\) Virtual machine scale sets
>
> D\) Management groups

**7. Availability sets group VMs by which two domains?**

> A\) Update domain and fault domain
>
> B\) Billing domain and access domain
>
> C\) Region domain and zone domain
>
> D\) Identity domain and network domain

8.** Which Azure service delivers Windows desktops and apps from the cloud to users on many device types?**

> A\) Azure Functions
>
> B\) Azure App Service
>
> C\) Azure Container Apps
>
> D\) Azure Virtual Desktop

**9. How do containers differ from virtual machines?**

> A\) Each container runs its own OS that you connect to and manage
>
> B\) You don’t manage an operating system for each container, and containers are lightweight
>
> C\) Containers can run only on physical hosts
>
> D\) Containers are slower to create and stop than VMs

**10. Which service is the fastest and simplest way to run a container in Azure without managing VMs or adopting extra services?**

> A\) Azure Container Instances
>
> B\) Azure Kubernetes Service (AKS)
>
> C\) Azure Virtual Machines
>
> D\) Azure Functions

**11. Which PaaS container offering includes built-in load balancing and scaling?**

> A\) Azure Virtual Desktop
>
> B\) Azure IoT Hub
>
> C\) Azure Container Apps
>
> D\) Azure OpenAI Service

**12. Which service manages the lifecycle of a fleet of containers?**

> A\) Azure Container Instances
>
> B\) Azure Functions
>
> C\) Azure App Service
>
> D\) Azure Kubernetes Service (AKS)

**13. Why are containers often used in a microservice architecture?**

> A\) Each independent piece, such as the front end or back end, can be maintained, scaled, or updated separately
>
> B\) All pieces must be scaled together as one unit
>
> C\) One container must host the front end, back end, and storage
>
> D\) It removes the need to design the solution in smaller parts

**14. How does Azure charge for Azure Functions?**

> A\) A fixed monthly fee regardless of use
>
> B\) Only for the CPU time used while the function runs
>
> C\) Per VM kept provisioned for the function
>
> D\) Per container instance kept running continuously

**15. What are stateful functions called in Azure Functions?**

> A\) Event Functions
>
> B\) Trigger Functions
>
> C\) Durable Functions
>
> D\) Serverless Functions

16.** A team wants prebuilt speech, vision, and language capabilities through APIs without training its own model. Which service fits?**

> A\) Azure Machine Learning
>
> B\) Azure IoT Hub
>
> C\) Azure IoT Central
>
> D\) Azure AI services

17.** Which service should you use to build, train, and manage custom machine learning models?**

> A\) Azure AI services
>
> B\) Azure Machine Learning
>
> C\) Azure IoT Edge
>
> D\) Azure App Service

**18. Which service extends cloud capabilities to edge devices so some workloads run closer to where data is generated?**

> A\) Azure IoT Edge
>
> B\) Azure IoT Hub
>
> C\) Azure IoT Central
>
> D\) Azure Virtual Desktop

19.** Which service hosts web apps, API apps, WebJobs, and mobile apps on one platform without you managing infrastructure?**

> A\) Azure Virtual Machines
>
> B\) Azure Kubernetes Service (AKS)
>
> C\) Azure App Service
>
> D\) Azure Virtual Desktop

20.** Which App Service feature runs a program or script in the same context as a web app, on a schedule or by a trigger?**

> A\) Web apps
>
> B\) API apps
>
> C\) Mobile apps
>
> D\) WebJobs

### Answer key

<details>
<summary><b>Show answers and explanations</b></summary>


1\. B — Azure VMs are IaaS: you control the operating system and installed software and remain responsible for patching and configuration inside the VM.

2\. C — Lift and shift moves existing server workloads to Azure VMs with minimal application redesign.

3\. A — You choose the VM size (cores and RAM), storage disks, and networking (virtual network, public IP address, and ports).

4\. D — N-series sizes are GPU enabled; B is burstable, E is memory optimized, and L is storage optimized.

5\. B — v5 is the hardware generation; D is the family, 2 is the vCPU count, and s means Premium SSD support.

6\. C — Scale sets centralize configuration, scale based on demand or schedules, and integrate with load balancing.

7\. A — Update domains can be rebooted together during planned maintenance; fault domains share a potential power or network failure point.

8\. D — Azure Virtual Desktop is a desktop and application virtualization service that integrates with Microsoft Entra ID.

9\. B — Containers are lightweight and designed to be created, scaled out, and stopped dynamically without managing an OS per container.

10\. A — Azure Container Instances is a PaaS offering: you upload your containers and the service runs them.

11\. C — Azure Container Apps removes container management overhead and adds built-in load balancing and scaling.

12\. D — AKS is a container orchestration service that simplifies managing a fleet of containers.

13\. A — Microservices split a solution into independent pieces, so you can scale only the part under load without affecting the others.

14\. B — Functions run when triggered and deallocate resources when finished, so you pay only for CPU time while they run.

15\. C — Stateless is the default; stateful functions (Durable Functions) have the runtime pass a context to track prior activity.

16\. D — Azure AI services expose prebuilt capabilities through APIs; Azure Machine Learning is for custom models.

17\. B — Azure Machine Learning supports model development, experimentation, and lifecycle management.

18\. A — IoT Edge runs workloads near devices; IoT Hub handles bi-directional communication and IoT Central is a SaaS IoT platform.

19\. C — App Service is an HTTP-based hosting service for web apps, API apps, WebJobs, and mobile apps.

20\. D — WebJobs run programs or scripts alongside an app and are often used for background tasks.

</details>

