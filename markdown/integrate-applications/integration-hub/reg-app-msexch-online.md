---
title: Configure OAuth for Microsoft Exchange Online spoke Graph actions
description: Provide authorization to the ServiceNow instance by registering an application with Azure AD.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/reg-app-msexch-online.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Set up Microsoft Exchange Online spoke, Microsoft Exchange Online Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configure OAuth for Microsoft Exchange Online spoke Graph actions

Provide authorization to the ServiceNow instance by registering an application with Azure AD.

## Before you begin

Role required: Azure Active Directory admin

## About this task

These steps configure the app for the Microsoft Graph actions. To use the Mailbox Management actions \(Create MailBox, Delete MailBox, Enable MailBox and Look up MailBox\), also configure certificate-based authentication for the app. See [Configure certificate-based authentication for the Microsoft Exchange Online spoke Mailbox actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/create-conn-ms-exchange-online-mailbox-action.md). Complete these steps from the Microsoft Azure portal. For instructions on registering an application, see the [Microsoft Azure documentation](https://docs.microsoft.com/en-gb/).

## Procedure

1.  In the Microsoft Azure portal, add the **Redirect URIs** in this format: `https://<instance-name>.service-now.com/oauth_redirect.do`

2.  For the **Required Permissions**, select **Microsoft Graph**.

    **Note:** The permissions displayed here are needed to use all the spoke actions. However if you want to use only some of the actions, you can add only the required permissions. For more information about the required permissions for each action, see [Spoke actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/integration-hub/ms-exch-online-spoke.md).

    \[Omitted image "ms-exchange-online-spoke-permissions.png"\] Alt text: Permissions required for Microsoft Exchange Online spoke

3.  Record the **Client Secret** for use in later configurations.


## Result

The ServiceNow application is created with Microsoft Azure AD.

