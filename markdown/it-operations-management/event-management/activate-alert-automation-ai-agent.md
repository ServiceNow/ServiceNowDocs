---
title: Activate the Alert automation AI agent
description: Activate the Alert automation AI agent and its Create alert automation workflow, so that users can create alert automations with the agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/event-management/activate-alert-automation-ai-agent.html
release: brazil
product: Event Management
classification: event-management
topic_type: task
last_updated: "2026-11-29"
reading_time_minutes: 1
keywords: [Alert automation AI agent, activate AI agent, Create alert automation workflow]
breadcrumb: [Alert automation in SOW for ITOM, Configure, Event Management, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Activate the Alert automation AI agent

Activate the Alert automation AI agent and its Create alert automation workflow, so that users can create alert automations with the agent.

## Before you begin

The application scope must be set to AI Agents for AIOps. In any other scope, the workflow and agent records are read-only.

Role required: admin

## About this task

The Alert automation AI agent and its Create alert automation workflow are deactivated by default. Users cannot create alert automations with the agent until an administrator activates them.

## Procedure

1.  Open AI Agent Studio.

2.  In the navigation menu, select **Agentic solutions**, and then select the **Agentic workflows** tab.

3.  Open the **Create alert automation** workflow.

4.  Select **Activate**.

    The workflow status changes to Active.

5.  In the **Channels** section, turn on the **Otto panel** option if it is off.

6.  Open the **Alert Automation AI Agent** agent, and then select **Activate**.

    The agent status changes to Active.

7.  Promote the Create alert automation workflow.

    A promoted workflow appears as a suggested prompt in the Otto panel.

    1.  Open Assistant Designer.

    2.  Select the **Asset library** tab, and then select the **Agentic workflows** tab.

    3.  For **Create alert automation**, open the actions menu, and then select **Visibility** &gt; **Promoted**.


## Result

The agent and the workflow are active. Users with the evt\_mgmt\_admin or evt\_team\_operator role can create alert automations with the agent in the Otto panel.

## What to do next

To learn what the agent does, see [Alert automation AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aiops-alert-automation-ai-agent.md).

