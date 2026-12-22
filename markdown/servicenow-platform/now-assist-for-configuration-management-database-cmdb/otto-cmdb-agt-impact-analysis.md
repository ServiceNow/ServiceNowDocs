---
title: Assess CMDB Impact agentic workflow
description: Assesses the impact of a proposed change or an active incident on CMDB configuration items.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis.html
release: australia
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [Impact Analysis AI Agent, agentic workflow, impact analysis, change impact, incident impact]
breadcrumb: [ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# Assess CMDB Impact agentic workflow

Assesses the impact of a proposed change or an active incident on CMDB configuration items.

## Overview of the Assess CMDB Impact agentic workflow

Change managers and incident responders trace CMDB relationships by hand to find which services a change or incident affects. The Assess CMDB Impact agentic workflow runs the Impact Analysis AI Agent. The agent takes a change request or incident number and traverses the CMDB relationship topology of the configuration item \(CI\) of the record. The agent uses AI to classify each affected CI as High, Medium, Low, or None impact, with reasoning.

The agent considers only the CMDB relationship topology and the change description. The agent doesn't use similar past changes, ongoing incidents, or upcoming scheduled changes, and short or vague descriptions produce lower-quality assessments.

**Note:** Generative AI might produce inaccurate or incomplete information. The impact analysis depends on the quality of the change description and the CMDB relationship data. Validate AI-generated impact assessments against your organization's change governance policies before you approve a change.

## Benefits

-   Reduces the manual tracing of CMDB relationships that change and incident assessment requires.
-   Provides an impact level, an impact type, a confidence rating, and the reasoning for each affected CI.
-   Links each affected CI to its record and displays the topology of the related CIs.

## Roles required

To set up or use the Assess CMDB Impact agentic workflow, you must have the following roles.

|Role|Description|
|----|-----------|
|ITIL \[itil\]|Required to invoke the agent.|

## Availability

The Assess CMDB Impact agentic workflow and its Impact Analysis AI Agent are delivered with ServiceNow Otto for CMDB and are available in the ServiceNow Otto panel.

**Important:** Beginning with the December 2026 release, this agentic workflow is turned OFF by default.

For steps to activate the agentic workflow, see [Activate an AI agent or agentic workflow in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-agent-workflow.md).

The workflow calls the Impact Analysis Skill.

## Assists consumed per invocation

Charged at the standard rate for agentic workflows. For details, see [Assist overview](https://www.servicenow.com/content/dam/servicenow-assets/public/en-us/doc-type/legal/sn-assist-overview.pdf).

## Get started

<table id="otto-cmdb-agt-impact-analysis-cards" class="nav-card presentation"><tbody><tr><td>

[Configure\[Omitted image "bus-sdlc.svg"\] Alt text:Review the prerequisites and activate the agent.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-configure.md)

</td><td>

[Architecture\[Omitted image "bus-workflow.svg"\] Alt text:See the stages the agent follows and the tools it uses.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-workflow.md)

</td><td>

[Assess the impact of a change or incident with ServiceNow Otto\[Omitted image "bus-ai-otto.svg"\] Alt text:Find the CIs that a change request or incident affects.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-use.md)

</td></tr><tr><td>

[Reference\[Omitted image "bus-learn.svg"\] Alt text:Find additional details about the agentic workflow, such as properties, limits, responses, tables, and domain separation.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-reference.md)

</td><td>

[Troubleshooting\[Omitted image "bus-root-cause-issue-resolution.svg"\] Alt text:Find out why a request to an AI agent failed.](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-troubleshooting.md)

</td><td>

 

</td></tr></tbody>
</table>