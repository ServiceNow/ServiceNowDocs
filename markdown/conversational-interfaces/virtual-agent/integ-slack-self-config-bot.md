---
title: Integrate ServiceNow instance with Self-configured bot
description: Add the Self-configured bot to your ServiceNow instance to complete the integration with Slack.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/yokohama/conversational-interfaces/virtual-agent/integ-slack-self-config-bot.html
release: yokohama
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2025-01-30"
reading_time_minutes: 2
keywords: [Self-configured bot, Slack, Virtual Agent, Channel, Integration]
breadcrumb: [Integrating a Self-configured bot with Slack workspace, Integrating Virtual Agent with Slack, Integrating Virtual Agent with messaging apps, Integrating Virtual Agent with other channels, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Integrate ServiceNow instance with Self-configured bot

Add the Self-configured bot to your ServiceNow instance to complete the integration with Slack.

## Before you begin

Role required: virtual\_agent\_admin or admin and Slack workspace admin

This installation requires a ServiceNow instance other than the one integrated with the production bot to integrate one bot \(of the multiple bots\) with a single Slack workspace.

**Note:** The ServiceNow instance that you will use to integrate the Self-configured bot with a single Slack workspace must not be an instance that you have used for integrating the ServiceNow Virtual Agent.

Ensure that you created a bot on the Slack workspace and fetched the bot details to complete the integration. For more information, see [Create a bot in Slack](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/create-self-config-bot-slack.md).

Fetch the Name of the bot, Team ID, Signing Secret, and Access Token details for your bot created in Slack. For more information, see [Retrieve bot details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/setup-slack-bot-snow.md). Use this information when setting up the bot in your ServiceNow instance.

## Procedure

1.  As a ServiceNow admin, set up the bot on the ServiceNow instance in the global scope.

    **Note:** The virtual\_agent\_admin can install bots with multiple instances or bots apart from the production bot in the ServiceNow instance and avail all the features of Virtual Agent and also have the flexibility to integrate one of the multiple ServiceNow instances with a bot on a single Slack workspace.

    1.  Log in to your ServiceNow instance and navigate to **All** &gt; **Conversational Interfaces** &gt; **Settings**.

    2.  In **General Settings** under **Channels and integrations**, select **View All**.

        The Channels and integrations page opens.

    3.  Under the Available Channels section in the Slack tile, select **Add Integrations** and select **Integrate with Self-configured bot**.

        \[Omitted image "add-slack-self-integ.png"\] Alt text: Slack Add integration dropdown. The Integrate with Self-configured bot option is highlighted.

        **Note:** The **Add Integrations** button is available only after installing the Conversational Integration with Slack plugin \(sn\_va\_slack\) on your ServiceNow instance. For more information about getting the plugin installed, see [Install the Conversational Integration with Slack](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/install-slack-from-store.md).

    4.  In the Integrate Slack with self-configured bot page, provide the following details that you made a note while creating the Slack bot and select **Submit**.

        -   **Name of the bot**
        -   **Team ID**
        -   **Signing Secret**
        -   **Access Token**
        For more information, see [Retrieve bot details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/setup-slack-bot-snow.md).

        \[Omitted image "slack-self-bot-integ.png"\] Alt text: To integrate Slack, provide the bot name, Team ID, Signing Secret, and Access Token.

        **Note:** For each additional ServiceNow instance to be integrated, repeat steps 1 and 2.

        If you would like to integrate your ServiceNow instance with another Slack bot, select the Plus icon against the Self-configured bot or select the **Add integration** button on the Manage Slack channel page and select **Integrate with Self-configured bot**.

        \[Omitted image "add-self-config-integ-slck.png"\] Alt text: Manage Slack channel view in Conversational Interfaces general settings. The Add integration for self-configured bot button and Integrate with Self-configured bot option in the Add integration dropdown are highlighted.

        You will receive a message that the installation is successful.


**Parent Topic:**[Integrating a Self-configured bot with Slack workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/va-integ-single-slack.md)

