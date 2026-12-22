---
title: Set up your organization's own Microsoft 365 app for Arc
description: Register your own single tenant Microsoft 365 app and connect it to ServiceNow Arc, so that users sign in to Microsoft 365 through an app your organization controls.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/connect-single-tenant-m365-arc.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 4
keywords: [single tenant, Microsoft 365 app, Microsoft Entra ID, OAuth, regulated markets]
breadcrumb: [Configure, ServiceNow Arc, Extend, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Set up your organization's own Microsoft 365 app for Arc

Register your own single tenant Microsoft 365 app and connect it to ServiceNow Arc, so that users sign in to Microsoft 365 through an app your organization controls.

## Before you begin

Your Microsoft Entra ID account must have permission to register an app and grant admin consent for your tenant.

Role required: oauth\_admin and sn\_app\_arc.admin

## About this task

By default, Arc connects to Microsoft 365 through a multitenant app that ServiceNow provides. If your organization needs to control the app that users sign in through, for example to meet regulatory requirements, register a single tenant app in your own tenant and connect it to Arc. You then turn off the built in Microsoft 365 connector, which you can't delete.

## Procedure

1.  In Microsoft Entra ID, navigate to **App registrations** &gt; **New registration**, and register an app.

2.  Under **Authentication**, add a **Mobile and desktop applications** platform with the redirect URI `http://localhost/callback`.

    Sign in to Microsoft 365 from Arc doesn't work without this redirect URI.

3.  Under **Authentication** &gt; **Settings**, set **Allow public client flows** to **Yes**.

    Don't create a client secret. Arc signs in as a public client.

4.  Under **API permissions**, add these delegated Microsoft Graph permissions.

    |Area|Permission|What it allows|
    |----|----------|--------------|
    |Mail|`Mail.Read`|Read email without changing or deleting it|
    |Mail|`Mail.ReadWrite`|Read, create, update, and delete email|
    |Mail|`Mail.Send`|Send email on behalf of the user|
    |Calendar|`Calendars.Read`|Read calendar events without changing them|
    |Calendar|`Calendars.ReadWrite`|Read, create, update, and delete calendar events|
    |OneDrive|`Files.Read`|Read OneDrive files without changing them|
    |OneDrive|`Files.ReadWrite`|Read, create, update, and delete OneDrive files|
    |SharePoint|`Sites.Read.All`|Read documents and list items in all site collections|
    |Teams chat|`Chat.Read`|Read one to one and group chat messages|
    |Teams chat|`Chat.ReadWrite`|Read and send messages in one to one and group chats|
    |Teams chat|`ChatMessage.Send`|Send messages in one to one and group chats on behalf of the user|
    |Teams channels|`ChannelMessage.Read.All`|Read messages in all channels the user can access|
    |Teams channels|`ChannelMessage.Send`|Send messages in channels on behalf of the user|
    |Teams channels|`Channel.ReadBasic.All`|Read basic information about all channels the user can access|
    |Teams|`Team.ReadBasic.All`|Read the name and description of every team the user belongs to|
    |User profile|`User.Read`|Read the signed in user's basic profile|
    |Token refresh|`offline_access`|Keep access through refresh tokens while the user isn't active|

5.  Select **Grant admin consent** for your tenant.

6.  Copy the **Application \(client\) ID** and the **Directory \(tenant\) ID**.

7.  In your ServiceNow instance, change your application scope to **ServiceNow Arc**.

8.  Navigate to **All** &gt; **System OAuth** &gt; **Application Registry**, and select **New**.

9.  Select **Connect to a third party OAuth Provider**.

10. On the form, fill in the fields.

    |Field|Value|
    |-----|-----|
    |Name|A name that identifies the app, such as `Microsoft 365 Example Corp`|
    |Client ID|The application \(client\) ID you copied from Microsoft Entra ID|
    |Client Secret|The form requires a value. Arc doesn't use it.|
    |Default Grant Type|**Authorization Code** or **Client Credentials**, to match your app registration|
    |Authorization URL|`https://login.microsoftonline.com/<tenant ID>/oauth2/v2.0/authorize`. The form requires a value. Arc doesn't use it.|
    |Token URL|`https://login.microsoftonline.com/<tenant ID>/oauth2/v2.0/token`. The form requires a value. Arc doesn't use it.|
    |Send Credentials|**In Request Body**|

11. Select **Submit**.

12. In the navigation filter, enter `sn_app_cowork_connector.list`, press Enter, and then select **New**.

13. Create a record based on the existing Microsoft 365 connector record.

    The connector ID is `microsoft365`. In the **OAuth provider** field, select the OAuth application you created.

14. Select **Submit**.

15. Open the built in Microsoft 365 connector record, clear **Active**, and save the record.

    **Important:** Saving a change to **Active** marks the whole connector record as customized. Later upgrades then skip the record, so fixes to fields such as its authorization URL, token URL, scopes, and description no longer reach it. Setting **Active** back doesn't undo this. Change it only when you need to.

    Arc takes the client ID from your new connector record.

16. In the navigation filter, enter `sn_app_cowork_m2m_policy_connector_scope.list`, and check that the connector scopes your users need are linked to their agent policy.

    The Arc Default Policy comes with these links. To change which scopes a policy grants, add or deactivate the links between the policy and its connector scopes.


## What to do next

Ask users to log out of Arc, log back in to get the updated policy, and then connect Microsoft 365 again. For more information, see [Connect ServiceNow Arc to Microsoft 365](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/connect-cowork-microsoft.md).

**Parent Topic:**[Configuring ServiceNow Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/servicenow-cowork-configuring.md)

