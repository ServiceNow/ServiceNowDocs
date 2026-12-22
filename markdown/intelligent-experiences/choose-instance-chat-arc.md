---
title: Select the ServiceNow instance for a chat
description: Select which connected ServiceNow instance a chat works on before you send the first message, so that every ServiceNow action in the chat goes to that instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/choose-instance-chat-arc.html
release: australia
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [instance picker, Instance for this chat, chat instance, secondary instance]
breadcrumb: [Primary and secondary instances in Arc, Use, ServiceNow Arc, Enable AI experiences]
---

# Select the ServiceNow instance for a chat

Select which connected ServiceNow instance a chat works on before you send the first message, so that every ServiceNow action in the chat goes to that instance.

## Before you begin

At least one secondary instance must be connected. For more information, see [Add a secondary ServiceNow instance](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/add-secondary-instance-arc.md).

Role required: sn\_app\_arc.user

## Procedure

1.  Start a new chat.

2.  Before you send the first message, select the add icon in the message box, select **ServiceNow**, and then select an instance under **Instance for this chat**.

    The list shows every connected instance with its role, **Primary** or **Secondary**, and its status.

3.  Enter your request and select the send icon.


## Result

Every ServiceNow action in the chat goes to the instance you selected. If you select a different instance under **Instance for this chat** after the chat starts, Arc opens a new chat on that instance.

## What to do next

To add, reconnect, or disconnect an instance, select **Manage instances** at the bottom of the instance list. For more information, see [Manage your ServiceNow instances in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/manage-servicenow-instances-arc.md).

**Parent Topic:**[Primary and secondary instances in Arc](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/multiple-servicenow-instances-arc.md)

