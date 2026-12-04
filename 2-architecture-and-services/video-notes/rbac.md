# Azure role-based access control (RBAC)

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure role-based access control (RBAC) — John Savill](https://www.youtube.com/watch?v=0iVyJBG06fM&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3&index=47)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/rbac/image1.png" width="540" alt="Diagram" />

*Identity + role + scope = role assignment, enforced by ARM. Solid = on the board, dashed = added context.*

## Summary

Azure RBAC answers three questions: **who** (an identity, such as a user or a group from Microsoft Entra ID; apps can also have identities), **what** (a role, which is a list of allowed actions like read, write or delete), and **where** (a scope). Put those three together and you get a **role assignment**, which is the thing that actually grants access.

Scope follows Azure's hierarchy: management groups (a root group with child groups under it) contain subscriptions, subscriptions contain resource groups, and resource groups contain resources. A role assigned at any level is inherited by everything below it, so Reader on a subscription means Reader on every resource group and resource in it.

Every request to manage Azure goes through Azure Resource Manager (ARM), whether it comes from the portal, PowerShell, the CLI or an API. ARM checks the caller's role assignments before letting the action through, which is why RBAC applies the same way no matter which tool you use.

## AZ-900 exam tips

- A role assignment always has three parts: **security principal** (who), **role definition** (what), and **scope** (where). Expect a question asking you to name them.

- Scope levels from widest to narrowest: management group → subscription → resource group → resource. Permissions inherit downward, never upward.

- Know the four fundamental built-in roles: **Owner (full access plus can assign roles)**, **Contributor (full access but cannot assign roles)**, **Reader (view only)**, and U**ser Access Administrator (manages access only)**. Current Azure also has a Role Based Access Control Administrator role that can assign roles but not manage resources.

- RBAC is enforced by Azure Resource Manager, so it applies to the portal, CLI, PowerShell and REST APIs alike.

- Follow least privilege: give the narrowest role at the narrowest scope that does the job. If no built-in role fits, you can create a custom role.

- **Don't mix up Azure RBAC roles (control access to Azure resources) with Microsoft Entra roles (control directory tasks like managing users), and don't confuse RBAC (who can do it) with Azure Policy (what is allowed to exist).**
