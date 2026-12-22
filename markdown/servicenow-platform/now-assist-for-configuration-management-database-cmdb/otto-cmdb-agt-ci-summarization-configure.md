---
title: Configuring the Configuration item summarization AI agent
description: Verify ServiceNow Otto for CMDB, the CI summarization skill, and your access before the Configuration item summarization AI agent can summarize a CI.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-configure.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [configure Configuration item summarization AI agent, CI summarization skill, CMDB 360]
breadcrumb: [Configuration item summarization AI agent, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configuring the Configuration item summarization AI agent

Verify ServiceNow Otto for CMDB, the CI summarization skill, and your access before the Configuration item summarization AI agent can summarize a CI.

## Prerequisites

Before the agent can summarize a CI, confirm the following prerequisites:

-   ServiceNow Otto for CMDB is installed. The application requires the Configuration Management \(CMDB\) plugin \(com.snc.cmdb\).
-   The CI summarization skill is enabled. When the skill is turned off, the Summarize a CI tool returns a failure result indicating that CI summarization isn't available.
-   Alert counts require Event Management, and vulnerability counts require Security Operations. The summary omits a data source when its table doesn't exist or you can't read the table.
-   Discovery sources from CMDB 360 appear in the summary when the ITOM Discovery License plugin \(com.snc.itom.discovery.license\) is active and CMDB 360 is enabled.
-   Related list counts appear in the summary when the **sn\_cmdb\_gen\_ai.ci\_summarization\_aggregation** property is true. For steps, see [Include related list counts in CI summaries](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-related-lists.md).
-   To summarize a CI, you must have the sn\_cmdb\_user role and read access to the CI.

## Agent activation

**Important:** Beginning with the December 2026 release, this AI agent is turned OFF by default.

Activate the AI agent from the **AI agents** tab in AI Agent Studio. For steps, see [Activate an AI agent or agentic workflow in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-agent-workflow.md).

The agent calls the CI summarization skill, so the skill must also be active. While the skill is deactivated, the Summarize a CI tool returns a failure result that asks you to contact your ServiceNow Otto administrator to activate the skill.

After you upgrade, the skills, agents, and workflows that you haven't modified are inactive. Assets that you modified keep their current state.

## Skill activation

**Important:** Beginning with the December 2026 release, this generative AI skill is turned OFF by default.

Activate the skill in **AI Skill Kit**. For steps, see [Activate a skill in AI Skill Kit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-skill.md).

The skill isn't displayed on CI forms by default. On the Select display tab of the skill settings, turn on the **Display** switch and specify the user roles that can use the skill. The default role is sn\_cmdb\_user.

When the skill is active and set to display, the **Summarize** option appears on a CI form.

