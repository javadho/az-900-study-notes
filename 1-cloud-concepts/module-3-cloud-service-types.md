# Describe cloud service types

[← Back to Describe cloud concepts](README.md) · [Repo home](../README.md)

> **Source:** Microsoft Learn module [Describe cloud service types](https://learn.microsoft.com/en-us/training/modules/describe-cloud-service-types/) · study notes with summaries, diagrams and a mock exam.

<img src="images/module-3-cloud-service-types/image12.png" width="672" alt="Diagram comparing IaaS, PaaS, and SaaS responsibility stacks showing which layers are managed by the customer versus the cloud provider." />

## Describe Infrastructure as a Service

Infrastructure as a service (IaaS) is the most flexible category of cloud services. It provides the maximum amount of control for your cloud resources. In an **IaaS** model, the **cloud provider** is responsible for **maintaining the hardware, network connectivity to the internet, and physical security**. You're responsible for everything else, including:

- Operating system **installation, configuration, and maintenance**

- Network **configuration**

- Database and storage **configuration**

### Responsibility focus in IaaS

In IaaS, the cloud provider is responsible for the physical infrastructure and internet connectivity. You manage most of the workload stack, including operating systems, patching, configuration, and many security controls. This model gives you maximum flexibility and the largest operational responsibility.

<img src="images/module-3-cloud-service-types/image13.png" width="672" alt="Diagram showing IaaS responsibility split with customer managing OS through applications and provider managing physical infrastructure, plus common scenarios." />

### Scenarios

- **Lift-and-shift migration**: You set up cloud resources similar to your on-premises datacenter, and then move your workloads to the IaaS infrastructure.

- **Testing and development**: You need to rapidly replicate established configurations for development and test environments. You can start up or shut down different environments rapidly with an IaaS structure while maintaining complete control.

## Describe Platform as a Service

Platform as a service (PaaS) is a middle ground between renting space in a datacenter (infrastructure as a service) and paying for a complete and deployed solution (software as a service). In a PaaS environment, the **cloud provider** maintains the **physical infrastructure, physical security, and connection to the internet**. They also maintain the **operating systems, middleware, development tools, and analytics services** that make up a cloud solution. In a PaaS scenario, you don't have to worry about the licensing or patching for operating systems and databases.

PaaS is well suited to provide a complete development environment without the headache of maintaining all the development infrastructure.

### Responsibility focus in PaaS

In PaaS, the cloud provider manages the physical infrastructure and platform components such as operating systems, middleware, and managed runtimes. You focus on your application code, data, and access controls. Depending on service configuration, some networking and application security settings are shared.

<img src="images/module-3-cloud-service-types/image14.png" width="672" alt="Diagram showing PaaS responsibility split with customer managing applications and data and provider managing the platform and infrastructure, plus common scenarios." />

### Scenarios

Common scenarios where PaaS might make sense include:

- **Development framework**: PaaS provides a framework that developers can build upon to develop or customize cloud-based applications. Developers can create applications using built-in software components. Cloud features such as scalability, high availability, and multitenant capability are included, reducing the amount of coding that developers must do.

- **Analytics or business intelligence**: Tools provided as a service with PaaS allow teams to analyze and mine their data, find insights and patterns, and predict outcomes to improve planning and operational decisions.

## Describe Software as a Service

Software as a service (SaaS) is the most complete cloud service model from a product perspective. With SaaS, you're essentially renting or using a fully developed application. Email, financial software, messaging applications, and connectivity software are all common examples of a SaaS implementation.

While the SaaS model may be the least flexible, it's also the easiest to get up and running. It requires the least amount of technical knowledge or expertise to fully employ.

### Responsibility focus in SaaS

In SaaS, the cloud provider manages almost all of the application stack, including infrastructure, platform, and application maintenance. You primarily **manage your data, identity and access settings, and device access posture**. SaaS has the lowest operational overhead for customers.

<img src="images/module-3-cloud-service-types/image15.png" width="672" alt="Diagram showing SaaS responsibility split with customer managing data and access and provider managing everything else, plus common scenarios." />

For example, a team using a SaaS collaboration platform can focus on user onboarding, access controls, and data governance while the provider handles infrastructure patching, application updates, and availability.

### Scenarios

Common scenarios for SaaS include:

- Email and messaging.

- Productivity applications.

- Finance and expense tracking.
