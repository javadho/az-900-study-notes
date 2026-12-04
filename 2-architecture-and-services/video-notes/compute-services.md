# Azure compute services

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure compute services — John Savill](https://www.youtube.com/watch?v=yKDSAYDLGrI&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/compute-services/image1.png" width="520" alt="Diagram" />

*Who manages each layer. Savill's dashed line sits above the OS (IaaS boundary) and his solid line below it (Azure's host). The on-premises column is added for contrast.*

<img src="images/compute-services/image2.png" width="496" alt="Diagram" />

*The compute services on the board.*

## Summary

Savill starts with a stack of layers, from data and the application at the top down to the hypervisor, compute, network and storage at the bottom. Azure always runs the bottom of that stack. The type of service decides how far up Azure's responsibility goes. With IaaS (a virtual machine) you still manage the operating system and the runtime. With PaaS the line moves up, so you only bring your app and its data.

On the IaaS side, a virtual machine is sized by vCores, memory and disk performance (IOPS and throughput). A VM scale set (VMSS) builds identical VMs from one template and config, and scales between a minimum and maximum count, automatically if you want. On the PaaS side, App Service hosts web apps, APIs and mobile back ends. Further along, serverless options (Functions for event-driven code, Logic Apps for low-code workflows) remove the idea of a server altogether. Containers sit in the middle: you package an app as an image, store it in a registry, and run it either as a single container with Azure Container Instances (ACI) or at scale with Azure Kubernetes Service (AKS). In AKS, Azure runs the management (control) plane, and your pods run on nodes grouped in node pools.

Finally, Azure Virtual Desktop (AVD) delivers full Windows desktops or individual apps from Azure. Users connect over HTTPS to a remote desktop gateway, a broker picks a session host VM for them, and the session runs over RDP to that host.

## AZ-900 exam tips

- Shared responsibility: IaaS = you manage the OS and up; PaaS = you manage only the app and data; Azure always manages the physical host, network and storage.

- Need many identical VMs that grow and shrink with demand? That's a VM scale set (VMSS), not a bigger VM.

- Container choice: ACI for the simplest way to run a container with no servers to manage; AKS when you need to orchestrate many containers (Kubernetes); Azure Container Apps (not on this board, but in the current Microsoft Learn module) is the serverless middle ground.

- Serverless = Azure Functions (you write code that runs on events) vs Logic Apps (you design workflows with little or no code). You pay only while they run.

- App Service is the PaaS answer for hosting web apps, REST APIs and mobile back ends without managing VMs.

- Azure Virtual Desktop = desktops and apps virtualized in Azure, accessed from anywhere; it was previously called Windows Virtual Desktop, so either name may appear in older material.
