---
title: Configure the Create Work Order AI Agent for the ServiceNow Otto Virtual Agent
description: Configure the Create Work Order AI agent to appear in the ServiceNow Otto Virtual Agent on the ServiceNow Agent mobile application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/configure-create-work-order-ai-agent.html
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

# Configure the Create Work Order AI Agent for the ServiceNow Otto Virtual Agent

Configure the Create Work Order AI agent to appear in the ServiceNow Otto® Virtual Agent on the ServiceNow Agent mobile application.

## Before you begin

The ServiceNow Otto Virtual Agent for FSM assistant must be active. It is inactive after a first install and does not appear in the Otto chat assistants list until it is active. Verify that it shows **Active** under **All** &gt; **Assistant Designer** &gt; **Assistants**. For more information, see [Create an Assistant for Field Service Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/mobile-experience-for-field-service-management-glide-family/activate-virtual-agent-for-field-service-management.md).

Role required: wm\_admin and sn\_aia.admin

## About this task

The Create Work Order AI agent allows users to create work orders in the ServiceNow Agent mobile application using ServiceNow Otto® Virtual Agent. The Create Work Order AI agent must be configured to appear in the ServiceNow Agent mobile application.

The Create work order AI agent is inactive after a first install. Upgraded instances keep their current settings. In the ServiceNow Otto® panel, users reach the agent through the Create a work order agentic workflow instead. For more information, see [Configure the Create work order AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/configure-the-create-work-order-agentic-workflow.md).

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Home**.

2.  Select **Agentic solutions**, select **AI Agents**, then select **Create work order**.

3.  Select **Activate**.

4.  In **Channels**, turn on **Otto chat assistants**.

5.  Select **ServiceNow Otto Virtual Agent for FSM**.

6.  Select **Save**.


## Result

The Create Work Order AI agent will appear in the ServiceNow Agent mobile application. The agent can be triggered by asking ServiceNow Otto® to create a work order, or by selecting the Create Work Order button. For more information, see [Create a work order on ServiceNow Agent using ServiceNow Otto for Field Service Management \(FSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/create-work-order-mobile-now-assist-fsm.md).

