---
title: CMDB governance agentic workflow properties
description: Five system properties set the evaluation period, the ownership field and score thresholds, and the principal class recommendations that the AI agents use.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-properties.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-19"
reading_time_minutes: 2
keywords: [properties, CMDB governance, AI agents]
breadcrumb: [Reference, CMDB governance agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# CMDB governance agentic workflow properties

Five system properties set the evaluation period, the ownership field and score thresholds, and the principal class recommendations that the AI agents use.

The following properties are available for the CMDB governance agentic workflow. If an sn\_cmdb\_gen\_ai property record doesn't exist, the agents use the default value.

**Note:** To open the System Properties \[sys\_properties\] table, enter `sys_properties.list` in the navigation filter.

<table><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_cmdb\_gen\_ai.health\_ownership\_evaluation\_period

</td><td>

Sets the number of days that the CI class search uses to rank similar CI classes. Classes that have no CIs, or no CIs updated within this period, rank lower in the classes that the agent lists. For the data ownership manager AI agent, the property also sets the number of days that the evaluation covers. The evaluation includes only CIs updated within this period.

 -   Type: Integer \(days\)
-   Default value: `90`
-   Other possible values: Any number of days
-   Location: The property isn't installed by default. To change the value, create the property in the System Property \[sys\_properties\] table.
-   Applies to: All AI agents in the CMDB governance agentic workflow

</td></tr><tr><td>

glide.cmdb.health.ci\_ownership\_field

</td><td>

Sets the CI field that the data ownership manager AI agent proposes as the ownership field. The field must exist on the Configuration Item \[cmdb\_ci\] table.

 -   Type: String
-   Default value: `managed_by_group`
-   Location: System Property \[sys\_properties\] table
-   Applies to: CMDB data ownership manager AI agent

</td></tr><tr><td>

sn\_cmdb\_gen\_ai.ownership\_evaluation\_health\_score\_thresholds

</td><td>

Sets two percentages, separated by a comma. A healthy CI percentage below the first value returns a score of Poor. A percentage below the second value returns Average. A higher percentage returns Healthy. If the first value is higher than the second, the response indicates that the thresholds are set incorrectly.

 -   Type: String \(two comma-separated percentages\)
-   Default value: `40,60`
-   Location: The property isn't installed by default. To change the value, create the property in the System Property \[sys\_properties\] table.
-   Applies to: CMDB data ownership manager AI agent

</td></tr><tr><td>

sn\_cmdb\_gen\_ai.principal\_class\_suggestion\_period

</td><td>

Sets the number of days of incident, change request, and problem records that the agent counts when it recommends principal classes. If the value isn't numeric, the agent can't recommend classes.

 -   Type: Integer \(days\)
-   Default value: `90`
-   Other possible values: Any number of days
-   Location: The property isn't installed by default. To change the value, create the property in the System Property \[sys\_properties\] table.
-   Applies to: CMDB principal class manager AI agent

</td></tr><tr><td>

sn\_cmdb\_gen\_ai.suggested\_principal\_classes\_limit

</td><td>

Sets the maximum number of recommended principal classes that the agent lists.

 -   Type: Integer
-   Default value: `10`
-   Other possible values: Any positive integer
-   Location: The property isn't installed by default. To change the value, create the property in the System Property \[sys\_properties\] table.
-   Applies to: CMDB principal class manager AI agent

</td></tr></tbody>
</table>**Parent Topic:**[CMDB governance agentic workflow reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-wf-governance-reference.md)

