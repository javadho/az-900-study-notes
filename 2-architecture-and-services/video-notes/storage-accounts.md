# Azure storage accounts

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure storage accounts — John Savill](https://www.youtube.com/watch?v=AI2XoRFwqYE&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/storage-accounts/image1.png" width="540" alt="Diagram" />

*1. Account settings, performance and redundancy (purple = standard only, teal = standard or premium)*

<img src="images/storage-accounts/image2.png" width="540" alt="Diagram" />

*2. Services inside a storage account (dashed = added context, not on the board)*

<img src="images/storage-accounts/image3.png" width="540" alt="Diagram" />

*3. Blob access tiers, moving between tiers, and managed disk types*

## Summary

A storage account is the container you create to hold Azure Storage data. When you create one you pick a globally unique name, a resource group, a region, a performance level and a redundancy option. Standard (general-purpose v2) runs on HDD-backed storage and supports every service; **Premium** runs on SSD and is created for one specific type: **block blobs, page blobs or file shares**. Redundancy always keeps three copies in the primary region, either in one datacenter (LRS) or spread across three availability zones (ZRS). The geo options (GRS, GZRS) add three more copies in the paired region, copied asynchronously, and the RA- variants let you read that secondary copy. **Premium** only offers **LRS and ZRS**.

Inside the account live the services:

- **Blob** storage for objects (**block** blobs for **most files**, **page** blobs for **random-access data** such as VM disks, **append** blobs for **logs**), with Data Lake Storage Gen2 adding a hierarchical namespace for real folders and POSIX (Portable Operating System Interface) permissions (familiar Unix-style file permissions: who can read, write, or execute a file or directory).

- Azure **Files** gives SMB (Server Message Block - Windows) and NFS (Network File System - Linux and Unix systems) file shares (NFS needs premium). SMB and NFS are protocols computers use to access files on a shared network drive. Azure File Sync caches a share on your own Windows servers.

- **Queue** storage passes messages between parts of an app,

- **Table** storage is a cheap key-value NoSQL store, and an account can host a static website.

Block blobs have access tiers that trade storage cost against access cost: hot, cool (30-day minimum), cold (90-day minimum) and archive (180-day minimum, offline until rehydrated). Free lifecycle management rules can move or delete blobs automatically; storage tasks (Azure Storage Actions) are a paid option that can run any operation across billions of blobs.

## AZ-900 exam tips

- Redundancy by the numbers: LRS = 3 copies in one datacenter, ZRS = 3 copies across 3 AZs, GRS = LRS + 3 copies in the paired region, GZRS = ZRS + 3 copies in the paired region. Copies to the paired region are asynchronous.

- "RA" means read access to the secondary region. Without RA, the secondary copy is only usable after a failover. Azure Files does not support RA-GRS or RA-GZRS; shares in such an account behave as plain GRS or GZRS.

- Premium storage accounts only support LRS or ZRS, never geo-redundancy. If a question needs geo-replication, the answer is a Standard (GPv2) account.

- Access tiers: hot = frequent access, cool = 30 days, cold = 90 days, archive = 180 days. Colder tiers cost less to store but more to read. Archive is offline: data must be rehydrated before it can be read, which can take hours.

- Match the service to the scenario: unstructured files or images → Blob; lift-and-shift file share (SMB/NFS) → Azure Files; messages between app components → Queue; simple NoSQL key-value data → Table; VM disks → managed disks (page blobs under the hood).

- Board vs current Azure: Savill writes "storage tasks"; the product is now called Azure Storage Actions and bills per task run. Lifecycle management rules remain free.
