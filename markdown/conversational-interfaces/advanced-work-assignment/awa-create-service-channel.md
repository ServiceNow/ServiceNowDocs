---
title: Create or configure a service channel
description: Create or configure a service channel to define which work items Advanced Work Assignment \(AWA\) routes to agents and how much agent capacity those items use.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/advanced-work-assignment/awa-create-service-channel.html
release: australia
product: Advanced Work Assignment
classification: advanced-work-assignment
topic_type: task
last_updated: "2026-12-13"
reading_time_minutes: 9
breadcrumb: [Configure, Advanced Work Assignment, Manage people and work, Conversational Interfaces]
category: translation-type:source
---

# Create or configure a service channel

Create or configure a service channel to define which work items Advanced Work Assignment \(AWA\) routes to agents and how much agent capacity those items use.

## Before you begin

Role required: awa\_admin or admin

## About this task

You can specify additional conditions to perform these actions:

-   Filter the work items that are handled in the channel.
-   Change the agent capacity \(workload\) for the channel.
-   Set the inbox layouts that your agents use in Workspace.
-   View associated work item queues.

If you activate the corresponding plugins or install the corresponding store applications, AWA provides base system channels for these services:

-   Cases plugin \(com.snc\_csm.awa\)
-   Chats plugin \(com.glide.interaction.awa\)
-   Chats - Asynchronous plugin \(com.glide.interaction.awa\)
-   Conversational Integration with Facebook Messenger application \(sn\_va\_fb\_messenger\)
-   Incidents plugin \(com.snc.incident.awa\)
-   Conversational Integration with LINE application \(sn\_va\_line\)
-   Walk-up interactions plugin \(com.snc.walkup\)
-   Conversational Integration with WhatsApp \(powered by Twilio\) application \(sn\_va\_whatsapp\_twi\)

For each channel, you can change certain default settings, such as the default capacity \(workload\) for agents. You can also use the related lists to perform these actions:

-   Review associated queues.
-   Define the associated inbox layouts \(work item cards\) that are displayed in Workspace.
-   Override the agent capacity value.

You can also create a service channel record from the Service Channel module, but you must [create a queue](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/advanced-work-assignment/awa-create-queue.md), [assignment rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/advanced-work-assignment/awa-create-assignment-rule.md), and [eligible assignment pool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/advanced-work-assignment/awa-specify-assignment-eligibility.md) to route work through the service channel. For more information, see [Set up a custom service channel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/advanced-work-assignment/setup-custom-channel.md).

AWA supports routing of task-based and interaction-based tables, and of non-task and non-interaction tables such as Lead, Opportunity, Quote, and Order. Before configuring a service channel for one of these tables, ensure that the table has a corresponding record in the Document Type \[awa\_document\_type\] table.

## Procedure

1.  Navigate to the service channel settings through one of the following navigation paths:

    -   **All** &gt; **Advanced Work Assignment** &gt; **Home**.

        In the Essential settings section, select **Set up service channels**.

    -   **All** &gt; **Advanced Work Assignment** &gt; **Service Channels**.
2.  Choose a situation.

    -   To create a service channel, select **New**.
    -   To update a service channel, select the service channel record that you want to update.
3.  On the form, fill in the fields.

<table id="table_m12_pyk_t2b"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the selected base system service channel to be configured:

-   Chat
-   Chat - Asynchronous
-   Case
-   Facebook Messenger
-   Incident
-   Line
-   Walk-up
-   WhatsApp
 For custom service channels routing non-task and non-interaction tables, enter a descriptive name.

</td></tr><tr><td>

Inbox order

</td><td>

Order in which channel items appear in the agent inbox.

</td></tr><tr><td>

Application

</td><td>

Name of the application.

-   Chat: Global
-   Chat - Asynchronous: Global
-   Case: Advanced Work Assignment for CSM
-   Facebook Messenger: Conversational Integration with Facebook Messenger
-   Incident: Advanced Work Assignment for Incidents
-   Line: Conversational Integration with LINE
-   Walk-up: Walk-up Experience
-   WhatsApp: Conversational Integration with WhatsApp \(powered by Twilio\)


