# Azure resource groups

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure resource groups — John Savill](https://www.youtube.com/watch?v=g6thrYZhPZY&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/resource-groups/image1.png" width="540" alt="Diagram" />

*A VM and its parts share one resource group; the VNet it connects to can live in another.*

## Summary

A resource group is a logical container for Azure resources. On the board, Resource group 1 holds a virtual machine together with the pieces it needs: its OS disk, its network card (NIC) and a public IP address. The NIC connects to a virtual network (VNet) that lives in a different resource group, which shows that resources can work together across resource groups.

The rule of thumb is to group things that share a lifecycle: things you create, manage and delete together. Deleting a resource group deletes everything in it. One resource group can hold many types of resources from many regions. The resource group is also a handy scope for management: you can assign access (RBAC), apply Azure Policy, set a budget and add tags at the resource group level instead of on each resource.

## AZ-900 exam tips

- Every resource must be in exactly one resource group, and resource groups can't be nested inside each other. You can move most resources to another resource group.

- A resource group can contain resources from different regions and of different types. The resource group's own location only says where its metadata is stored.

- Deleting a resource group deletes every resource inside it, which is why you group resources that share a lifecycle.

- RBAC role assignments and Azure Policy assigned to a resource group are inherited by the resources in it. Tags are not inherited by default (you can use Azure Policy to add them).

- Scope hierarchy, top to bottom: management groups → subscriptions → resource groups → resources. Budgets, RBAC and Policy can be set at any of these levels.

- Tags are name:value pairs (e.g. CostCenter: Finance, Env: Prod) used to organise resources and to group costs in Cost Management.
