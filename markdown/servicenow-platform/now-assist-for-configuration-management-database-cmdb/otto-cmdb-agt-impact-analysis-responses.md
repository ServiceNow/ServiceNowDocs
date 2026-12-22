---
title: Responses
description: Find how the Impact Analysis AI Agent responds when a record isn't supported, the topology is large, or an analysis can't finish.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-responses.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-20"
reading_time_minutes: 1
keywords: [Impact Analysis AI Agent, responses]
breadcrumb: [Reference, Assess CMDB Impact agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Responses

Find how the Impact Analysis AI Agent responds when a record isn't supported, the topology is large, or an analysis can't finish.

|Situation|Response|
|---------|--------|
|The request has no number.|The agent asks for the number of a change request or an incident.|
|No readable change request or incident has the number.|The agent returns a message indicating that no change request or incident with that number was found.|
|The number belongs to another type of record.|The agent returns a message indicating that impact analysis runs only on a change request or an incident.|
|The record has no configuration item.|The agent returns a message indicating that there is nothing to analyze and asking you to add the affected CI to the record.|
|The record is a canceled change request or a canceled incident.|The agent doesn't run the analysis.|
|The record has no change description, because no AI summary is available and the short description and description are empty.|The agent doesn't run the analysis.|
|The analysis can't start.|The agent returns a message indicating that a technical error occurred when starting the analysis.|
|The topology reaches a limit.|The agent analyzes part of the topology and returns a message indicating that some impacted CIs might be missing.|
|A chunk fails three times.|The analysis stops with a partial result. Running the analysis again resumes from that chunk.|
|The analysis can't finish.|The agent returns a message indicating that the analysis couldn't finish, so the impacted CIs aren't known yet.|
|The analysis finds no impacted CIs.|The agent returns a message indicating that no impacted CIs were found.|
|No analysis exists for the record when the agent builds the impact card or the topology.|The agent returns a message indicating that no analysis was found for the change request or incident.|

**Parent Topic:**[Impact Analysis AI Agent reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-reference.md)

