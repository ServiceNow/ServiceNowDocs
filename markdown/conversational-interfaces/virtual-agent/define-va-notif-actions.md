---
title: Define Virtual Agent notification actions
description: Create the actions for a Virtual Agent chat or messaging channel to send actionable notifications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/virtual-agent/define-va-notif-actions.html
release: australia
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2026-12-03"
reading_time_minutes: 3
breadcrumb: [Configuring Virtual Agent notifications, Configure, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Define Virtual Agent notification actions

Create the actions for a Virtual Agent chat or messaging channel to send actionable notifications.

## Before you begin

-   An action requires an associated, published \(active\) Virtual Agent topic, a Scriptable action, or a Flow action which can perform the action represented by a button in the notification, such as talk to an agent \(live agent support\) or bot feedback \(Virtual Agent feedback\). Consider working with your topic authors to determine the appropriate topics and corresponding actions. For more information about designing the Virtual Agent topics, see [Getting started with the Asset library in Assistant Designer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/conversation-designer-virtual-agent.md).

    **Note:** Scriptable actions and Flow actions are asynchronous and are executed when you select the action without a Virtual Agent topic. You can either select an existing flow or coordinate with the flow authors to send actionable notifications.

-   Role required: virtual\_agent\_admin or admin

## Procedure

1.  Navigate to **All** &gt; **System Notification** &gt; **Provider** &gt; **Notifications**.

2.  Select the notification for which you're defining actions.

3.  Navigate to the **Notification Action - Virtual Agents** related list and select **New Provider Action**.

    \[Omitted image "new-provider-action.png"\] Alt text: New Provider Action button highlighted in the Notification Action - Virtual Agents tab of a notification record.

4.  Select a notification action, for example, Virtual Agent.

5.  In the form, fill in the fields to define the notification actions.

    **Note:** Fields available depends on the notification action you selected.

<table id="table_gft_nvp_2jb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the notification action. For example, Talk to an agent.

</td></tr><tr><td>

Notification

</td><td>

Notification that is associated with the action. This field is populated automatically with the notification that you created.

</td></tr><tr><td>

Application

</td><td>

Application scope of the notification content.

</td></tr><tr><td>

Active

</td><td>

Option to activate the notification content.

</td></tr><tr><td>

Model Type

</td><td>

Type of actions that are configured. For example, NLU/Keyword topic or LLM topic. If a user selects LLM, the action is sent to an LLM Virtual Agent. If NLU is selected, the action is only for an NLU-enabled Virtual Agent.

</td></tr><tr><td>

Topic

</td><td>

Virtual Agent topic that handles this notification action.**Note:** Virtual Agent Pro is required to send a topic with actionable notification.

</td></tr><tr><td>

Async

</td><td>

Option to enable the action execution without blocking the current request.Both Script and Flow actions in Virtual Agent are asynchronous.

</td></tr><tr class="sub-head"><td class="sub-head" colspan="2">

Choose Flow or Action

</td></tr><tr><td>

Flow

</td><td>

Flow to trigger the sequence of the notification action. **Note:**

-   You can't choose the flow if you provided the action.
-   The Flow field appears only when you select Flow notification action.
-   The Flow Action is available only for Virtual Agent Pro users.


</td></tr><tr><td>

Action

</td><td>

Action to use the correct table and field configuration for the notification action.**Note:**

-   You can't choose the action if you provided the Flow.
-   The Action field appears only when you select the Flow notification action.
-   The Flow Action is available only for Virtual Agent Pro users.


</td></tr><tr><td class="sub-head" colspan="2">

Inputs

</td></tr><tr><td>

Script

</td><td>

Script to pass inputs to a flow action.This Script field appears when you select the Flow notification action.

</td></tr><tr><td>

Acknowledgment Response

</td><td>

Response in acknowledgment of the flow or action.

</td></tr><tr><td>

Script

</td><td>

Script to execute the notification action.The script field is available only when you select Scriptable notification action.

 **Note:** The Scriptable Action is available only for Virtual Agent Pro users.

</td></tr></tbody>
</table>6.  Select **Submit**.

7.  To define another action for the notification, repeat steps 3 through 5.


## What to do next

[Define link actions to notification content](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/define-va-notif-link-actions.md).

**Parent Topic:**[Configuring Virtual Agent notifications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/configuring-va-notifications.md)

