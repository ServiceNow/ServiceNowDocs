---
title: Activate the Request care team assistance agentic workflow
description: Activate the Request care team assistance agentic workflow so that care team members can use it to create care team cases.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/healthcare-life-sciences/healthcare-operations-core/hco-otto-activate-workflow.html
release: brazil
product: Healthcare Operations Core
classification: healthcare-operations-core
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
keywords: [activate agentic workflow, Care Team Operations]
breadcrumb: [Configure agentic workflows, Configure, Healthcare Operations Core, Healthcare Operations, Healthcare and Life Sciences]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Activate the Request care team assistance agentic workflow

Activate the Request care team assistance agentic workflow so that care team members can use it to create care team cases.

## Before you begin

Role required: sn\_aia.admin

Complete [Install ServiceNow Otto for Care Team Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-now-assist-install.md).

## About this task

**Important:** Beginning with the December 2026 release, this agentic workflow is turned OFF by default.

The workflow includes two AI agents: the Care team operations case intake AI agent and the Care team operations case creation AI agent. The agents also install inactive, but you don't need to activate them separately. Activating the workflow is enough.

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.

2.  Select the **Agentic workflows** tab.

3.  Select **Request care team assistance**.

    The node map opens. It shows the workflow and the AI agents and tools that it uses.

4.  Select **Activate**.

5.  Select **Save**.


## Result

The Request care team assistance agentic workflow is active. Care team members can't use it until you connect it to a chat assistant.

## What to do next

[Activate the Care Team Operations AI Chat Assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/healthcare-life-sciences/healthcare-operations-core/hco-otto-activate-cto-chat-assistant.md)

**Related topics**  


[Activate an agentic AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/activate-aia-new.md)