</td></tr><tr><td>

Active

</td><td>

Option for activating the service channel. When you select this option, the associated queues for the service channel can start accepting work items.

</td></tr><tr><td>

Short description

</td><td>

Brief description of the service channel:

-   Chat: Live Agent Chat Interactions
-   Chat - Asynchronous: Asynchronous Live Agent Chat Interactions
-   Case: Cases for Agents
-   Facebook Messenger: Live Agent Facebook Messenger Interactions
-   Incident: Incidents for Agents
-   Line: Live Agent LINE Interactions
-   Walk-up: Walk-up interactions for agents to work on
-   WhatsApp: Live Agent WhatsApp Interactions


</td></tr><tr><td>

Table

</td><td>

Table that stores the service channel records. AWA supports task-based and interaction-based tables, and these non-task and non-interaction tables: Lead, Opportunity, Quote, and Order \(including extensions of these tables\). To route a non-task or non-interaction table, the table must have a corresponding record in the Document Type \[awa\_document\_type\] table.

</td></tr><tr><td>

Advanced condition

</td><td>

Additional conditions that filter the work items handled in the channel, when this option is turned on. For example:

-   Chat: **\[Type\] \[is\] \[Chat\]**
-   Chat - Asynchronous: **\[Subtype\] \[is\] \[mweb\]**, **\[Type\] \[is\] \[Messaging\]**
-   Facebook Messenger: **\[Subtype\] \[is\] \[Facebook Messenger\]**
-   Line: **\[Subtype\] \[is\] \[Line\]**
-   Walk-up: **\[Type\] \[is\] \[Walk-up\]**
-   WhatsApp: **\[Subtype\] \[is\] \[WhatsApp\]**
 Follow these guidelines when you define service channel conditions so that AWA routes work items and calculates capacity as you expect.

 Build conditions from fields on the work item table. Conditions on interaction context variables, such as context.&lt;variable&gt;, don't match any records because AWA can't query the remote table that stores them. To filter on a context variable, add a custom field to the Interaction table, populate it from the variable with a business rule, and use that field in the condition.

 Dot-walked conditions, such as the language of the Opened for user, work only when the referenced record is a real table. AWA doesn't re-evaluate routing or capacity for work items already in the channel when a dot-walked value changes. Use dot-walked fields only for values that won't change while the interaction or task is open.

 Don't use the **Assigned to** field in either condition. AWA routes work only when the field is empty and sets it when work is accepted, so a condition on it is redundant or contradictory.

 For more details, see [KB article KB1577738](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1577738).

 If you create multiple service channels for the same table, make their conditions mutually exclusive so that each work item qualifies for only one channel. Otherwise, when AWA re-evaluates a work item that matches more than one channel, it can disqualify the item from one channel and cancel it with the **Disqualified from service channel** reason. The item might not be reassigned. For example, if a base Case channel and a Priority channel both match priority cases, exclude priority cases from the base channel's condition.

</td></tr><tr><td>

Assign to field

</td><td>

Field that references the user assigned to the item. In both Case and Interaction \(and most other tables\), this field is the **Assigned to** \(assigned\_to\) field. For non-task and non-interaction tables, verify that this field is correctly mapped to the field that stores the assigned user on that table.

</td></tr><tr><td>

Assignment group field

</td><td>

Field that references the assignment group assigned to the item. In most tables, this field is the **Assignment group** field.

</td></tr><tr><td>

Type

</td><td>

Indicator of whether a communication service channel is handled as a synchronous or asynchronous conversation channel. This field appears when you select **Interaction** in the **Table** field.

-   Chat
-   Phone
-   Messaging
-   Other


</td></tr><tr><td>

Log level

</td><td>

Amount of information recorded when AWA events are logged.

