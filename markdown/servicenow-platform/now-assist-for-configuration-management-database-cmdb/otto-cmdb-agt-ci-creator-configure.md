---
title: Configuring the CMDB CI creator AI agent
description: Install ServiceNow Otto for CMDB, confirm the CI class search profile, and enable the ServiceNow Otto panel so that you can create CIs with the agent.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator-configure.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [configure CMDB CI creator AI agent, AI Search, CI class search]
breadcrumb: [Create configuration item agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configuring the CMDB CI creator AI agent

Install ServiceNow Otto for CMDB, confirm the CI class search profile, and enable the ServiceNow Otto panel so that you can create CIs with the agent.

## Prerequisites

Before you create CIs, confirm the following prerequisites:

-   ServiceNow Otto for CMDB is installed. The application requires the CMDB plugin \(com.snc.cmdb\).
-   AI Search is available. The agent finds similar classes with the CMDB CI Class Search Profile, which is installed with ServiceNow Otto for CMDB.
-   The ServiceNow Otto panel is enabled on the instance.

## Activation

**Important:** Beginning with the December 2026 release, generative AI skills, AI agents, agentic workflows, and AI specialists are turned OFF by default.

Activate the use case from the **Agentic workflows** tab and the AI agent from the **AI agents** tab in AI Agent Studio. For steps, see [Activate an AI agent or agentic workflow in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-agent-workflow.md).

After you upgrade, the skills, agents, and workflows that you haven't modified are inactive. Assets that you modified keep their current state.

