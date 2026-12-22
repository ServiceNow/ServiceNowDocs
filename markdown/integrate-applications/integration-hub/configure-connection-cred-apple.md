---
title: Create a connection and credential for Apple Business Spoke
description: Create a connection and credential to authenticate ServiceNow requests in the Apple Business Spoke.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/configure-connection-cred-apple.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
breadcrumb: [Apple Business Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Create a connection and credential for Apple Business Spoke

Create a connection and credential to authenticate ServiceNow requests in the Apple Business Spoke.

## Before you begin

-   Request an Integration Hub subscription.
-   Activate Apple Business Spoke.
-   An API account in Apple Business. For details, see [Create an Apple Business API account](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/create-apple-business-api-acct.md).
-   A private key converted to a PKCS12 key store \(.p12\). For details, see [Package the Apple Business private key](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/package-apple-business-key.md).
-   A .p12 key store imported into your ServiceNow instance. For details, see [Import the Apple Business key into Key Management Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/import-apple-business-key.md).
-   Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Connections &amp; Credentials** &gt; **Connection &amp; Credential Aliases**.

2.  Select the **apple\_business** alias.

    **Important:** The application scope must be set to **Apple Business Spoke**. To check the current scope, select the Application scope icon \[Omitted image "icon-scope.png"\] Alt text: Application scope picker icon. in the header.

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

