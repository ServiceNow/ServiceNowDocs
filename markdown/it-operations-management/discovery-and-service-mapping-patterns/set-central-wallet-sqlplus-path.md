---
title: Set the SQL\*Plus path for central Oracle Wallet authentication
description: Specify the location of sqlplus.exe on the MID Server host, so that Discovery doesn't search the host for it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-sqlplus-path.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 2
keywords: [Oracle Wallet, central wallet, SQL\*Plus, system property]
audience: administrator
breadcrumb: [Oracle Wallet authentication for database discovery, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
category: IT Operations Management
---

# Set the SQL\*Plus path for central Oracle Wallet authentication

Specify the location of `sqlplus.exe` on the MID Server host, so that Discovery doesn't search the host for it.

## Before you begin

-   The following minimum application versions are required:
    -   Visibility Content version 6.36.0
    -   Discovery and Service Mapping Patterns version 1.37.0
    -   For Oracle Global Licensing and Advisory Services \(GLAS\) discovery: Data Collection for Oracle Global Licensing and Advisory Services version 1.16.0
-   The Oracle client, which includes `sqlplus.exe`, must be installed on the MID Server host.
-   Central Oracle Wallet authentication must be enabled. For more information, see [Enable central Oracle Wallet authentication for discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-central-oracle-wallet.md).
-   The folder on the MID Server host that holds the central Oracle Wallet files must be specified. For more information, see [Set the central Oracle Wallet folder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-folder.md).

Role required: discovery\_admin

## About this task

By default, when central Oracle Wallet is enabled, Discovery searches for `sqlplus.exe` on the PATH of the MID Server host, and then on every drive, which can be time consuming. When you set the **glide.discovery.central\_oracle\_sqlplus\_path** system property, Discovery uses the file that you specify and skips the search. The property has no default value.

The property value must meet the following requirements:

-   It's the full Windows path of the file, starting with a drive letter. For example: `D:\app\client\product\19.0.0\client_1\bin\sqlplus.exe`
-   Its file name is `sqlplus.exe`. The check isn't case sensitive.
-   It doesn't contain network paths, relative paths, or the characters `&`, `|`, `^`, `%`, `;`, `'`, and `"`.

If the file doesn't exist, Discovery ignores the property value and searches the PATH and the drives.

## Procedure

1.  Select **All**.

2.  In the navigation filter, enter `sys_properties.list` and press Enter.

3.  In the **Name** column, search for `glide.discovery.central_oracle_sqlplus_path`.

4.  Select the **glide.discovery.central\_oracle\_sqlplus\_path** system property.

5.  In the **Value** field, enter the full path of `sqlplus.exe` on the MID Server host.

    To go back to searching for the file, clear the value.

6.  Select **Update**.


## What to do next

To apply the changes, run Discovery.

**Parent Topic:**[Oracle Wallet authentication for database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-wallet-authentication.md)

**Related topics**  


[Oracle Wallet authentication for database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-wallet-authentication.md)

[Enable central Oracle Wallet authentication for discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-central-oracle-wallet.md)

[Set the central Oracle Wallet folder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-folder.md)

