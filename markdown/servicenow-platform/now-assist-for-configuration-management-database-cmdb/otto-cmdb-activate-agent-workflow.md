---
title: Activate an AI agent or agentic workflow in AI Agent Studio
description: Activate an AI agent or agentic workflow in AI Agent Studio so that users can run it from the ServiceNow Otto panel.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-agent-workflow.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
keywords: [activate AI agent, activate agentic workflow, AI Agent Studio]
breadcrumb: [Activation, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Activate an AI agent or agentic workflow in AI Agent Studio

Activate an AI agent or agentic workflow in AI Agent Studio so that users can run it from the ServiceNow Otto panel.

## Before you begin

Role required: sn\_aia.admin

## About this task

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

Activating a workflow doesn't activate its AI agents, so activate each AI agent separately.

Turn on the **Otto panel** option for the workflow and for each of its AI agents.

Activating a workflow also doesn't activate the skills that it calls. You activate skills separately, and not in AI Agent Studio. For steps, see [Activate a skill in AI Skill Kit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-skill.md).

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio** &gt; **Agentic Solutions**.

2.  Select the **Agentic workflows** tab to activate a workflow or the **AI agents** tab to activate an AI agent.

3.  Search for the workflow or AI agent and then open it.

4.  Select **Activate**.

    The **Activate** button changes to **Deactivate**.

5.  Select **View** for the workflow.

6.  In the **Channels** section, turn on the **Otto panel** option.

7.  Repeat steps 5 and 6 for each AI agent in the workflow.


**Parent Topic:**[Activation in ServiceNow Otto for CMDB](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activation.md)

