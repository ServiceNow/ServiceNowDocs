---
title: Enable premium chat experience
description: Enable premium chat experience in messaging apps to support generative AI skills across multiple provider channels.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/virtual-agent/va-api-enable-premium-chat.html
release: australia
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 1
keywords: [enable premium chat]
breadcrumb: [Activate ServiceNow Otto for Virtual Agent for Microsoft Teams, Install, Conversational Integration with Microsoft Teams, Integrate VA with messaging apps, Integrate VA with other channels, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Enable premium chat experience

Enable premium chat experience in messaging apps to support generative AI skills across multiple provider channels.

## Before you begin

Role required: virtual\_agent\_admin or admin

Complete the set-up steps before enabling premium chat. See [Prerequisites for premium chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/now-assist-in-virtual-agent/premium-chat-prereqs.md).

**Important:** Premium chat is currently available for Microsoft Teams messaging app only. Standard chat is available for all other apps.

Premium chat is open to instances that pass ServiceNow's readiness checks. When your instance qualifies, the option appears automatically. Depending on the assistant type and display experience, new users may have only premium chat. Existing users decide whether to opt in when they're eligible.

**Tip:** There is a possible delay for premium chat to appear as an option on your instance. Remember to refresh your browser to view the option to opt in to the premium chat experience.

## Procedure

1.  On the instance, navigate to **All** &gt; **Conversational Interfaces** &gt; **Channels and Integrations**.

    Various messaging channels are displayed.

2.  From **Available Channels**, select the preferred channel plugin to install it.

    You're redirected to the ServiceNow Store.

3.  Select the installed messaging channel to **Add Integrations** and follow the integration steps.

    For more information about integrating Virtual Agent with messaging apps, see [Integrating Virtual Agent with messaging apps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/va-integration-messaging-apps.md).

    See [Integrate Virtual Agent with Microsoft Teams](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/va-integ-msteams.md) to learn about Virtual Agent integration with the Microsoft Teams application.

4.  After the channel's plugin is installed and configured, navigate to **All** &gt; **Conversational Interfaces** &gt; **Assistant Designer**.

5.  Select the Virtual Agent you want to select a chat experience for.

    The Assistant Designer page also provides an option to create an assistant. We can then add channels on **Display experiences** page.

6.  Select the **Edit** option.

7.  Under **Settings**, select **Display experiences** &gt; **Channels**.

8.  Select **Add channel**.

    The modal **Add chat experience** displays.\[Omitted image "select-premium-standard-channels.png"\] Alt text: Add a chat experience

9.  Toggle between standard and premium chat options to select one.


**Parent Topic:**[Activate ServiceNow Otto for Virtual Agent for Microsoft Teams](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/activate-na-va-msteams.md)

