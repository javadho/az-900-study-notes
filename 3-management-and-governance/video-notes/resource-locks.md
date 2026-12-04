# Azure Resource Locks

[← Back to Describe Azure management and governance](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure Resource Locks — John Savill](https://www.youtube.com/watch?v=eF_KilJRxbE&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/resource-locks/f464a107fcf1172509ea1c199cc6fe5349fb202a.png" width="540" alt="Diagram" />

*Lock scopes, lock types, control plane vs data plane, and who manages locks. Solid = on the board, dashed = added context.*

## Summary

A resource lock is an extra safety step on top of role-based access control (RBAC). RBAC decides what someone is allowed to do; a lock stops accidents even for people who are allowed. You can put a lock on a subscription, a resource group, or a single resource, and it is inherited downward: lock a resource group and every resource inside it (including ones added later) is locked too. A child shows the parent's lock but can't change it there.

There are two lock types. CanNotDelete (called Delete in the portal) lets you keep changing the resource but not delete it. ReadOnly (Read-only in the portal) blocks both changes and deletion, so it acts like everyone only has Reader rights. Locks are enforced by Azure Resource Manager, the control plane that manages the resources themselves. They do not touch the data plane, the actual data inside a resource, so you can still run CRUD on a locked database or delete blobs in a locked storage account. To delete a locked resource, an Owner (or User Access Administrator) first removes the lock, then deletes the resource.

## AZ-900 exam tips

- Two lock types: CanNotDelete = modify yes, delete no. ReadOnly = no modify, no delete. The portal calls them Delete and Read-only; the CLI, PowerShell and ARM use CanNotDelete and ReadOnly. Both names can show up on the exam.

- Scopes: subscription, resource group, resource. Locks are inherited by everything below, and the most restrictive lock wins.

- Locks apply to everyone, even Owners. To delete a locked resource you must remove the lock first.

- Only Owner and User Access Administrator (built-in roles) can create or remove locks. User Access Administrator is the role an Entra ID global admin can elevate into to regain access to a subscription.

- Locks protect the control plane (Azure Resource Manager), not the data plane. A locked storage account can still have its blobs deleted; a locked database still allows data changes.

- Locks vs RBAC vs Azure Policy: RBAC = who can do what, Locks = stop accidental delete/change, Policy = enforce rules on how resources are configured.
