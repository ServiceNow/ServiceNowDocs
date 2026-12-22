---
title: Configure the Generate closure notes UI action
description: Configure the Generate closure notes UI action to enable agents to generate work order task closure summaries in the ServiceNow Otto for Field Service Management \(FSM\) application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/configure-close-ui-actions.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure ServiceNow Otto for Field Service Management \(FSM\), Set up work orders and tasks, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the Generate closure notes UI action

Configure the Generate closure notes UI action to enable agents to generate work order task closure summaries in the ServiceNow Otto for Field Service Management \(FSM\) application.

## Before you begin

Role required: admin

Application scope: ServiceNow Otto for Field Service Management

## About this task

The Field Service Management application includes Close complete and Close incomplete parameter screens that agents can use to close work order tasks.

The ServiceNow Otto for FSM application includes AI functionality that agents can use to generate work order task closure summaries. The actions required to generate closure summaries are inactive by default. Activate them to make them available to agents.

## Procedure

1.  Activate the Generate closure notes UI action for the Close complete screen.

    1.  Navigate to **All** &gt; **System Mobile** &gt; **Screens**.

    2.  Filter the list to display **Close** in the **Name** field.

    3.  Select the Close complete screen.

    4.  Select the **Actions** tab.

    5.  Select the **gen\_ai\_user\_action\_close\_complete** action.

    6.  Select the **Active** check box.

    7.  Select **Update**.

2.  Activate the Generate closure notes UI action for the Close incomplete screen.

    1.  Navigate to **All** &gt; **System Mobile** &gt; **Screens**.

    2.  Filter the list to display **Close** in the **Name** field.

    3.  Select the Close incomplete screen.

    4.  Select the **Actions** tab.

    5.  Select the **gen\_ai\_user\_action\_close\_incomplete** action.

    6.  Select the **Active** check box.

    7.  Select **Update**.


## Result

The Generate closure notes UI action is now active. Agents can generate closure notes when closing work order tasks on the ServiceNow Agent application. Agents must review the AI-generated closure notes for accuracy before submitting.

For more information about generating closure notes, see [Generate work order task closure summaries in ServiceNow Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/close-wo-wot-mobile.md).

## What to do next

If you activate UI actions to generate closure notes using ServiceNow Otto for Field Service Management \(FSM\), the work order task form might display duplicate buttons. You can deactivate the base UI buttons to only display the ServiceNow Otto for Field Service Management \(FSM\) buttons. For more information, see [Deactivate closure buttons on work order tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/deactivate-close-buttons-wots.md).

