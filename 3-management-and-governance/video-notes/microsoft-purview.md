# Microsoft Purview

[← Back to Describe Azure management and governance](../README.md) · [Repo home](../../README.md)

> **Video:** [Microsoft Purview — John Savill](https://www.youtube.com/watch?v=nfP7t8jy0aE&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/microsoft-purview/451789c4537e10ad9e1dae67565b4fc91df50840.png" width="540" alt="Diagram" />

*Purview scans the whole data estate in place; the data map feeds the catalog, sharing, policy and insights. Solid = on the board or in the video, dashed = added context.*

<img src="images/microsoft-purview/03dfbe4421c31ba611abce184fc45a22168d854b.png" width="540" alt="Diagram" />

*In-place data sharing between organizations, as drawn on the board (feature since retired).*

## Summary

Microsoft Purview is Microsoft's data governance service, built from the older Azure Purview and the Microsoft 365 compliance tools. Its job is to answer two questions about your whole data estate: where is my data, and what is it? That data can be spread across Microsoft 365 (SharePoint, Teams), Azure (Blob, Data Lake, SQL), other clouds like AWS S3, Power BI, other SaaS apps and on-premises systems. Purview scans these sources where they are, so you don't have to import the data into another tool first.

The foundation is the data map. It classifies data (200+ built-in classifications, such as Social Security or credit card numbers, plus custom patterns), applies sensitivity labels, tracks lineage (where data came from and what changed it), and gives insights. On top of that sit the catalog (one normalized view of each piece of data, even if it is copied or renamed across systems), data sharing (read-only, in-place access for another organization, with no copy made and access the owner can revoke), data access policies at scale, and estate insights for leadership. Labels can then drive actions such as data loss prevention or retention in Microsoft 365. The free version gives only a limited catalog over a few Azure sources; the enterprise version unlocks all the applications and sources.

## AZ-900 exam tips

- Purview = data governance: discover, classify and label data across Azure, Microsoft 365, other clouds, SaaS and on-premises. If a question asks 'where is our sensitive data across the estate?', the answer is Purview.

- Scan in place: Purview reads metadata where the data lives. It doesn't move or copy your data.

- Classify, then label: classifications detect what the data is (e.g. credit card numbers); sensitivity labels are metadata that drive actions like DLP and retention.

- Free vs enterprise: free gives a basic catalog over a few Azure sources (Blob, ADLS Gen2, Azure SQL, subscriptions; Microsoft Fabric is now included too). Enterprise unlocks all applications and data sources, with pay-as-you-go billing.

- Board vs current Azure: Data Sharing (preview in the video) retired in September 2025, replaced by Microsoft Fabric external data sharing. The catalog is now the Unified Catalog, and Data Estate Insights is now called Reports.

- Bigger change: Microsoft has announced it is retiring the Unified Catalog and classic Purview data governance features and moving them into Microsoft Fabric. AZ-900 still tests the Purview concepts from this video, but expect the product to keep changing.
