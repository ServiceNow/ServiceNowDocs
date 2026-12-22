---
title: Tables
description: Lists the tables that the Impact Analysis AI Agent reads and writes, and explains how the agent uses each table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-tables.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [Impact Analysis AI Agent, tables, Impact Analysis Chunk]
breadcrumb: [Reference, Assess CMDB Impact agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Tables

Lists the tables that the Impact Analysis AI Agent reads and writes, and explains how the agent uses each table.

|Table|Access|Use|
|-----|------|---|
|Task \[task\]|Read|Finds the change request or incident by number and reads its state, its configuration item, and its short description and description.|
|Configuration Item \[cmdb\_ci\]|Read|Provides the name, class, short description, and operational status of each CI in the topology.|
|CI Relationship \[cmdb\_rel\_ci\]|Read|Provides the parent and child relationships that the agent traverses to build the topology.|
|Impact Analysis Chunk \[sn\_cmdb\_gen\_ai\_impact\_chunk\]|Read, write, delete|Stores each chunk of the topology for a run, the assessment of the chunk, its status \(pending, completed, or error\), the number of attempts, and any error. The number of the change request or incident identifies the run. The agent deletes the chunks of a run when you ask to run the analysis again.|

**Parent Topic:**[Impact Analysis AI Agent reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-reference.md)

