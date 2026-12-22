---
title: Architecture of the Configuration item summarization AI agent
description: The agent checks the sys\_id, the skill status, and your access, and then returns a summary of the CI.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-workflow.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [Configuration item summarization AI agent workflow, Summarize a CI, CI summarization]
breadcrumb: [Configuration item summarization AI agent, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Architecture of the Configuration item summarization AI agent

The agent checks the sys\_id, the skill status, and your access, and then returns a summary of the CI.

## Stages

1.  The agent collects the sys\_id of the CI from the administrator or orchestrating agent. If no sys\_id is provided, the agent responds that it doesn't have enough information.
2.  The Summarize a CI tool validates the sys\_id input.
3.  The tool checks that the CI summarization skill is active. If the skill is inactive, the tool returns a failure reason indicating that CI summarization is unavailable.
4.  The tool finds the CI record and checks that you can read it. If either check fails, the tool returns a failure reason.
5.  The CI summarization skill collects the data for the summary. The data includes alert counts by severity, vulnerability counts by risk rating, CMDB 360 discovery sources, and the incidents, problems, and change requests of the CI.
6.  If the CI ownership attribute differs from the default, the skill adds the ownership value. If the aggregation property is true, the skill adds related list counts. The skill removes sys\_id values from the data.
7.  The skill generates the summary. The tool removes HTML tags from the summary and returns the cleaned summary, and the agent displays the output.

## Tools and skills

|Tool or skill|Description|
|-------------|-----------|
|Summarize a CI|Checks the sys\_id, the skill status, and your access, and then returns a summary of the CI.|
|CI summarization \(skill\)|Generates a concise, human-readable summary of the key information about a CI.|

