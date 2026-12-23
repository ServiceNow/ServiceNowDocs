---
title: Enable synchronous mode on the secondary ServiceNow Virtual Agent instance
description: Enable synchronous mode on the secondary ServiceNow Virtual Agent instance to use ServiceNow Virtual Agent as a secondary bot with Virtual Agent Bot Interconnect.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/conversational-interfaces/virtual-agent/enable-sync-mode-secondary-sn-bot.html
release: zurich
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 1
breadcrumb: [Synchronous or asynchronous mode, Using ServiceNow Virtual Agent as a secondary bot with Virtual Agent Bot Interconnect, Using Virtual Agent Bot Interconnect in your configuration, Build and deploy, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Enable synchronous mode on the secondary ServiceNow Virtual Agent instance

Enable synchronous mode on the secondary ServiceNow Virtual Agent instance to use ServiceNow® Virtual Agent as a secondary bot with Virtual Agent Bot Interconnect.

## Before you begin

**Note:** ServiceNow Otto capabilities are supported only in asynchronous mode. For more information, see [Enable asynchronous mode on the secondary ServiceNow Virtual Agent instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/enable-async-mode-secondary-sn-bot.md).

Role required: admin

## Procedure

1.  On the secondary instance, navigate to **All**, and then enter `sys_cs_channel.list` in the navigation filter.

2.  Select the Bot to Bot record.

3.  Select the **Synchronous** check box.

4.  Click **Update**.


**Parent Topic:**[Use ServiceNow Virtual Agent as a secondary bot in synchronous or asynchronous mode](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/use-servicenow-virtual-agent-as-a-secondary-bot-in-synchronous-or-asynchronous-mode_0.md)

