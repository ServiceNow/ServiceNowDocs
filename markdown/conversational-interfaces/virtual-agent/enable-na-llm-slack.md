---
title: Enable Now Assist in Virtual Agent for Slack
description: Enable the large language model \(LLM\)-based conversational experience with Now Assist in your Virtual Agent integrated with Slack.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/yokohama/conversational-interfaces/virtual-agent/enable-na-llm-slack.html
release: yokohama
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 1
breadcrumb: [Using Now Assist in Virtual Agent conversations with Slack, Integrating Virtual Agent with Slack, Integrating Virtual Agent with messaging apps, Integrating Virtual Agent with other channels, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Enable Now Assist in Virtual Agent for Slack

Enable the large language model \(LLM\)-based conversational experience with Now Assist in your Virtual Agent integrated with Slack.

## Before you begin

Ensure that you enable AI Search to have Now Assist conversations using the Now LLM Service. For more information about enabling AI Search, see [Enable AI Search for Next Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/platform-administration/enable-ais-next-exp-app.md).

Role required: admin

## Procedure

1.  Log in to your ServiceNow instance and navigate to the Now Assist Features page through one of the following navigation paths:

    -   **All** &gt; **Now Assist Admin** &gt; **Now Assist Features**.
    -   **All** &gt; **Now Assist Admin** &gt; **Features**.
2.  From the Now Assist Features page, select **Platform**.

3.  On the Now Assist skills for Platform page, select **View details**.

4.  On the Conversational experience page, select **Set up Now Assist in Virtual Agent**.

    You're directed to the Assistants page to select the Virtual Agent. For example, the **Now Assist in Virtual Agent \(default\)**.

5.  Select a Virtual Agent of your choice.

    \[Omitted image "assistants-na-va.png"\] Alt text: Select a Virtual Agent that has Now Assist enabled to proceed with LLM capabilities.

    **Note:** Verify that the Virtual Agent you choose is integrated with the Slack workspace before selecting.

6.  On the bot page, navigate to **Display experience** &gt; **Channels** from the pane.

7.  Select the channels to integrate with the Now Assist in Virtual Agent.

    \[Omitted image "choose-channels-for-LLM.png"\] Alt text: Select the Slack channels for LLM conversational experience with Now Assist.

8.  On the bot page, navigate to **Chat experience** &gt; **Chat experience** from the pane.

9.  Scroll down to the Response streaming section and select the **Allow response streaming** check box.

    \[Omitted image "choose-response-streaming-for-slack.png"\] Alt text: Select Allow response streaming check box in the Response streaming section.

    **Important:** In the Now Assist Search Results Output Type \[now\_assist\_va\_search\_results\_output\_type\] table, set the **Streaming Ready** field value to `true` for Slack.\[Omitted image "choose-response-streaming-for-slack-true.png"\] Alt text: Set the Streaming Ready field value to true for Slack.

10. Select **Save and Continue**.


**Parent Topic:**[Using Now Assist in Virtual Agent conversations with Slack](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/na-va-llm-slack.md)

