---
title: Tables
description: The CMDB CI creator AI agent writes each new CI to the table of the selected class and reads class tables to rank similar classes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator-tables.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [CMDB CI creator AI agent tables, CI class]
breadcrumb: [Reference, Create configuration item agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Tables

The CMDB CI creator AI agent writes each new CI to the table of the selected class and reads class tables to rank similar classes.

|Table|Access|Use|
|-----|------|---|
|Table of the selected CI class, for example cmdb\_ci\_win\_server|Write|Receives the new CI. The agent creates the CI through the Identification and Reconciliation engine with the data source Manual via AI Agent.|
|Tables of the classes that match a class name|Read|Checks whether each class has CIs and whether any CI was updated in the evaluation period, to rank the classes.|

**Parent Topic:**[CMDB CI creator AI agent reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator-reference.md)

