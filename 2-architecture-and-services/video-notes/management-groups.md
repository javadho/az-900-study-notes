# Azure management groups

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure management groups — John Savill](https://www.youtube.com/watch?v=bPdDiEtCVhM&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/management-groups/image1.png" width="540" alt="Diagram" />

*Management groups (purple) sit between the tenant's root and the subscriptions (blue). Settings flow down the tree.*

## Summary

Management groups are folders for subscriptions. Every Microsoft Entra tenant (the board says AAD tenant, its old name) has one root management group at the top. Under it you build a tree that matches how your organisation works, for example a Dev branch and a Prod branch, each holding its own subscriptions. A branch can hold child management groups, subscriptions, or both.

The point of the tree is inheritance. A budget, RBAC role assignment or Azure Policy set on a management group such as Prod applies to every management group, subscription, resource group and resource beneath it. Set a rule once at the right level instead of repeating it on every subscription. The tree can go up to six levels deep below the root, which is the limit Savill marks on the board.

## AZ-900 exam tips

- Full hierarchy, top to bottom: management groups → subscriptions → resource groups → resources. Management groups are the only level that can contain other levels of the same kind (nesting).

- Depth limit: 6 levels of management groups, not counting the root level or the subscription level. A tenant can have up to 10,000 management groups.

- Each management group and each subscription have exactly one parent. A management group can have many children.

- Every tenant gets a single root management group, also called the tenant root group. Everything sits under it, so a policy assigned at root applies to the whole organisation.

- Use management groups when you need the same governance (Azure Policy, RBAC, budgets) across many subscriptions. Use resource groups to group the resources of one workload.

- The board's "AAD tenant" is now called a Microsoft Entra tenant. Exam questions may use either name.
