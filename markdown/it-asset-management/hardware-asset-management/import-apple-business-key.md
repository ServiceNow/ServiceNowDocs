---
title: Import the Apple Business key into Key Management Framework
description: Import the .p12 key store into the Apple Business Spoke key store, so ServiceNow can sign token requests to Apple Business with the private key.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/import-apple-business-key.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-12-03"
reading_time_minutes: 1
keywords: [Apple Business, key import, key store, PKCS12, cryptographic module]
breadcrumb: [Set up the Apple Business connection, Integrations and advanced configuration, Configure, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Import the Apple Business key into Key Management Framework

Import the .p12 key store into the Apple Business Spoke key store, so ServiceNow can sign token requests to Apple Business with the private key.

## Before you begin

-   The ServiceNow instance is on Zurich Patch 13 or Australia Patch 7, or later versions.
-   The Apple Business Spoke application is installed.
-   The `apple-business-key.p12` file and its password are available.

Role required: admin and sn\_kmf.cryptographic\_manager

## Procedure

1.  Navigate to **All** &gt; **Key Management** &gt; **Cryptographic Modules** &gt; **All**.

2.  Select the **sn\_apple\_biz\_spoke.apple\_business** module.

3.  On the Crypto Specifications related list, select the **apple-business** key alias.

    **Important:** The application scope must be set to `Apple Business Spoke`. Otherwise, the following steps don't work as expected. To check the current scope, select the Application scope icon \[Omitted image "globe-outline-24.svg"\] in the header.

4.  Select **Import Key**.

5.  In the **Keystore password** field, enter the password.

6.  Select **Browse** to choose the `apple-business-key.p12` file.

7.  Select **OK**.


## Result

The instance imports the key and saves it, protected by the key store password.

## What to do next

To create the connection, see [Create the Apple Business connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/create-apple-business-connection.md).

**Parent Topic:**[Set up the Apple Business connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/apple-business-connection-setup.md)

