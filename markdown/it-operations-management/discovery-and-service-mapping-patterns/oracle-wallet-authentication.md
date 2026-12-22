---
title: Oracle Wallet authentication for database discovery
description: Keep Oracle database credentials in a wallet that you manage, on the database host or the MID Server host, instead of storing them on the ServiceNow AI Platform.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-wallet-authentication.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: concept
last_updated: "2026-11-30"
reading_time_minutes: 5
keywords: [Oracle Wallet, Oracle Database discovery, Oracle Wallet authentication]
breadcrumb: [Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
---

# Oracle Wallet authentication for database discovery

Keep Oracle database credentials in a wallet that you manage, on the database host or the MID Server host, instead of storing them on the ServiceNow AI Platform.

## Oracle Wallet authentication methods

Oracle database discovery uses SQL queries that require database credentials to authenticate against the target Oracle instance. By default, Discovery uses applicative credentials, which use a database username and password stored on the ServiceNow AI Platform.

Oracle Wallet authentication is an alternative to applicative credentials for Oracle database discovery. The Oracle credentials stay in a wallet that you manage on the database host or the MID Server host, and they aren't stored on the ServiceNow AI Platform.

You can use Oracle Wallet authentication in one of the following ways:

-   A wallet on the database host. Discovery reads the credentials from the wallet on that host.
-   A central wallet on the MID Server host. Discovery runs the queries on the MID Server host and uses one wallet for many databases.

You can enable only one wallet authentication method at a time.

The two methods differ in how many places you maintain files and credentials, as described in the following table.

|Category|Wallet on the database host|Wallet on the MID Server host|
|--------|---------------------------|-----------------------------|
|Password rotation|A wallet update on every database host|A wallet update on each MID Server|
|Files on database hosts|The wallet, `sqlnet.ora`, and `tnsnames.ora` on each host|None|
|`tnsnames.ora` management|A separate copy on each host|One copy on each MID Server|
|Network path|SSH or WMI to the database host|SSH or WMI to the database host, and from the MID Server to each Oracle listener|
|MID Server setup|No wallet needed|The same wallet on every MID Server that can run Oracle database discovery|

## Oracle Wallet authentication on database servers

Oracle Wallet stores credentials in a wallet on the database host. Discovery reads credentials from the wallet at runtime rather than passing them from the ServiceNow AI Platform. Credentials remain on the database host and are managed through the native Oracle mechanism. This method is supported on both UNIX and Windows.

|OS|Minimum Visibility Content version|Minimum Discovery and Service Mapping Patterns version|Minimum Data Collection for Oracle Global Licensing and Advisory Services version|
|---|----------------------------------|------------------------------------------------------|---------------------------------------------------------------------------------|
|UNIX|6.32.0|1.31.0|1.12.0|
|Windows|6.35.1|1.35.2|1.13.0|

For information about enabling Oracle Wallet authentication on database servers, see [Enable Oracle Wallet authentication for discovery on database servers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-oracle-wallet-authentication.md).

## Oracle Wallet on the MID Server host

As an alternative to configuring a wallet on every database host, you can store the credentials in one central Oracle Wallet on the MID Server host. With a central wallet, Discovery runs SQL queries on the MID Server host and authenticates to each database through the wallet. Discovery doesn't use applicative credentials stored on the ServiceNow AI Platform for these queries.

A central wallet on the MID Server host is currently supported only for Oracle databases running on Linux and UNIX based OS systems, and the MID Server must run on Windows. Every MID Server that can run Oracle database discovery requires the same wallet, the same `tnsnames.ora` file, and the same Oracle client.

Central wallet authentication requires the following minimum application versions:

-   Visibility Content version 6.36.0
-   Discovery and Service Mapping Patterns version 1.37.0
-   For Oracle Global Licensing and Advisory Services \(GLAS\) discovery: Data Collection for Oracle Global Licensing and Advisory Services version 1.16.0

<table id="table_cw_properties"><thead><tr><th>

System property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**glide.discovery.central\_oracle\_wallet\_authentication**

</td><td>

Enables central wallet authentication when set to true.-   Type: Boolean
-   Default: false

For more information, see [Enable central Oracle Wallet authentication for discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-central-oracle-wallet.md).

</td></tr><tr><td>

**glide.discovery.central\_oracle\_wallet\_location**

</td><td>

Specifies the wallet folder on the MID Server host.-   Type: string
-   Default: none

For more information, see [Set the central Oracle Wallet folder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-folder.md).

</td></tr><tr><td>

**glide.discovery.central\_oracle\_sqlplus\_path**

</td><td>

Specifies the location of `sqlplus.exe` on the MID Server host. -   Type: string
-   Default: none

For more information, see [Set the SQL\*Plus path for central Oracle Wallet authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-sqlplus-path.md).

</td></tr></tbody>
</table>## Supported discovery types

Oracle Wallet authentication is supported for the following Oracle database discovery types:

-   Standard Oracle database discovery. For more information, see [Oracle database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/c_OracleDatabaseDiscovery.md).
-   Container and pluggable database \(CDB/PDB\) discovery. For more information, see [Oracle pluggable database and container database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-cdb-pdb-discovery.md).
-   Oracle Global Licensing and Advisory Services \(GLAS\) discovery. For more information, see [Oracle GLAS data collection using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-glas-discovery.md).

The Oracle option extension patterns for UNIX and Windows don't support a central wallet and still require applicative credentials. These patterns run only when the Software Asset Management plugins are installed.

-   **[Enable Oracle Wallet authentication for discovery on database servers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-oracle-wallet-authentication.md)**  
Enable Oracle Wallet authentication to use credentials stored on the database host during Oracle database discovery.
-   **[Enable central Oracle Wallet authentication for discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-central-oracle-wallet.md)**  
Enable central Oracle Wallet authentication so that Discovery uses the wallet on the MID Server host during UNIX Oracle database discovery.
-   **[Set the central Oracle Wallet folder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-folder.md)**  
Specify the folder on the MID Server host that holds the central Oracle Wallet files, so that Discovery doesn't search the host for it.
-   **[Set the SQL\*Plus path for central Oracle Wallet authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-sqlplus-path.md)**  
Specify the location of `sqlplus.exe` on the MID Server host, so that Discovery doesn't search the host for it.

**Parent Topic:**[Discovery patterns used by ITOM Visibility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/c_MappingPatternsCustomization.md)

**Previous topic:**[Configure Server CI creation during cloud discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/configure-server-ci-cloud-disc.md)

**Next topic:**[Enable Oracle Wallet authentication for discovery on database servers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-oracle-wallet-authentication.md)

