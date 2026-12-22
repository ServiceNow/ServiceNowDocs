---
title: Create the Apple Business connection
description: Create the connection that lets your ServiceNow instance get OAuth tokens from Apple Business, so scheduled jobs can download warranty data and model numbers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/create-apple-business-connection.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 1
keywords: [Apple Business, OAuth token, connection and credential, key store, scheduled jobs]
breadcrumb: [Set up the Apple Business connection, Integrations and advanced configuration, Configure, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create the Apple Business connection

Create the connection that lets your ServiceNow instance get OAuth tokens from Apple Business, so scheduled jobs can download warranty data and model numbers.

## Before you begin

-   The key is imported into Key Management Framework. The connection can't get an OAuth token until the key is imported. For details, see [Import the Apple Business key into Key Management Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/import-apple-business-key.md).
-   The Client ID and the Key ID from your Apple Business API account are available. For details, see [Create an Apple Business API account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/create-apple-business-api-acct.md).

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Connections &amp; Credentials** &gt; **Connection &amp; Credential Aliases**.

2.  Select the **apple\_business** alias.

    **Important:** The application scope must be set to `Apple Business Spoke`. Otherwise, the following steps don't work as expected. To check the current scope, select the Application scope icon \[Omitted image "globe-outline-24.svg"\] in the header.

3.  Select the **Create New Connection &amp; Credential** related link.

4.  In the Create Connection and Credential dialog, enter the following values.

    |Field|Value|
    |-----|-----|
    |Connection Name|A name for this Apple Business connection.|
    |Key ID|The Key ID from your Apple Business API account.|
    |Key store|The key store imported into the Apple Business Spoke key store.|
    |Client ID|The Client ID from your Apple Business API account.|

5.  Select **Create and Get OAuth Token**.


## Result

-   The connection appears on the **Connections** tab of the alias.
-   The credential of the connection shows an OAuth access token with an expiry about an hour ahead. The spoke actions use this connection, and the ServiceNow instance renews the token about every hour.
-   The setup is complete. The weekly scheduled jobs use this connection to download warranty data and model numbers. You don't need to take any further action.

**Parent Topic:**[Set up the Apple Business connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/apple-business-connection-setup.md)

