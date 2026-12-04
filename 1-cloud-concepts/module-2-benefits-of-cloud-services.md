# Describe the benefits of using cloud services

[← Back to Describe cloud concepts](README.md) · [Repo home](../README.md)

> **Source:** Microsoft Learn module [Describe the benefits of using cloud services](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/) · study notes with summaries, diagrams and a mock exam.

## Describe the benefits of high availability and scalability in the cloud

<img src="images/module-2-benefits-of-cloud-services/image4.png" width="250" alt="Diagram showing high availability with a 99.99% uptime gauge and SLA tier badges showing allowed downtime per year." />When building or deploying a cloud application, two of the biggest considerations are **uptime** (or availability) and the **ability to handle demand** (or scale).

### High availability

High availability focuses on ensuring maximum availability, regardless of disruptions or events that may occur. Azure is a highly available cloud environment with uptime guarantees depending on the service. These guarantees are part of the service-level agreements (SLAs) ([Video](https://learn.microsoft.com/en-us/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud)).

### Scalability

<img src="images/module-2-benefits-of-cloud-services/image5.png" width="257" alt="Diagram showing vertical scaling by adding CPU and RAM to a VM, and horizontal scaling by adding more VM instances, with a demand curve chart." />If you suddenly experience peak traffic and your systems are overwhelmed, the ability to scale means you can add more resources to better handle the increased demand. On the other hand, if demand drops off, you can reduce your resources and thereby reduce your costs.

Scaling generally comes in two varieties: **vertical and horizontal.** Vertical scaling is focused on increasing or decreasing the capabilities of resources. Horizontal scaling is adding or subtracting the number of resources.

#### Vertical scaling

With vertical scaling, if you were developing an app and you needed more processing power, you could vertically scale up to add more CPUs or RAM to the virtual machine. Conversely, if you realized you had over-specified the needs, you could vertically scale down by lowering the CPU or RAM specifications.

#### Horizontal scaling

With horizontal scaling, if you suddenly experienced a steep jump in demand, your deployed resources could be scaled out (either automatically or manually). For example, you could add additional virtual machines or containers. In the same manner, if there was a significant drop in demand, deployed resources could be scaled in (either automatically or manually).

## Describe the benefits of reliability and predictability in the cloud

### Reliability

Reliability is the ability of a system to **recover from failures and continue to function**. It's also one of the pillars of the **Microsoft Azure Well-Architected Framework**. With a decentralized design, the cloud enables you to have resources deployed in regions around the world.

<img src="images/module-2-benefits-of-cloud-services/image6.png" width="390" alt="Diagram showing reliability through multi-region failover with decentralized design across regions." />

### Predictability

Predictability can be focused on **performance predictability or cost predictability**. Both performance and cost predictability are heavily influenced by the **Microsoft Azure Well-Architected Framework**.

<img src="images/module-2-benefits-of-cloud-services/image7.png" width="450" alt="Diagram showing predictability with performance and cost cards listing autoscaling, load balancing, real-time tracking, and pricing tools." />

#### Performance

Performance predictability focuses on predicting the resources needed to deliver a positive experience for your customers. **Autoscaling, load balancing, and high availability** are just some of the cloud concepts that support performance predictability. If you suddenly need more resources, autoscaling can deploy additional resources to meet the demand, and then scale back when the demand drops. Or **if the traffic is heavily focused on one area, load balancing will help redirect some of the overload to less stressed areas.**

#### Cost

Cost predictability is focused on predicting or forecasting the cost of the cloud spend. With the cloud, you can track your resource use in real time, monitor resources to ensure that you’re using them in the most efficient way, and apply data analytics to find patterns and trends that help better plan resource deployments. You can even use tools like the **Azure Pricing Calculator** to get an estimate of potential cloud spend.

## Describe the benefits of security and governance in the cloud

Whether you're deploying infrastructure as a service or software as a service, cloud features support governance and compliance.

<img src="images/module-2-benefits-of-cloud-services/image8.png" width="591" alt="Diagram showing layered cloud security and governance with governance templates, compliance auditing, and built-in security protections." />

- **Governance:** Tools such as templates help ensure that deployed resources meet your technical **standards and regulatory** requirements. As standards change, you can update resources at scale.

- **Compliance:** Cloud-based **auditing** helps flag resources that are out of compliance with your baseline and provides mitigation strategies. Depending on your operating model, software patches and updates may also be applied automatically, which helps with both governance and security.

- **Security:** On the security side, you can find a cloud solution that matches your security needs. If you want maximum control of security, infrastructure as a service provides you with physical resources but lets you manage the operating systems and installed software, including patches and maintenance. If you want patches and maintenance taken care of automatically, platform as a service or software as a service deployments may be the best cloud strategies for you.

Cloud providers are typically well suited to handle things like distributed denial of service (DDoS) attacks, making your network more robust and secure.

## Describe the benefits of manageability in the cloud

A **major benefit** of cloud computing is the manageability options. There are two types of manageability for cloud computing, and both are excellent benefits.

### Management **of** the cloud

<img src="images/module-2-benefits-of-cloud-services/image9.png" width="312" alt="Diagram showing management of the cloud with four cards: auto-scale, templates, health monitor, and alerts." />

Management of the cloud speaks to managing your cloud resources. In the cloud, you can:

- **Automatically scale** resource deployment based on need.

- Deploy resources based on a **preconfigured template**, removing the need for manual configuration.

- **Monitor the health** of resources and automatically replace failing resources.

- Receive **automatic alerts** based on configured metrics, so you're aware of performance in real time.

### Management **in** the cloud

<img src="images/module-2-benefits-of-cloud-services/image10.png" width="294" alt="Diagram showing management in the cloud with four cards: web portal, CLI, APIs, and PowerShell." />

Management in the cloud speaks to how you're able to manage your cloud environment and resources. You can manage these:

- Through a **web portal**.

- Using a **command line interface**.

- Using **APIs**.

- Using **PowerShell**.

For example, an operations team can deploy resources from templates, monitor health in the portal, and automate recurring tasks with CLI or PowerShell scripts. This **combination** reduces manual effort and helps maintain consistent configurations.

## Describe sustainability considerations in the cloud

<img src="images/module-2-benefits-of-cloud-services/image11.png" width="386" alt="Diagram showing the sustainability optimization cycle: right-size, automate, optimize, and monitor." />

Cloud computing can support sustainability goals when teams actively optimize how resources are deployed and used.

Cloud providers operate at large scale, which can improve resource utilization compared to many isolated on-premises environments. In Azure, you can also reduce waste by matching deployed resources to actual demand.

### Sustainability-aligned cloud practices

Examples of practices that support sustainability and cost efficiency include:

- **Scaling resources down** when demand decreases

- Turning off or deallocating resources that are not in use

- Choosing **efficient services** and configurations to reduce overprovisioning

- Using **governance and monitoring** to track usage trends and optimize deployments over time

For example, a development environment that runs only during business hours can be automatically shut down overnight and on weekends. This practice reduces unnecessary consumption while still meeting team needs.

At a fundamentals level, sustainability in the cloud is closely tied to good operational habits: **right-size, automate, monitor, and continuously optimize**.
