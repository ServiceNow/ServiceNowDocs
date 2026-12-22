---
title: Properties
description: System properties and limits control how the CMDB CI creator AI agent ranks classes and builds the link to a new CI.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator-properties.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [CMDB CI creator AI agent properties, sn\_cmdb\_gen\_ai, system properties]
breadcrumb: [Reference, Create configuration item agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Properties

System properties and limits control how the CMDB CI creator AI agent ranks classes and builds the link to a new CI.

## System properties

These properties are available for the CMDB CI creator AI agent.

**Note:** To open the System Properties \[sys\_properties\] table, enter `sys_properties.list` in the navigation filter.

<table id="table_ci_creator_properties"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_cmdb\_gen\_ai.health\_ownership\_evaluation\_period

</td><td>

Specifies the number of days that the agent uses when it ranks similar classes. When at least five classes match a name, classes with no CIs updated in this period rank lower. The property doesn't exist by default. Add it to change the value.

 -   Type: Integer
-   Default value: `90`
-   Location: System Property \[sys\_properties\] table

</td></tr><tr><td>

sn\_cmdb\_gen\_ai.link\_workspace\_override

</td><td>

Specifies the experience that the link to a new CI opens. A workspace value takes effect only when that workspace is the active experience.

 -   Type: String
-   Default value: Blank. The link follows whether CMDB Workspace is enabled.
-   Other possible values:
    -   classic: Opens the CI form in the classic UI.
    -   cmdb\_ws: Opens the CI form in CMDB Workspace.
    -   sg\_ws: Opens the CI form in Service Graph Workspace.
-   Location: System Property \[sys\_properties\] table

</td></tr></tbody>
</table>## Limits

|Limit|Value|Description|
|-----|-----|-----------|
|Maximum auto executions|10|The value of the **Maximum auto executions** field on each tool that is assigned to the agent.|
|Similar classes listed|5|Maximum number of classes that the agent returns when it looks up a class name.|

**Parent Topic:**[CMDB CI creator AI agent reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-creator-reference.md)

