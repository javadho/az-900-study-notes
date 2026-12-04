# Azure subscriptions and resource groups

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure subscriptions and resource groups — John Savill](https://www.youtube.com/watch?v=9vKAYW_WkLo&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/subscriptions-and-resource-groups/image1.png" width="540" alt="Diagram" />

*Subscriptions hold resource groups, trust one Entra ID tenant, and pass budget, RBAC and policy down.*

## Summary

A subscription is a container for Azure resources. Inside it you group resources (like a VM and its storage) into resource groups such as RG1 and RG2. A company often has several subscriptions, for example one for Test and one for Prod, side by side.

Each subscription trusts exactly one Microsoft Entra ID tenant (the board calls it Azure AD, its old name). That tenant holds the users, groups and apps, and it is where sign-ins to the subscription are checked. Things you set at the subscription level, namely budgets, RBAC role assignments and Azure Policy, are inherited by every resource group and resource beneath it.

You split work across subscriptions for three reasons: to separate environments, to separate billing, and to stay inside limits, because quotas (such as how many vCPUs you can run in a region) apply per subscription.

## AZ-900 exam tips

- Know the hierarchy top to bottom: management groups → subscriptions → resource groups → resources. Settings applied higher up are inherited by everything below.

- A subscription trusts one Entra ID tenant, but one tenant can be trusted by many subscriptions. Azure AD was renamed Microsoft Entra ID in 2023; exam questions may use either name.

- Subscriptions are a billing boundary (one invoice per subscription) and an access-control boundary. Use them when you need separate bills, separate environments, or more capacity.

- Limits (quotas) are per subscription. If you hit one, you can request an increase or spread the workload across more subscriptions.

- Budgets, RBAC and Azure Policy can all be set at subscription scope and flow down to resource groups and resources. RBAC controls who can do what; Policy controls what can be deployed and how.

- Every resource lives in exactly one resource group, and a resource group lives in exactly one subscription. Resource groups can't be nested.
