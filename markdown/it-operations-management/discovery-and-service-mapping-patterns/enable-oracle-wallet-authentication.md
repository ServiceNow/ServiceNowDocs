---
title: Enable Oracle Wallet authentication for discovery on database servers
description: Enable Oracle Wallet authentication to use credentials stored on the database host during Oracle database discovery.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-oracle-wallet-authentication.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 2
keywords: [Oracle Wallet, Oracle discovery, system property, wallet authentication]
audience: administrator
breadcrumb: [Oracle Wallet authentication for database discovery, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
category: IT Operations Management
---

# Enable Oracle Wallet authentication for discovery on database servers

Enable Oracle Wallet authentication to use credentials stored on the database host during Oracle database discovery.

## Before you begin

For Oracle database discovery on UNIX systems, the following requirements must be met:

-   The configured Discovery user can connect via SSH to the host.
-   Oracle Wallet is configured on the database host for the Discovery user. For more information, see [Using Oracle Wallet authentication for Oracle Discovery on Unix/Linux \[KB3059862\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3059862).
-   The following minimum application versions are required:
    -   Visibility Content version 6.32.0
    -   Discovery and Service Mapping Patterns version 1.31.0
    -   For Oracle Global Licensing and Advisory Services \(GLAS\) discovery: Data Collection for Oracle Global Licensing and Advisory Services version 1.12.0

For Oracle database discovery on Windows systems, the following requirements must be met:

-   The configured Discovery user can reach and authenticate to the Windows host.
-   Oracle Wallet is configured on the database host for the Discovery user. For more information, see [Oracle Wallet Authentication for Discovery \(Windows\) \[KB3150013\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3150013).
-   The following minimum application versions are required:
    -   Visibility Content version 6.35.1
    -   Discovery and Service Mapping Patterns version 1.35.2
    -   For Oracle GLAS discovery: Data Collection for Oracle Global Licensing and Advisory Services version 1.13.0

The **glide.discovery.central\_oracle\_wallet\_authentication** system property must be set to `false`. You can enable only one wallet authentication property at a time. For more information about central Oracle Wallet authentication, see [Enable central Oracle Wallet authentication for discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-central-oracle-wallet.md).

Role required: discovery\_admin

## About this task

Oracle Wallet stores database credentials directly on the database host. When the **glide.discovery.oracle\_wallet\_authentication** property is set to true, Discovery reads credentials from Oracle Wallet instead of from applicative credentials stored on the instance. The property is set to false by default.

## Procedure

1.  Select **All**.

2.  In the navigation filter, enter `sys_properties.list` and press Enter.

3.  In the **Name** column, search for `glide.discovery.oracle_wallet_authentication`.

4.  Select the **glide.discovery.oracle\_wallet\_authentication** system property.

5.  In the **Value** field, enter `true`.

    To switch back to applicative credentials, set the value to `false`.

6.  Select **Update**.


## What to do next

To apply the changes, run Discovery.

**Parent Topic:**[Oracle Wallet authentication for database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-wallet-authentication.md)

**Related topics**  


[Oracle Wallet authentication for database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-wallet-authentication.md)

[Oracle database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/itom-visibility/c_OracleDatabaseDiscovery.md)

[Oracle pluggable database and container database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-cdb-pdb-discovery.md)

[Oracle GLAS data collection using patterns](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-glas-discovery.md)

