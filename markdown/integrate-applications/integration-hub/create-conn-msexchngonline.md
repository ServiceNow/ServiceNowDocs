---
title: Configure a connection for the Microsoft Exchange Online spoke
description: Perform actions in Microsoft Exchange Online by configuring connection records for your Microsoft Exchange Online account. The Microsoft Exchange Online spoke connection and credential alias uses these connections to perform actions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/create-conn-msexchngonline.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Set up Microsoft Exchange Online spoke, Microsoft Exchange Online Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configure a connection for the Microsoft Exchange Online spoke

Perform actions in Microsoft Exchange Online by configuring connection records for your Microsoft Exchange Online account. The Microsoft Exchange Online spoke connection and credential alias uses these connections to perform actions.

## Before you begin

Role required: admin.

## Procedure

1.  Navigate to **All** &gt; **IntegrationHub** &gt; **Connections &amp; Credentials** &gt; **Connection &amp; Credential Aliases**.

2.  Locate the **Microsoft\_Exchange\_Online** connection alias.

3.  For **Configuration Template**, ensure that **Microsoft Exchange Online Authorization Code** is selected.

4.  Click the Create New Connection &amp; Credential related link.

5.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Connection Information|
    |Name|Name to uniquely identify the connection. For example, `Microsoft_Exchange_Online`.|
    |Connection URL|Enter `https://graph.microsoft.com`.|
    |API Version|Enter `v1.0`.|
    |Credential Information|
    |Name|Name to identify the credential record. For example, `Exchange_Online Creds`.|
    |Authorization URL|OAuth authorization code endpoint. Enter `https://login.microsoftonline.com/<Directory-ID>/oauth2/v2.0/authorize`|
    |Token URL|OAuth server token endpoint. Enter `https://login.microsoftonline.com/<Directory-ID>/oauth2/v2.0/token`|
    |Token Revocation URL|OAuth server token revocation endpoint.|
    |OAuth Client ID|Application ID created during application registration.|
    |OAuth Client Secret|Client secret created during application registration.|
    |OAuth Redirect URL|OAuth callback endpoint. Enter `https://<instance-name>.service-now.com/oauth_redirect.do`|

6.  Click **Create and Get OAuth Token**.

7.  Click the **Child Aliases** tab.

8.  Click the **Microsoft\_Exchange\_Online\_clientCred** connection record.

9.  Click the Create New Connection &amp; Credential related link.

10. On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Connection Information|
    |Name|Name to uniquely identify the connection. For example, `Microsoft_Exchange_Online_ClientCred`.|
    |Connection URL|Enter `https://graph.microsoft.com`.|
    |Credential Information|
    |Name|Name to identify the credential record. For example, `Exchange_Online_ClientCred Creds`.|
    |Token URL|OAuth server token endpoint. Enter `https://login.microsoftonline.com/<Directory-ID>/oauth2/v2.0/token`|
    |OAuth Client ID|Application ID created during application registration.|
    |OAuth Client Secret|Client secret created during application registration.|

11. Click **Create and Get OAuth Token**.


## Result

The Microsoft Exchange Online spoke is set up and integrated with the ServiceNow instance.

