# Azure data migration options

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure data migration options — John Savill](https://www.youtube.com/watch?v=jNBcXnMTo9s&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/data-migration-options/7964159543c4e512b09b389c78b50f5ccd9349e4.png" width="540" alt="Diagram" />

*Offline vs online ways to move data into Azure (solid = on the board, dashed = added context)*

<img src="images/data-migration-options/e1db215afff2047db464a0e17fe5e60fd77a2fd1.png" width="540" alt="Diagram" />

*Azure File Sync: one cloud endpoint syncing with server endpoints in a sync group (solid = on the board, dashed = added context)*

## Summary

The board splits the ways of getting data into Azure into two groups. Offline means Microsoft ships you a physical device from the Azure Data Box family: you copy data onto it locally, ship it back, and Microsoft uploads it into your storage account. You pick this when there is too much data, or too little bandwidth, to send it over the network in reasonable time. Data Box Disk is the small option (import only on the board), Data Box is the mid-size option that can also export data out of Azure, and Data Box Heavy was the largest.

Online means sending data over the network. Azure Storage Explorer is a graphical desktop app for interactive, drag-and-drop work. AzCopy is a command-line tool for scripted, repeatable copy or sync jobs, and can copy cloud-to-cloud server-side so the data never passes through your machine. Azure File Sync is for an ongoing relationship between on-premises Windows file servers and an Azure file share: each server endpoint syncs two ways with the single cloud endpoint in its sync group, and cloud tiering keeps hot files local while cold files live only in Azure. Azure Migrate is the hub for moving whole workloads, such as VMs with their operating systems and databases.

## AZ-900 exam tips

- Offline (Data Box family) = huge volumes or limited bandwidth; online tools = data moves over the network.

- Sizes changed since the video: the board shows Data Box at 80 TB and Data Box Heavy at 770 TB. Current Azure offers Data Box 120 and Data Box 525, Data Box Heavy is retired, and Data Box Disk is ~7 TB SSDs, up to 5 per order. Know the board's numbers in case an older question uses them.

- Storage Explorer = GUI, interactive. AzCopy = command line, automation/scripts, and cloud-to-cloud copies done server-side.

- Azure File Sync = ongoing hybrid sync, not a one-time copy. A sync group has exactly one cloud endpoint (an Azure file share) and one or more server endpoints (folders on registered Windows Servers).

- Cloud tiering = cache frequently used files on the local server and tier cold files to Azure, so the server never runs out of space while the Azure file share holds the full copy.

- Azure Migrate = migrating servers/VMs and databases (discover, assess, migrate), not just files.
