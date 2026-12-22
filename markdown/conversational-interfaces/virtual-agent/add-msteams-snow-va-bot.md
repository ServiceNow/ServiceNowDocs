---
title: Integrate ServiceNow Virtual Agent with Microsoft Teams
description: Add the Now Virtual Agent bot to your ServiceNow instance to integrate with Microsoft Teams.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/virtual-agent/add-msteams-snow-va-bot.html
release: australia
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 3
keywords: [Integrate, Virtual agent, MSTeams, Microsoft, Teams, sn\_va\_teams]
breadcrumb: [Integrate VA with Teams, Conversational Integration with Microsoft Teams, Integrate VA with messaging apps, Integrate VA with other channels, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Integrate ServiceNow Virtual Agent with Microsoft Teams

Add the Now Virtual Agent bot to your ServiceNow instance to integrate with Microsoft Teams.

## Before you begin

Install the Conversational Integration with Microsoft Teams plugin \(sn\_va\_teams\) on your ServiceNow instance before adding any integrations.

Role required: virtual\_agent\_admin or admin

**Note:** This activity requires the Application Administrator or Global Administrator roles, but only to accept one-time permissions for the application on behalf of the customer.

## About this task

Any time you create and publish a bot, every user receives all changes you've made. If you create a self-configured bot, the configuration includes a snapshot of the Microsoft Teams integration. Only the changes you make are added when you download the manifest. Re-upload your manifest to push through the changes. You can then use the bot when you publish it in the Microsoft Teams store page. The store page describes how to use the Now Virtual Agent app. If you install the Now Virtual Agent production bot, it will stay up-to-date on all the changes you make.

## Procedure

1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Settings**.

2.  In **General Settings** under **Channels and integrations**, select **View All**.

    The Channels and integrations page opens.

3.  Under the Available Channels section in the Microsoft Teams tile, select **Add Integrations**.

    **Note:** The **Add Integrations** drop-down menu is available only after installing the Conversational Integration with Microsoft Teams plugin \(sn\_va\_teams\) on your ServiceNow instance.

    \[Omitted image "add-msteams-integ.png"\] Alt text: Microsoft Teams Add Integrations drop-down menu, with Integrate with ServiceNow Virtual Agent selected.

4.  From the **Add Integrations** drop-down menu, select **Integrate with ServiceNow Virtual Agent**.

5.  In the Microsoft Pick an account screen, select a Microsoft Teams account that you would like to use for the integration.

    \[Omitted image "pick-msteams-account.png"\] Alt text: Microsoft Teams account integration selection dialog box.

6.  Log in to the selected Microsoft Teams account.

7.  In the ServiceNow Virtual Agent screen, select **Accept** to accept the permissions for the app. \[Omitted image "va-teams-permissions.png"\] Alt text: Logging into the Microsoft Teams account to integrate with your Now Virtual Agent requires you to accept the requested permissions.

8.  If the selected tenant has already been assigned to Virtual Agent, you must first uninstall from the previously associated instance.

    **Note:** If your Microsoft Teams tenant is already associated with another ServiceNow instance. If you intend to associate it with a new instance, then you're asked to contact the administrator to first uninstall it from the previously associated instance. For more information, see [Override Microsoft Teams integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/override-msteams-install.md).

    \[Omitted image "msteams-new-proceed-uninstall.png"\] Alt text: Microsoft Teams integration tenant association removal message.

    Installation starts in the background. After the installation completes, a message confirms that you successfully installed the Now Virtual Agent integration for Microsoft Teams.

    \[Omitted image "msteams-install-success.png"\] Alt text: Message indicating successful installation of the ServiceNow Virtual Agent integration for Microsoft Teams.

9.  Select **Go to Microsoft Teams** to manage your Microsoft Teams app.

10. Select **Continue to manage channels and integrations** to manage the integration on your ServiceNow instance.

    The Microsoft Teams application appears in the list of integrations.


## What to do next

If you would like to integrate your ServiceNow® instance with another Microsoft Teams bot, select the Add Integration for ServiceNow® Virtual Agent icon against the ServiceNow® Virtual Agent bot or select the **Add integration** drop-down menu on the Manage Microsoft Teams channel page.

\[Omitted image "add-integration-icon.png"\] Alt text: Manage Microsoft Teams channel view in Conversational Interfaces general settings. The Add integration for ServiceNow Virtual Agent icon and the Integrate with ServiceNow Virtual Agent add integration selection are highlighted.

.

For more information, see [Manage the ServiceNow Virtual Agent integration with Microsoft Teams](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/configure-va-teams.md).

-   **[Integrating Virtual Agent with Microsoft Teams using the self-configured bot](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/va-integ-teams-self-configured-bot.md)**  
You can integrate Virtual Agent with Microsoft Teams by configuring your own bots. The self-configured method provides another way for customers to enable the integration without installing the default Now Virtual Agent app that is published on the Microsoft Store. Unlike the pre-published app, the self-configured bot bypasses the collaboration proxy architecture.

**Parent Topic:**[Integrate Virtual Agent with Microsoft Teams](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/va-integ-msteams.md)

