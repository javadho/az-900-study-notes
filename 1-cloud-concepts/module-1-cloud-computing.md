# Describe cloud computing

[← Back to Describe cloud concepts](README.md) · [Repo home](../README.md)

> **Source:** Microsoft Learn module [Describe cloud computing](https://learn.microsoft.com/en-us/training/modules/describe-cloud-compute/) · study notes with summaries, diagrams and a mock exam.

## Introduction to Microsoft Azure Fundamentals

<img src="images/module-1-cloud-computing/image1.png" width="654" alt="Diagram showing Azure at the center with six core service categories: Compute, Storage, Networking, Databases, AI and ML, and IoT." />

| **AZ-900 Domain Area**                   | **Weight** |
|------------------------------------------|------------|
| Describe cloud concepts                  | 25-30%     |
| Describe Azure architecture and services | 35-40%     |
| Describe Azure management and governance | 30-35%     |

## What is cloud computing

Computing services include common IT infrastructure such as virtual machines, storage, databases, and networking. Cloud services also expand the traditional IT offerings to include things like Internet of Things (IoT), machine learning (ML), and artificial intelligence (AI).

## Describe the shared responsibility model

Workload responsibilities vary depending on whether the workload is hosted on software as a service (SaaS), platform as a service (PaaS), infrastructure as a service (IaaS), or in an on-premises datacenter:

- **IaaS** (infrastructure as a service): You manage virtual machines, operating systems, and applications. Examples include **Azure Virtual Machines**, **Azure Disk Storage**, and virtual networks. And it places the most responsibility on the consumer, with the cloud provider being responsible for the basics of physical security, power, and connectivity. 

- **PaaS** (platform as a service): You deploy applications without managing VMs or operating systems. Examples include **Azure App Service**, **Azure Functions**, **Azure SQL Database**, and **Azure Storage**. It is being a middle ground between IaaS and SaaS, rests somewhere in the middle and evenly distributes responsibility between the cloud provider and the consumer.

- **SaaS** (software as a service): You use ready-made applications. Examples include Microsoft 365, Dynamics 365, and other cloud applications. And it places most of the responsibility with the cloud provider.

<img src="images/module-1-cloud-computing/image2.png" width="672" alt="Diagram showing how responsibility shifts from customer to cloud provider across On-Premises, IaaS, PaaS, and SaaS service models." />

### What always stays with you

When using a cloud provider, you’ll always be responsible for:

- The information and data stored in the cloud

- Devices that are allowed to connect to your cloud (cell phones, computers, and so on)

- The accounts and identities of the people, services, and devices within your environment

### What the provider always owns

The cloud provider is always responsible for:

- The physical datacenter

- The physical network

- The physical hosts

- Infrastructure

### What depends on the service type

Your service model will determine responsibility for things like:

- Operating systems

- Network controls

- Applications

- Identity and access

For example**, identity and access** is **shared** in PaaS and SaaS—**you manage your own users, roles, and policies, while the provider runs the authentication platform** (such as **Microsoft Entra ID**). Infrastructure, on the other hand, shifts entirely to the provider as soon as you move off-premises to IaaS.

## Define cloud models

The cloud models define the deployment type of cloud resources. The three main cloud models are: private, public, and hybrid.

<img src="images/module-1-cloud-computing/image3.png" width="672" alt="Diagram showing four cloud deployment models with key characteristics for each." />

### Private cloud

A private cloud is a cloud environment used by a single entity. It evolved naturally from the traditional datacenter model, delivering IT services over the internet while keeping resources dedicated to one organization. Private cloud provides much greater control for your IT team. However, it also comes with greater cost and fewer of the benefits of a public cloud deployment. A private cloud may be hosted from your on-site datacenter, or in a dedicated datacenter offsite, potentially even by a third party.

### Public cloud

A public cloud is built, controlled, and maintained by a third-party cloud provider. With a public cloud, anyone that wants to purchase cloud services can access and use resources. The general public availability is a key difference between public and private clouds.

### Hybrid cloud

A hybrid cloud is a computing environment that uses **both public and private clouds** in an inter-connected environment. A hybrid cloud environment can be used to allow a private cloud to surge for increased, temporary demand by deploying public cloud resources. Hybrid cloud can be used to provide an extra layer of security. For example, users can flexibly choose which services to keep in public cloud and which to deploy to their private cloud infrastructure.

| **Public cloud**                                            | **Private cloud**                                        | **Hybrid cloud**                                        |
|-------------------------------------------------------------|----------------------------------------------------------|---------------------------------------------------------|
| No capital expenditures to scale up                         | You have complete control over resources and security    | Provides the most flexibility                           |
| Applications can be quickly provisioned and deprovisioned   | Data isn't collocated with other tenants' data           | You determine where to run your applications            |
| You pay only for what you use                               | Hardware must be purchased for startup and maintenance   | You control security, compliance, or legal requirements |
| You don't have complete control over resources and security | You are responsible for hardware maintenance and updates |                                                         |

### Multicloud

A fourth, and increasingly likely scenario is a multicloud scenario. In a multicloud scenario, you use **multiple public cloud** providers. Maybe you use different features from different cloud providers. Or maybe you started your cloud journey with one provider and are in the process of migrating to a different provider. Regardless, in a multicloud environment you deal with two (or more) public cloud providers and manage resources and security in both environments.

### Azure Arc

**Azure Arc** is a set of technologies that helps **manage your cloud environment**. **Azure Arc** can help manage your cloud environment whether it's a **public cloud** solely on Azure, a **private cloud** in your datacenter, a **hybrid configuration**, or even a **multicloud environment** running on multiple cloud providers at once.

### Azure VMware Solution

What if you're already established with VMware in a private cloud environment but want to **migrate to a public or hybrid cloud**? **Azure VMware Solution** lets you run your VMware workloads in Azure with seamless integration and scalability.

## Describe the consumption-based model

In traditional IT budgeting, you may hear the terms capital expenditure (CapEx) and operational expenditure (OpEx). **CapEx** refers to up-front spending on physical infrastructure like servers, network hardware, and datacenter space. **OpEx** refers to ongoing spending on services over time. Because you pay for cloud services as you consume them, **cloud computing is classified as an operational expense**.

The consumption-based model offers several key benefits:

- No upfront costs for hardware or datacenter infrastructure.

- No need to purchase and manage capacity that may go underutilized.

- The ability to add resources when demand increases.

- The ability to release resources when demand decreases.
