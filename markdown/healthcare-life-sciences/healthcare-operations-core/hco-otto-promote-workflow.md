---
title: Promote the Request care team assistance workflow in Care Team Portal
description: Promote the Request care team assistance workflow so that care team members see it as a card when they open the assistant in Care Team Portal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/healthcare-operations-core/hco-otto-promote-workflow.html
release: brazil
product: Healthcare Operations Core
classification: healthcare-operations-core
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
keywords: [promote agentic workflow, Care Team Operations]
breadcrumb: [Configure agentic workflows, Configure, Healthcare Operations Core, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Promote the Request care team assistance workflow in Care Team Portal

Promote the Request care team assistance workflow so that care team members see it as a card when they open the assistant in Care Team Portal.

## Before you begin

Role required: admin

Complete [Make the Request care team assistance workflow available in the chat assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-otto-connect-workflow-assistant.md).

## About this task

This task is optional. Without it, care team members can still start the workflow by describing their request to the assistant.

## Procedure

1.  Navigate to **All** &gt; **Assistant Designer**.

2.  On the **Assistants** tab, select **Edit** for **Care Team Operations AI Chat Assistant**.

3.  Go to **Information sources** &gt; **Suggestions** &gt; **Promoted Items**.

4.  Select **Add asset** and select **Request care team assistance**.

    Only assets that are already added to the assistant are available to promote.

5.  Select **Save**.


## Result

When care team members open the assistant in Care Team Portal, they see a card for Request care team assistance. They can select it to start the workflow.

**Related topics**  


[Edit a chat assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/edit-assistant.md)

