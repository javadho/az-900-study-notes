# Azure database options

[← Back to Describe Azure architecture and services](../README.md) · [Repo home](../../README.md)

> **Video:** [Azure database options — John Savill](https://www.youtube.com/watch?v=4sQOF9fSOAU&list=PLlVtbbG169nED0_vMEniWBQjSoxTsBYS3)

*AZ-900 study notes · from John Savill's whiteboard*

## Diagram

<img src="images/database-options/8c7272b775ea3d6dde081e894e6342c6ff1dae0f.png" width="540" alt="Diagram" />

*Relational options: the SQL Server family and managed open-source engines (solid = on the board, dashed = added context)*

<img src="images/database-options/de3f64fba480f42e435a815bf1539a7e33508f04.png" width="540" alt="Diagram" />

*Azure Cosmos DB: one multi-model service with an API per data model (solid = on the board, dashed = added context)*

## Summary

The board starts with relational databases. SQL Server is the classic example: data lives in tables of rows (records) and columns, each row identified by a key, and the structure (schema) is fixed up front. Azure offers SQL Server as managed PaaS services in two main flavours. Azure SQL Database is a fully managed database where Microsoft handles the server, patching and backups, which suits new cloud apps. Azure SQL Managed Instance is still PaaS but is deployed into your own virtual network (VNet) and is almost fully compatible with on-premises SQL Server, which makes it the easy target when you lift and shift an existing SQL Server.

Azure also runs popular open-source engines as managed databases: Azure Database for MySQL and Azure Database for PostgreSQL. For PostgreSQL workloads too big for one server, Hyperscale (Citus) spreads the data across several servers by sharding it. The last part of the board is Azure Cosmos DB, a non-relational (NoSQL) database. It is multi-model, so the same service can store documents (through the SQL/NoSQL or MongoDB APIs), column-family data (Cassandra), key-value tables (Table) and graphs of connected nodes (Gremlin). It is also multi-consistency, so you choose how strictly reads must reflect the latest writes, trading consistency against speed and availability.

## AZ-900 exam tips

- Relational = fixed schema, tables, rows and columns (SQL Database, SQL Managed Instance, MySQL, PostgreSQL). Non-relational / NoSQL / flexible schema = Cosmos DB.

- Azure SQL Database vs SQL Managed Instance: both are PaaS. Pick Managed Instance when you need near-100% SQL Server compatibility and VNet integration for a lift-and-shift migration. SQL Server running on a VM is the IaaS option.

- Open-source engines (MySQL, PostgreSQL, MariaDB historically) are offered as fully managed PaaS 'Azure Database for ...' services. You don't manage the OS or patching.

- Cosmos DB keywords to recognise: multi-model, multiple APIs (NoSQL, MongoDB, Cassandra, Table, Gremlin, PostgreSQL), global distribution, 5 consistency levels, single-digit-millisecond latency. Gremlin = graph, Cassandra = column-family, MongoDB = documents.

- Names changed since the video: the Cosmos DB 'SQL (Core) API' is now 'API for NoSQL'. Azure Database for MySQL Single Server retired in September 2024 (Flexible Server is the option now). Hyperscale (Citus) became Azure Cosmos DB for PostgreSQL in October 2022, and Microsoft now recommends Elastic Clusters in Azure Database for PostgreSQL for new sharded projects. Recognise both the old and new names.
