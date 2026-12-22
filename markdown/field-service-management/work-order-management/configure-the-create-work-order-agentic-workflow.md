---
title: Configure the Create work order AI agent
description: Activate the Create work order AI agent and the Create a work order agentic workflow, and add the workflow to the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/configure-the-create-work-order-agentic-workflow.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 1
breadcrumb: [Configure ServiceNow Otto for Field Service Management \(FSM\), Set up work orders and tasks, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the Create work order AI agent

Activate the Create work order AI agent and the Create a work order agentic workflow, and add the workflow to the ServiceNow Otto® panel.

## Before you begin

The ServiceNow Otto® panel must be turned on for the instance. For more information, see [Activate the ServiceNow Otto panel standard chat](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-now-assist-panel.md).

Role required: wm\_adminand sn\_aia.admin

## About this task

Starting with the December 2026 release, the Create work order AI agent and the Create a work order agentic workflow are inactive after a first install. Turn on the agent first, then the workflow. Turning on the workflow does not turn on the agent. Upgraded instances keep their current settings.

In the ServiceNow Otto® panel, users reach the Create work order AI agent through the Create a work order agentic workflow. The agent does not need the ServiceNow Otto® panel channel switch configured separately.

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Home**.

2.  In the application picker, select **Field Service Management AI agent collection**.

3.  Select **Agentic solutions**, select **AI Agents**, then select **Create work order**.

4.  Select **Activate** to turn on the Create work order AI agent.

5.  Select **Agentic solutions**, select **Agentic workflows**, then select **Create a work order**.

6.  Select **Activate** to turn on the Create a work order agentic workflow.

7.  In **Channels**, turn on **Otto panel**.

8.  Select **Save**.


## Result

The Create a work order agentic workflow appears in the ServiceNow Otto® panel. Users can trigger it by asking ServiceNow Otto® to create a work order. For more information, see [Create a work order using ServiceNow Otto for Field Service Management \(FSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/create-work-order-now-assist-fsm.md).