-   None: No information is logged.
-   Basic: Only basic information is logged.
-   Verbose: Detailed information, including record details and event details, is logged.
 This field appears if **Enable logging** is selected.

</td></tr><tr><td>

Inbox Alert Audio

</td><td>

Audible alert that sounds when a new item arrives in your inbox for this service channel. If you don’t specify an audio file, the default audio file sounds.

</td></tr><tr><td>

Message Alert Audio

</td><td>

Audible alert that sounds when a new message arrives in your conversation for this service channel. If you don’t specify an audio file, the default audio file sounds.

</td></tr><tr><td class="sub-head" colspan="2">

Capacity and Utilization

</td></tr><tr><td>

Default work item size

</td><td>

Amount of an agent's capacity that is used when this work item is assigned. The default is 1.

</td></tr><tr><td>

Default capacity

</td><td>

Number of items automatically assigned to agents \(pending overrides\).

-   Case: The default is 2.
-   Chat: The default is 4.
-   Chat - Asynchronous: The default is 4.
-   Facebook Messenger: The default is 4.
-   Incident: The default is 2.
-   Line: The default is 4.
-   Walk-up: The default is 1.
-   WhatsApp: The default is 4.
 For non-task and non-interaction tables, the default is 1.

</td></tr><tr><td>

Utilization condition

</td><td>

Condition that determines what constitutes an active item that counts toward agent workload or capacity. For example, the record state is New, Open, or Awaiting Info.

-   For Chat: The state is not Closed Complete or Closed Abandoned
-   For Chat - Asynchronous: The state is Closed Complete or Closed Abandoned
-   For Case: The state is New or Open
-   For Facebook Messenger: The state is New or Work in Progress
-   For Incident: The state is New, In Progress, or On Hold
-   For Line: The state is New or Work in Progress
-   For Walk-up: The state is not On Hold, Closed Complete, or Closed Abandoned
-   For WhatsApp: The state is New or Work in Progress
 For non-task and non-interaction tables, define a utilization condition appropriate for the record states used by that table.

 Follow these guidelines when you define service channel conditions so that AWA routes work items and calculates capacity as you expect.

 Build conditions from fields on the work item table. Conditions on interaction context variables, such as context.&lt;variable&gt;, don't match any records because AWA can't query the remote table that stores them. To filter on a context variable, add a custom field to the Interaction table, populate it from the variable with a business rule, and use that field in the condition.

</td></tr><tr><td class="sub-head" colspan="2">

Logging

</td></tr><tr><td>

Enable logging

</td><td>

Option to record information in the syslog\_awa table when AWA events are logged. Specify the level of detail to be recorded in the **Log level** field.

</td></tr><tr><td>

Stop logging at

</td><td>

Date and time that logging should stop. This field appears if **Enable logging** is selected.

</td></tr></tbody>
</table>4.  Select **Submit** or **Update**.

    The channel is added to or updated in the Service Channels \[awa\_service\_channel\] table.


## What to do next

For service channels that use history-based affinity routing, AWA reads the **Assign to field** value from the service channel configuration to determine prior agent assignments. If the **Assign to field** value isn't configured on the service channel, AWA defaults to the assigned\_to field. This applies to all table types, including non-task and non-interaction tables.

-   [Override the agent capacity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/advanced-work-assignment/awa-change-agent-capacity.md) for selected agents or groups.
-   [Create or modify an inbox layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/advanced-work-assignment/awa-modify-inbox-layout.md) for the service channel.
-   [Configure agent assignment rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/advanced-work-assignment/awa-create-assignment-rule.md) for the channel.
-   [Define agent pools eligible for assignment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/advanced-work-assignment/awa-specify-assignment-eligibility.md).
-   [Create or modify a work item queue](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/advanced-work-assignment/awa-create-queue.md) for the channel.
-   [Create or modify a work item size override](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/advanced-work-assignment/awa-modify-work-item-size.md) for the channel.

