---
title: Make the Request care team assistance workflow available in the chat assistant
description: Add the Care Team Operations AI Chat Assistant as a channel for the Request care team assistance agentic workflow so that care team members can start the workflow from the assistant.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/healthcare-operations-core/hco-otto-connect-workflow-assistant.html
release: brazil
product: Healthcare Operations Core
classification: healthcare-operations-core
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
keywords: [agentic workflow channels, Care Team Operations]
breadcrumb: [Configure agentic workflows, Configure, Healthcare Operations Core, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Make the Request care team assistance workflow available in the chat assistant

Add the Care Team Operations AI Chat Assistant as a channel for the Request care team assistance agentic workflow so that care team members can start the workflow from the assistant.

## Before you begin

Role required: sn\_aia.admin

Complete [Activate the Request care team assistance agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-otto-activate-workflow.md) and [Activate the Care Team Operations AI Chat Assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-otto-activate-cto-chat-assistant.md).

## About this task

Connect the assistant to the workflow only. The workflow includes the case intake and case creation AI agents, so they become available in the assistant with it. You don't need to add the assistant to each agent.

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.

2.  On the **Agentic workflows** tab, select **Request care team assistance**.

3.  Go to **Channels**.

4.  Turn on the **Otto chat assistants** toggle switch.

5.  In the list of chat assistants, select **Care Team Operations AI Chat Assistant**.

    The list shows the active assistants from Assistant Designer. If the assistant isn't in the list, make sure that it's active.

6.  Select **Save**.


## Result

The workflow is added to the Care Team Operations AI Chat Assistant as an asset. To check, open the assistant in Assistant Designer and go to **Information sources**. Care team members can now start the workflow from the assistant in Care Team Portal.

## What to do next

[Promote the Request care team assistance workflow in Care Team Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-otto-promote-workflow.md)

**Related topics**  


[Select channels for an agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/channels-access-aw-new.md)

[Add assets to a chat assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/add-assets.md)

