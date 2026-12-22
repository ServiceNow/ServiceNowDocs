---
title: Set the central Oracle Wallet folder
description: Specify the folder on the MID Server host that holds the central Oracle Wallet files, so that Discovery doesn't search the host for it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-folder.html
release: australia
product: Discovery and Service Mapping Patterns
classification: discovery-and-service-mapping-patterns
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 2
keywords: [Oracle Wallet, central wallet, wallet folder, system property]
audience: administrator
breadcrumb: [Oracle Wallet authentication for database discovery, Discovery patterns used by ITOM Visibility, ITOM Visibility, IT Operations Management]
category: IT Operations Management
---

# Set the central Oracle Wallet folder

Specify the folder on the MID Server host that holds the central Oracle Wallet files, so that Discovery doesn't search the host for it.

## Before you begin

-   The following minimum application versions are required:
    -   Visibility Content version 6.36.0
    -   Discovery and Service Mapping Patterns version 1.37.0
    -   For Oracle Global Licensing and Advisory Services \(GLAS\) discovery: Data Collection for Oracle Global Licensing and Advisory Services version 1.16.0
-   The central wallet folder must exist on the MID Server host and contain the `cwallet.sso` and `tnsnames.ora` files.
-   Central Oracle Wallet authentication must be enabled. For more information, see [Enable central Oracle Wallet authentication for discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-central-oracle-wallet.md).

Role required: discovery\_admin

## About this task

By default, when central Oracle Wallet is enabled, Discovery searches every drive on the MID Server host for an `oracle\wallet` folder, which can be time consuming. When you set the **glide.discovery.central\_oracle\_wallet\_location** system property, Discovery uses the folder that you specify and skips the search. The property has no default value.

The property value must meet the following requirements:

-   It's a full Windows path that starts with a drive letter. For example: `D:\oracle\wallet`
-   It's a folder, not the root of a drive.
-   It doesn't contain network paths, relative paths, or the characters `&`, `|`, `^`, `%`, `;`, `'`, and `"`.

If the folder doesn't contain both `cwallet.sso` and `tnsnames.ora`, Discovery ignores the property value and searches the drives.

## Procedure

1.  Select **All**.

2.  In the navigation filter, enter `sys_properties.list` and press Enter.

3.  In the **Name** column, search for `glide.discovery.central_oracle_wallet_location`.

4.  Select the **glide.discovery.central\_oracle\_wallet\_location** system property.

5.  In the **Value** field, enter the path of the wallet folder on the MID Server host.

    To go back to searching the drives, clear the value.

6.  Select **Update**.


## What to do next

Specify the location of `sqlplus.exe` on the MID Server host. For more information, see [Set the SQL\*Plus path for central Oracle Wallet authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-sqlplus-path.md).

**Parent Topic:**[Oracle Wallet authentication for database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-wallet-authentication.md)

**Related topics**  


[Oracle Wallet authentication for database discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/oracle-wallet-authentication.md)

[Enable central Oracle Wallet authentication for discovery](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/enable-central-oracle-wallet.md)

[Set the SQL\*Plus path for central Oracle Wallet authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/discovery-and-service-mapping-patterns/set-central-wallet-sqlplus-path.md)

