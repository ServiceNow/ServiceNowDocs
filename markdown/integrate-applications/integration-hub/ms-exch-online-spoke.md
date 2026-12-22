---
title: Microsoft Exchange Online Spoke
description: The Microsoft Exchange Online spoke creates and manages calendar and mail in Microsoft Exchange Online. To create, manage, or delete users and groups, use the Microsoft Azure AD spoke.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/integrate-applications/integration-hub/ms-exch-online-spoke.html
release: australia
product: Integration Hub
classification: integration-hub
topic_type: concept
last_updated: "2026-12-14"
reading_time_minutes: 14
keywords: [AI Agent, Agentic AI]
breadcrumb: [Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
---

# Microsoft Exchange Online Spoke

The Microsoft Exchange Online spoke creates and manages calendar and mail in Microsoft Exchange Online. To create, manage, or delete users and groups, use the Microsoft Azure AD spoke.

**Note:** User and group management can be done using Microsoft Azure AD only and not Microsoft Exchange Online spoke.

## Request apps on the Store

Visit the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) to view all the available apps, and for information about submitting requests to the store. For cumulative release notes information for all released apps, see the [ServiceNow Store version history release notes](https://www.servicenow.com/docs/r/store-release-notes/sn-store-release-notes.html).

## Integration Hub subscription

This spoke requires an Integration Hub subscription. For more information, see [Legal schedules - IntegrationHub overview](https://www.servicenow.com/content/dam/servicenow-assets/public/en-us/doc-type/legal/snc-addendum-integrationhub.pdf).

## Spoke version

Microsoft Exchange Online spoke v4.2.0 is the latest version. For version history of the spoke, see [Microsoft Exchange Online Spoke release notes](https://www.servicenow.com/docs/r/store-release-notes/store-integrationhub-rn-ms-exchange-online.html).

## Spoke dependencies

If you’re having trouble installing the app, ensure that these dependent plugins are installed:

-   ServiceNow IntegrationHub Action Step - REST \(com.glide.hub.action\_step.rest\)
-   ServiceNow IntegrationHub Runtime \(com.glide.hub.integration.runtime\)
-   ServiceNow Flow Designer - Dynamic Inputs \(com.glide.hub.dynamic\_inputs\)
-   Complex Object \(com.glide.cobject\)
-   ServiceNow IntegrationHub Action Template - Data Stream \(com.glide.hub.action\_type.datastream\)
-   Remote Tables \(com.glide.script.vtable\)
-   System Import Data Source \(com.glide.system\_import\_data\_source\)
-   iHub Spoke Util Pack \(com.snc.ihub\_spoke\_util\_pack\)

**Note:** Some of these plugins are licensable features and require an appropriate license if used outside the spoke implementation. For information on licenses, contact your account manager.

## Supported version

Microsoft Graph REST API v1.0

## Spoke module

The Microsoft Exchange Online spoke adds the Microsoft Exchange Online application to your instance and includes these modules:

|Module|Description|
|------|-----------|
|Events|Displays the list of events in Microsoft Exchange Online.|
|Subscriptions|Displays the list of subscriptions in Microsoft Exchange Online.|
|Webhook Registry|Displays the list of webhook registries of Microsoft Exchange Online.|
|Calendars|Displays a list of calendars in Microsoft Exchange Online.|
|Calendar Events Transform Data|Displays the list of records from the data source.|

## Spoke flows

The Microsoft Exchange Online spoke provides sample flows in the published state to demonstrate automating renewing subscriptions. Available sample flows include:

|Flow|Description|
|----|-----------|
|Renew Subscriptions|Retrieves all the subscription records and renews the subscriptions if a renewal is required, based on the expiration time. If any subscription has its status marked as 'Being deleted', then its record is deleted and isn’t considered for renewal.|

## Spoke subflows

The spoke provides subflows in the Published state to integrate with the Microsoft Exchange Online service. These subflows can be used as part of other subflows and flows.

<table id="table_flk_32k_npb"><thead><tr><th>

Category

</th><th>

Subflows

</th><th>

Description

</th></tr></thead><tbody><tr><td rowspan="6">

Webhook management

</td><td>

Check Event Subscription

</td><td>

Checks if a webhook subscription with specified event resource, or notification URL and change type exists.

</td></tr><tr><td>

Create or Update Subscription Record

</td><td>

Checks if the specified subscription record exists in Microsoft Exchange Online and updates the subscription record if it exists. If the subscription record doesn’t exist, a new subscription record is created.**Note:** After you configure the KMF module, set the Include Resource Data input to true to receive and process rich notifications from Microsoft Exchange Online.

</td></tr><tr><td>

Create or Update Subscriptions for Resources

</td><td>

Checks for the subscriptions for the specified resources. If the subscription for the specified resources don’t exist, then new subscriptions are created.**Note:** This subflow is available only when the Workplace Calendar Synchronization plugin is already installed.

</td></tr><tr><td>

Delete Subscription

</td><td>

Deletes the specified subscription when the specified subscription is related only with the specified application.

</td></tr><tr><td>

Recreate Removed Subscription

</td><td>

Recreates a removed webhook subscription using the details from the related subscription record.

</td></tr><tr><td>

Subscription Lifecycle Management

</td><td>

Manages the lifecycle of a webhook subscription.

</td></tr><tr><td rowspan="9">

Calendar Management

</td><td>

Calendar Synchronization

</td><td>

Synchronizes the calendar by retrieving events from the Exchange Online Calendar Events Transformed Data table and adding the retrieved events to the Microsoft Exchange Online Events table. It creates a subscription if a valid subscription doesn’t exist for the user's specified calendar.

</td></tr><tr><td>

Create or Update Event Record

</td><td>

Checks for the specific existing event record and updates with the specified properties. If the specified event record does not exist, a new event record is created.

</td></tr><tr><td>

Delete Calendar Scheduling Event

</td><td>

Deletes the specified event in Microsoft Exchange Online and the related records from events tables, related attachments, related records from event attendees and event to subscription m2m tables.

</td></tr><tr><td>

Delete Event Record

</td><td>

Deletes the specified event record from events tables and the related attachments, related records from event attendees and event to subscription m2m tables.

</td></tr><tr><td>

Event Lifecycle Management

</td><td>

Retrieves the event details and updates the records in event, attendees, event to subscription m2m tables accordingly.

</td></tr><tr><td>

Look up and Update Attachments to Event Record

</td><td>

Retrieves the attachments of a specific event record from Microsoft Exchange Online and updates them.

</td></tr><tr><td>

Look up and Update Calendar Scheduling Change

</td><td>

Retrieves the event details of a specified event record and updates them.

</td></tr><tr><td>

Sync up Events

</td><td>

Synchronizes the calendar view based on the data from the Exchange Online Calendar Events Transformed Data table.

</td></tr><tr><td>

Update Calendar Scheduling Event

</td><td>

Updates the properties of an event object in Microsoft Exchange Online and the related record in the events table.

</td></tr></tbody>
</table>**Note:**

-   Use the Microsoft Exchange Online Webhook Registry table to generate a callback URL and store the secret value \(Client state\) for webhook subscriptions.
-   Make sure that webhook subscription is stored in the Microsoft Exchange Online Subscriptions table with the Status field set to Active.

## Spoke actions

The Microsoft Exchange Online spoke provides actions to automate calendar and mail tasks when an incident is created in the ServiceNow instance. Available actions and their required permissions are:

**Note:** Required permissions from least to most privileged are mentioned. At least one, not all, of the mentioned permissions is required to call the API and run the action.

|Category|Action|Description|Permission type|Permissions \(from least to most privileged\)|
|--------|------|-----------|---------------|---------------------------------------------|
|Calendar Management|Copy Attachment to Calendar Event|Copies a ServiceNow attachment to an Exchange calendar event.|Delegated \(work or school account\)|Calendars.ReadWrite|
|Delegated \(personal Microsoft account\)|Calendars.ReadWrite|
|Application|Calendars.ReadWrite|
|Create Calendar Event|Creates an event in the user's default calendar and specifies the time zone for the start and end times of the event.|Delegated \(work or school account\)|Calendars.ReadWrite|
|Delegated \(personal Microsoft account\)|Calendars.ReadWrite|
|Application|Calendars.ReadWrite|
|Create Recurring Calendar Events|Creates a recurring event in the user's default calendar and specifies the time zone for the start and end times of the event.|Delegated \(work or school account\)|Calendars.ReadWrite|
|Delegated \(personal Microsoft account\)|Calendars.ReadWrite|
|Application|Calendars.ReadWrite|
|Delete Attachment|Deletes the specified attachment in the specified event.|Delegated \(work or school account\)|Calendars.ReadWrite|
|Delegated \(personal Microsoft account\)|Calendars.ReadWrite|
|Application|Calendars.ReadWrite|
|Delete Calendar Event|Deletes a calendar event.|Delegated \(work or school account\)|Calendars.ReadWrite|
|Delegated \(personal Microsoft account\)|Calendars.ReadWrite|
|Application|Calendars.ReadWrite|
|Find Meeting Times|Retrieves meeting times and locations based on the availability of the meeting organizer and attendees for the specified time and locations.|Delegated \(work or school account\)|Calendars.Read, Calendars.ReadWrite|
|Delegated \(personal Microsoft account\)|Not supported.|
|Application| |
|Look up Attachments by Event ID|Retrieves all the attachments in the specified event.|Delegated \(work or school account\)|Calendars.Read|
|Delegated \(personal Microsoft account\)|Calendars.Read|
|Application|Calendars.Read|
|Look up Calendar by ID|Retrieves the calendar details for the specified ID.|Delegated \(work or school account\)|Calendars.ReadBasic, Calendars.Read, Calendars.ReadWrite|
|Delegated \(personal Microsoft account\)|Calendars.ReadBasic, Calendars.Read, Calendars.ReadWrite|
|Application|Calendars.ReadBasic, Calendars.Read, Calendars.ReadWrite|
|Look up Calendar Events by User ID|Retrieves the list of event objects in the user's mailbox.|Delegated \(work or school account\)|Calendars.ReadBasic, Calendars.Read, Calendars.ReadWrite|
|Delegated \(personal Microsoft account\)|Calendars.ReadBasic, Calendars.Read, Calendars.ReadWrite|
|Application|Calendars.ReadBasic, Calendars.Read, Calendars.ReadWrite|
|Look up Calendar View Stream|Retrieves the list of meeting entries for the specified User ID for the specified time period.|Delegated \(work or school account\)|Calendars.ReadBasic, Calendars.Read, Calendars.ReadWrite|
|Delegated \(personal Microsoft account\)|Calendars.ReadBasic, Calendars.Read, Calendars.ReadWrite|
|Application|Calendars.ReadBasic, Calendars.Read, Calendars.ReadWrite|
|Look up Calendars Stream|Retrieves details of the calendars of all the users.|Delegated \(work or school account\)|Calendars.ReadBasic, Calendars.Read, Calendars.Read.Shared, Calendars.ReadWrite|
|Delegated \(personal Microsoft account\)|Calendars.ReadBasic, Calendars.Read, Calendars.Read.Shared, Calendars.ReadWrite|
|Application|Calendars.ReadBasic, Calendars.Read, Calendars.ReadWrite|
|Look up Event by ID|Retrieves the calendar event details for the specified ID.|Delegated \(work or school account\)|Calendars.ReadBasic, Calendars.Read|
|Delegated \(personal Microsoft account\)|Calendars.ReadBasic, Calendars.Read|
|Application|Calendars.ReadBasic, Calendars.Read|
|Look up Occurrence Stream by SeriesMaster ID|Retrieves the occurrences of the specified recurring event \(series master\) in the user’s calendar for the specified time period.|Delegated \(work or school account\)|Calendars.ReadBasic, Calendars.Read|
|Delegated \(personal Microsoft account\)|Calendars.ReadBasic, Calendars.Read|
|Application|Calendars.ReadBasic, Calendars.Read|
|Look up Schedules|Retrieves the list of schedules.|Delegated \(work or school account\)|Calendars.ReadBasic, Calendars.Read, Calendars.ReadWrite|
|Delegated \(personal Microsoft account\)|Not supported.|
|Application|Calendars.ReadBasic, Calendars.Read, Calendars.ReadWrite|
|Look up Out of Office Settings|Retrieves the details of the out-of-office settings for the specified recipients.|Delegated \(work or school account\)|Mail.Read, Mail.Read.Shared|
|Delegated \(personal Microsoft account\)|Mail.Read|
|Application|Mail.Read|
|Look up Time Zones|Retrieves details of all the available time zones.|Delegated \(work or school account\)|User.Read, User.ReadBasic.All|
|Delegated \(personal Microsoft account\)|User.Read|
|Application|User.Read.All|
|Update Calendar Event|Updates the properties of an event object.|Delegated \(work or school account\)|Calendars.ReadWrite|
|Delegated \(personal Microsoft account\)|Calendars.ReadWrite|
|Application|Calendars.ReadWrite|
|Mail Management|Delete Message|Deletes the message in a user's inbox or from a custom folder.|Delegated \(work or school account\)|Mail.ReadWrite|
|Delegated \(personal Microsoft account\)|Mail.ReadWrite|
|Application|Mail.ReadWrite|
|Look Up Mail Folders by User ID|Retrieves all the mail folders for a specified User ID.|Delegated \(work or school account\)|Mail.ReadBasic, Mail.Read, Mail.ReadWrite|
|Delegated \(personal Microsoft account\)|Mail.ReadBasic, Mail.Read, Mail.ReadWrite|
|Application|Mail.ReadBasic, Mail.Read, Mail.ReadWrite|
|Look Up Messages by Mail Folder ID|Retrieves all the messages in a mail folder.|Delegated \(work or school account\)|Mail.ReadBasic, Mail.Read, Mail.ReadWrite|
|Delegated \(personal Microsoft account\)|Mail.ReadBasic, Mail.Read, Mail.ReadWrite|
|Application|Mail.ReadBasic, Mail.Read, Mail.ReadWrite|
|Look Up Messages by User ID|Retrieves all the messages in the inbox folder of the user.|Delegated \(work or school account\)|Mail.ReadBasic, Mail.Read, Mail.ReadWrite|
|Delegated \(personal Microsoft account\)|Mail.ReadBasic, Mail.Read, Mail.ReadWrite|
|Application|Mail.ReadBasic, Mail.Read, Mail.ReadWrite|
|Send Mail|Sends an email with the message subject and message body to the specified list of recipients.|Delegated \(work or school account\)|Mail.Send|
|Delegated \(personal Microsoft account\)|Mail.Send|
|Application|Mail.Send|
|Set Mailbox Auto Reply|Sets the user’s auto-reply message for the given time period.|Delegated \(work or school account\)|MailboxSettings.ReadWrite|
|Delegated \(personal Microsoft account\)|MailboxSettings.ReadWrite|
|Application|MailboxSettings.ReadWrite|
|Webhook Management|Look up Subscription by ID|Retrieves details of the webhook subscription for the specified ID.|Depending on the resource and the permission type \(delegated or application\) requested, the permission specified in the [Get subscription - Permissions](https://learn.microsoft.com/en-us/graph/api/subscription-get?view=graph-rest-1.0&tabs=http#permissions) table is the least privileged required to call this API.|
|Look up Subscriptions Stream|Retrieves details of all webhook subscriptions.|Depending on the resource and the permission type \(delegated or application\) requested, the permission specified in the [List subscription - Permissions](https://learn.microsoft.com/en-us/graph/api/subscription-list?view=graph-rest-1.0&tabs=http#permissions) table is the least privileged required to call this API.|
|Renew Webhook Subscription|Renews the subscription of the specified webhook.|Depending on the resource and the permission type \(delegated or application\) requested, the permission specified in the [Update subscription - Permissions](https://learn.microsoft.com/en-us/graph/api/subscription-update?view=graph-rest-1.0&tabs=http#permissions) table is the least privileged required to call this API.|
|Subscribe Webhook|Creates a webhook subscription for the specified resource.|Depending on the resource and the permission type \(delegated or application\) requested, the permission specified in the [Create subscription - Permissions](https://learn.microsoft.com/en-us/graph/api/subscription-post-subscriptions?view=graph-rest-1.0&tabs=http#permissions) table is the least privileged required to call this API.|
|Unsubscribe Webhook|Deletes the specified webhook subscription.|Depending on the resource and the permission type \(delegated or application\) requested, the permission specified in the [Delete subscription - Permissions](https://learn.microsoft.com/en-us/graph/api/subscription-delete?view=graph-rest-1.0&tabs=http#permissions) table is the least privileged required to call this API.|
|Mailbox Management|Create MailBox|Creates mailboxes and user accounts simultaneously.|These actions run PowerShell cmdlets on a MID Server and don’t use Microsoft Graph API permissions. They need the Office 365 Exchange Online application permission `Exchange.ManageAsApp`, with admin consent, and a supported directory role, such as Exchange Administrator, assigned to the app. See [Configure certificate-based authentication for the Microsoft Exchange Online spoke Mailbox actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/create-conn-ms-exchange-online-mailbox-action.md).|
|Delete MailBox|Deletes or disables mailboxes and user accounts simultaneously.|
|Enable MailBox|Enables a mailbox in Microsoft Exchange Online. The mailbox can be in an archived state.|
|Look up MailBox|Retrieves the list of mailboxes.|
|User Management|Look up Relevant Users Stream|Retrieves a stream of users who are most relevant to the specified user, based on collaboration and organizational context. Relevance is determined by the user's communication and collaboration patterns, and business relationships.|Delegated \(work or school account\)|People.Read, People.Read.All|
|Delegated \(personal Microsoft account\)|People.Read|
|Application|People.Read.All|

## Available AI agents

Install Now Assist for Integration Hub and start using the available AI agents. For more information, see [ServiceNow Otto for Integration Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/now-assist-spokes.md).

This spoke provides standalone AI agents that mimic human-like intelligence to perform tasks in your ServiceNow instance.

-   In the ServiceNow agentic system, you can create an agentic workflow that comprises of a set of large language model \(LLM\) instructions along with one or more standalone AI agents to execute an objective. See [Create an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/configure-use-case-ai-agents.md) for information about adding AI agents to create agentic workflows as per your requirement and provide the required trigger.

    You can also search for other available AI agents and add them to your agentic workflow. See [Find AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/find-ai-agents.md) for more information.

-   You can create a clone of the required spoke AI agent and customize it as per your requirement. See [Duplicate an AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/clone-ai-agent.md) for more information about creating a clone.
-   See [AI Agent Studio \(legacy\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/na-ai-agents.md) for information about AI agents.

Available AI agents include:

|AI Agent|Description|
|--------|-----------|
|Microsoft Exchange Online calendar management AI agent|Automates workflows related to the calendar within Microsoft Exchange Online such as calendar event management, attachment handling, and time zone look ups.|
|Microsoft Exchange Online room management AI agent|Automates workflows related to the room management within Microsoft Exchange Online such as 'Look up Rooms Stream'.|
|Microsoft Exchange Online metadata retrieval management AI agent|Automates workflows related to the room metadata management within Microsoft Exchange Online such as looking up room metadata and time zone metadata.|
|Microsoft Exchange Online meeting scheduler AI agent|Automates calendar management tasks within Microsoft Exchange Online. It enables users to find the available meeting time slots and create the meetings accordingly.|
|Microsoft Exchange Online mail management AI agent|Automates mail management tasks within Microsoft Exchange Online such as look up mail folders and messages, delete messages, and set mailbox auto-replies.|

There might be AI agents installed on your instance that are not used in agentic workflows. To learn how to see all agents that are available to you, see [Find AI agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/find-ai-agents.md).

**Note:** Ensure that the user running an AI agent has the required roles and permissions to access data or perform operations on data in the table that is associated with the AI agent.

## Microsoft account requirements

The Microsoft Exchange Online spoke needs an app registered in Microsoft Entra ID:

-   **Microsoft Graph actions:** the app generates OAuth 2.0 tokens. See [Configure OAuth for Microsoft Exchange Online spoke Graph actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/reg-app-msexch-online.md).
-   **Mailbox Management actions:** the app uses a certificate for app-only authentication. See [Configure certificate-based authentication for the Microsoft Exchange Online spoke Mailbox actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/create-conn-ms-exchange-online-mailbox-action.md).

## Connection and credential alias requirements

Integration Hub uses aliases to manage connection and credential information, and OAuth credentials. Using an alias eliminates the need to configure multiple credentials and connection information profiles when using multiple environments. If the connection or credential information changes, you don't need to update any actions that use the connection.

The spoke uses these aliases:

-   **Microsoft\_Exchange\_Online**: OAuth 2.0 connection for the Microsoft Graph actions. See [Set up Microsoft Exchange Online spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/setup-ms-exch-ol.md).
-   **Microsoft\_Exchange\_Online\_clientCred**: child alias with an app-only OAuth 2.0 connection, used by a few Graph actions. See [Set up Microsoft Exchange Online spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/setup-ms-exch-ol.md).
-   **Microsoft Exchange Online MID**: connection for the Mailbox Management actions, through a MID Server. See [Configure certificate-based authentication for the Microsoft Exchange Online spoke Mailbox actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/create-conn-ms-exchange-online-mailbox-action.md).

For information about setting up the spoke, see [Set up Microsoft Exchange Online spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/setup-ms-exch-ol.md).

## MID Server requirements

Only the Mailbox Management actions use a MID Server. For more information about the MID Server, see [MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/mid-server-landing.md).

To set up the MID Server for this spoke, see [Set up MID Server for a spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/integrate-applications/integration-hub/config-adv-mid-settings-for-oauth-on-mid.md).

