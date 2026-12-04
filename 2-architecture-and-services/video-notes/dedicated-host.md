# Azure Dedicated Host

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure Dedicated Host — John Savill](https://www.youtube.com/watch?v=RnNqmTH9xok&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/dedicated-host/image1.png" width="540" alt="Diagram" />

*Boxes and the dashed host group are from the board; the dashed 'Added' panel and grey subtitles are added context.*

## Summary

Normally a VM in Azure runs on a physical server (a host) that is shared: the hypervisor carves the host into slices, and your VM may sit next to VMs belonging to other customers. They're isolated by the hypervisor, but the hardware is shared. Azure Dedicated Host flips this: you rent the entire physical server, so only your VMs ever run on it.

Dedicated hosts are organised into a host group. You create the group in a region (East US on the board) and, optionally, pin it to one availability zone. When you add each host to the group you place it in a fault domain (FD0, FD1, …), which puts hosts on separate racks so one rack failure doesn't take out everything. If you only need one VM that uses a whole server, an isolated VM size (Savill's 'VMBIG') gives you that without managing a host. Because the hardware is yours, you also get maintenance control: Azure lets you hold off platform updates and apply them when it suits you, within a 35-day window.

## AZ-900 exam tips

- Dedicated Host = a whole physical server reserved for one customer (single-tenant). Pick it when the scenario mentions compliance, regulatory isolation or 'no other customers on the hardware'.

- Default Azure VMs run on shared (multi-tenant) hosts — still isolated by the hypervisor, but not physically separated.

- Hierarchy: Region → host group (optionally pinned to one availability zone) → hosts (each in a fault domain) → your VMs.

- For high availability, use at least two hosts across fault domains, or separate host groups in different availability zones. Fault domains are scoped to one host group.

- Maintenance control lets you defer platform updates for up to 35 days (a rolling window) — the board's '35 day' still matches current Microsoft Learn. After the window, Azure applies the updates itself.

- You pay for the host, not each VM on it — and it can help with licensing (e.g. Windows Server/SQL Server per-core licences via Azure Hybrid Benefit).
