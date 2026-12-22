---
title: Enable central Oracle Wallet authentication for discovery
description: Enable central Oracle Wallet authentication so that Discovery uses the wallet on the MID Server host during UNIX Oracle database discovery.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-central-oracle-wallet.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 2
keywords: [Oracle Wallet, central wallet, system property, Oracle Database discovery]
audience: administrator
breadcrumb: [Oracle Wallet authentication for database discovery, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
category: IT Operations Management
---

# Enable central Oracle Wallet authentication for discovery

Enable central Oracle Wallet authentication so that Discovery uses the wallet on the MID Server host during UNIX Oracle database discovery.

## Before you begin

-   The central wallet must be configured on the MID Server host running on Windows. For more information, see [Central Oracle Wallet Authentication for Discovery \(Windows MID Server\) \[KB3237162\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237162).
-   The following minimum application versions are required:
    -   Visibility Content version 6.36.0
    -   Discovery and Service Mapping Patterns version 1.37.0
    -   For Oracle Global Licensing and Advisory Services \(GLAS\) discovery: Data Collection for Oracle Global Licensing and Advisory Services version 1.16.0
-   The **glide.discovery.oracle\_wallet\_authentication** system property must be set to `false`. You can enable only one wallet authentication property at a time. For more information about Oracle Wallet authentication on database servers, see [Enable Oracle Wallet authentication for discovery on database servers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-oracle-wallet-authentication.md).

Role required: discovery\_admin

## About this task

When the **glide.discovery.central\_oracle\_wallet\_authentication** property is set to true, Discovery runs SQL queries on the MID Server host and authenticates with the central wallet. The property is set to false by default.

## Procedure

1.  Select **All**.

2.  In the navigation filter, enter `sys_properties.list` and press Enter.

3.  In the **Name** column, search for `glide.discovery.central_oracle_wallet_authentication`.

4.  Select the **glide.discovery.central\_oracle\_wallet\_authentication** system property.

5.  In the **Value** field, enter `true`.

    To stop using the central wallet, set the value to `false`.

6.  Select **Update**.


## What to do next

Specify the folder on the MID Server host that holds the central Oracle Wallet files. For more information, see [Set the central Oracle Wallet folder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-folder.md).

**Parent Topic:**[Oracle Wallet authentication for database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-wallet-authentication.md)

**Related topics**  


[Oracle Wallet authentication for database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-wallet-authentication.md)

[Enable Oracle Wallet authentication for discovery on database servers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-oracle-wallet-authentication.md)

[Set the central Oracle Wallet folder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-folder.md)

[Set the SQL\*Plus path for central Oracle Wallet authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-sqlplus-path.md)

[Oracle database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/c_OracleDatabaseDiscovery.md)

[Oracle pluggable database and container database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-cdb-pdb-discovery.md)

[Oracle GLAS data collection using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-glas-discovery.md)

