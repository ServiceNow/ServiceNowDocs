---
title: ServiceNow Otto for Configuration Management Database \(CMDB\)
description: Work with CMDB data by using agentic workflows, AI agents, and skills.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/now-assist-landing-cmdb.html
release: australia
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-19"
reading_time_minutes: 6
keywords: [AI agents, agentic workflows, agentic AI assets, ServiceNow Otto for CMDB]
breadcrumb: [Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# ServiceNow Otto for Configuration Management Database \(CMDB\)

Work with CMDB data by using agentic workflows, AI agents, and skills.

## Agentic AI assets and skills

Choose the agentic workflows, standalone AI agents, and standalone skills that you want to use.

<table id="now-assist-landing-cmdb-cards" class="nav-card presentation"><tbody><tr><td>

[Agentic workflows\[Omitted image "bus-workflow.svg"\] Alt text:Find the agentic workflows that assign a request to a team of AI agents.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/now-assist-landing-cmdb.md)

</td><td>

[Standalone AI agents\[Omitted image "bus-ai-otto.svg"\] Alt text:Find the AI agents that run outside an agentic workflow.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/now-assist-landing-cmdb.md)

</td><td>

[Standalone skills\[Omitted image "bus-ai-sparkle.svg"\] Alt text:Find the skills that run outside an agentic workflow or AI agent.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/now-assist-landing-cmdb.md)

</td></tr></tbody>
</table>## Agentic workflows

An agentic workflow assigns a request to a team of one or more AI agents. The agents use tools and skills to complete the request.

<table id="otto-cmdb-agents-workflows-table"><thead><tr><th>

Agentic workflow

</th><th>

Description

</th><th>

Best for

</th></tr></thead><tbody><tr><td>

[Create configuration item agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator.md)

</td><td>

Creates a CI in the CMDB from a class and attribute values that you provide in a conversation.

</td><td>

Creating a CI in a conversation

</td></tr><tr><td>

[Assess CMDB Impact agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis.md)

</td><td>

Assesses the impact of a proposed change or an active incident on CMDB configuration items.

</td><td>

Reviewing the effect of a change or incident

</td></tr><tr><td>

[CMDB governance agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance.md)

</td><td>

Assigns CMDB governance requests to the AI agent for data certification, data ownership, health metrics, life cycle policies, or principal classes.

</td><td>

Governing CMDB data

</td></tr><tr><td>

[Search CMDB agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-awf-search.md)

</td><td>

Searches the CMDB from the ServiceNow Otto panel.

</td><td>

Finding CIs by asking in a conversation

</td></tr><tr><td>

[Ingestion optimizer agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-awf-ingestion-optimizer-c.md)

</td><td>

Recommends Discovery patterns and specialized ingestion tools to close software data and attribute gaps.

</td><td>

Closing software data gaps

</td></tr><tr><td>

[Data model navigator](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-awf-data-model-navigator.md)

</td><td>

Classifies CIs and advises on the columns of CMDB tables.

</td><td>

Understanding the CMDB data model

</td></tr><tr><td>

[Recommend service graph connector agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-awf-suggest-sgc-mappings.md)

</td><td>

Recommends Service Graph Connectors that capture the CI data that is missing for a class.

</td><td>

Choosing an integration for missing CI data

</td></tr></tbody>
</table>## Standalone AI agents

Standalone AI agents run outside an agentic workflow.

<table id="otto-cmdb-agents-agents-table"><thead><tr><th>

AI agent

</th><th>

Description

</th><th>

Best for

</th></tr></thead><tbody><tr><td>

[Configuration item summarization AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization.md)

</td><td>

Generates a summary of a CI from its sys\_id by using the CI summarization skill.

</td><td>

Summarizing a single CI

</td></tr><tr><td>

[CMDB Staleness Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-staleness.md)

</td><td>

Groups stale CIs by recommended remediation and applies the option that you accept for each group.

</td><td>

Remediating stale CIs

</td></tr></tbody>
</table>## Standalone skills

Standalone skills run in the ServiceNow Otto panel without an agentic workflow or AI agent.

<table id="otto-cmdb-agents-skills-table"><thead><tr><th>

Skill

</th><th>

Description

</th><th>

Best for

</th></tr></thead><tbody><tr><td>

[CI summarization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization.md)

</td><td>

Generates a concise, human-readable summary of the key information about a CI.

</td><td>

Summarizing a CI from its form

</td></tr><tr><td>

[Manage duplicate CIs skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-skill-manage-duplicate-cis.md)

</td><td>

Reviews unresolved de-duplication tasks and root causes of duplication, and remediates tasks with de-duplication templates in the ServiceNow Otto panel.

</td><td>

Remediating duplicate CIs

</td></tr><tr><td>

[Service Graph Connector diagnosis skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown)

</td><td>

Diagnoses a failed import set that has processing errors and shows the results.

</td><td>

Fixing failed import sets

</td></tr><tr><td>

[Natural language search skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-skill-search-result-classfy.md)

</td><td>

Searches the CMDB from the workspace Search tab by using natural language.

</td><td>

Searching the CMDB in your own words

</td></tr><tr><td>

[Summarize readiness skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-skill-summ-rdy.md)

</td><td>

Generates a summary of the data findings and recommended remediation actions on the advisor dashboards.

</td><td>

Reviewing advisor dashboard findings

</td></tr><tr><td>

[De-duplication task resolution skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-skill-dupe-task-resolution.md)

</td><td>

Recommends how to remediate a duplicate task and explains the reasoning without performing the remediation.

</td><td>

Resolving re-duplication tasks

</td></tr></tbody>
</table>## MCP server

The MCP server exposes CMDB capabilities as tools to external AI clients, such as Claude Desktop, through the Model Context Protocol \(MCP\).

The clients call the tools directly to work with your CMDB data without direct database access.

For the supported clients, see [CMDB MCP Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-mcp-server-c.md). For the tools, see [CMDB MCP Server tools reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-mcp-server-ref.md). For activation steps, see [Activate the CMDB MCP Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-mcp-server.md).

## Installation

Install ServiceNow Otto for CMDB before you use an agentic workflow, an AI agent, or a skill. For steps, see [Install ServiceNow Otto for CMDB](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-install.md).

