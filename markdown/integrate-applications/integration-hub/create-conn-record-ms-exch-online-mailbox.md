---
title: Create a connection record for the Mailbox actions
description: Create the connection record that the Microsoft Exchange Online spoke Mailbox actions use, through a MID Server, to sign in to Exchange Online with the certificate.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/create-conn-record-ms-exch-online-mailbox.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
breadcrumb: [Configure certificate-based authentication for the Microsoft Exchange Online spoke Mailbox actions, Set up Microsoft Exchange Online spoke, Microsoft Exchange Online Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Create a connection record for the Mailbox actions

Create the connection record that the Microsoft Exchange Online spoke Mailbox actions use, through a MID Server, to sign in to Exchange Online with the certificate.

## Before you begin

-   Complete [Configure certificate-based authentication for the Microsoft Exchange Online spoke Mailbox actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/create-conn-ms-exchange-online-mailbox-action.md).
-   The alias **Microsoft Exchange Online MID** allows only one active connection. If it already has a connection, for example a user name and password connection from an earlier version, edit that connection instead of adding a new one: open it, set **Client ID**, **Certificate Thumbprint** and **Organization**, and save it. Otherwise, deactivate the old connection before you select **Add Connection**. If you don’t, **Add Connection** fails with "Connection alias and Domain combination for an active record already exists".
-   Role required: admin

## Procedure

1.  In Workflow Studio, open **Integrations** &gt; **Connections** and select **Microsoft Exchange Online MID**.

2.  Select **Add Connection**.

3.  In the **Create Connection** dialog, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name to uniquely identify the connection. For example, `MS Exchange Online Mailbox Connection`.|
    |Connection URL|Keep the default, `127.0.0.1` \(the MID Server host itself\).|
    |Use MID|Selected by default. Leave it selected: the actions run PowerShell on a MID Server.|
    |MID Selection|MID Server that runs the actions. Select the MID Server where you imported the certificate \(recommended\). With **Auto-Select MID Server**, every MID Server that can be selected needs the certificate with its private key and the ExchangeOnlineManagement module installed for all users.|
    |Capabilities, MID Application|Optional MID Server selection criteria. Default for MID Application: ALL.|
    |Client ID|Application \(client\) ID of the Microsoft Entra ID app registration. Must be a GUID. For example, `11112222-bbbb-3333-cccc-4444dddd5555`.|
    |Certificate Thumbprint|Thumbprint of the certificate uploaded to the app registration: 40 hexadecimal characters, for example `0123456789ABCDEF0123456789ABCDEF01234567`. The value is masked and stored encrypted. The field may show empty after you save it, and saving it empty may keep the stored value. To change it, enter the new value.|
    |Organization|Full tenant domain. For example, `contoso.onmicrosoft.com`.|

4.  Select **Save**.

5.  Run the Look up MailBox action to test the connection.


## Result

A connection record is created for the Microsoft Exchange Online spoke Mailbox actions. No credential is created.

