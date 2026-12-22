---
title: Configuring the Impact Analysis AI Agent
description: Activate the Assess CMDB Impact use case, which is deactivated by default, after you verify the applications, model provider, and itil role.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-configure.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [Impact Analysis AI Agent, prerequisites, configuration]
breadcrumb: [Assess CMDB Impact agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configuring the Impact Analysis AI Agent

Activate the Assess CMDB Impact use case, which is deactivated by default, after you verify the applications, model provider, and itil role.

## Prerequisites

-   The ServiceNow Otto for CMDB application and the ServiceNow Otto AI Agents application are installed.
-   A model provider that the Impact Analysis AI Agent supports is available: Now LLM Service, Azure OpenAI, Google Gemini, or AWS Claude through Amazon Bedrock.
-   The ServiceNow Otto panel is enabled on the instance.
-   To invoke the agent, you must have the itil role.

## Activation

**Important:** Beginning with the December 2026 release, this agentic workflow is turned OFF by default.

Activate the use case from the **Agentic workflows** tab in AI Agent Studio. For steps, see [Activate an AI agent or agentic workflow in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-agent-workflow.md).

The workflow calls the Impact Analysis Skill.

