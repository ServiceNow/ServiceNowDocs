---
title: Properties
description: Three system properties set how many CIs the Impact Analysis AI Agent analyzes and how the agent splits the topology into chunks.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-properties.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-20"
reading_time_minutes: 2
keywords: [Impact Analysis AI Agent, properties]
breadcrumb: [Reference, Assess CMDB Impact agentic workflow, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Properties

Three system properties set how many CIs the Impact Analysis AI Agent analyzes and how the agent splits the topology into chunks.

## System properties

The following properties are available for the Impact Analysis AI Agent. If a property record doesn't exist, or its value isn't a whole number greater than 0, the agent uses the default value.

**Note:** To open the System Properties \[sys\_properties\] table, enter `sys_properties.list` in the navigation filter.

<table id="table_impact_properties"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_cmdb\_gen\_ai.impact\_analysis.max\_topology\_nodes

</td><td>

Sets the maximum number of CIs that the agent adds to the topology for one analysis. When the topology reaches this number, the agent stops building it, analyzes the CIs collected so far, and indicates that some impacted CIs might be missing.

 -   Type: Integer
-   Default value: `5000`
-   Other possible values: Any whole number greater than 0
-   Location: The property isn't installed by default. To change the value, create the property in the System Property \[sys\_properties\] table.

</td></tr><tr><td>

sn\_cmdb\_gen\_ai.impact\_analysis.chunk\_node\_budget

</td><td>

Sets the number of CIs in one chunk of the topology. The agent keeps each level of the topology together in one chunk and analyzes at most this number of CIs from a single level.

 -   Type: Integer
-   Default value: `350`
-   Other possible values: Any whole number greater than 0
-   Location: The property isn't installed by default. To change the value, create the property in the System Property \[sys\_properties\] table.

</td></tr><tr><td>

sn\_cmdb\_gen\_ai.impact\_analysis.max\_chunks

</td><td>

Sets the maximum number of chunks that the agent analyzes for one change request or incident. When the topology needs more chunks, the agent analyzes the first chunks and indicates that some impacted CIs might be missing.

 -   Type: Integer
-   Default value: `20`
-   Other possible values: Any whole number greater than 0
-   Location: The property isn't installed by default. To change the value, create the property in the System Property \[sys\_properties\] table.

</td></tr></tbody>
</table>## Limits

|Limit|Value|Description|
|-----|-----|-----------|
|Topology size|5000 CIs by default|The agent stops building the topology at this number of CIs. The sn\_cmdb\_gen\_ai.impact\_analysis.max\_topology\_nodes property sets the value.|
|Chunk size|350 CIs by default|The agent analyzes at most this number of CIs from one level of the topology. The sn\_cmdb\_gen\_ai.impact\_analysis.chunk\_node\_budget property sets the value.|
|Chunks per analysis|20 by default|The agent analyzes at most this number of chunks. The sn\_cmdb\_gen\_ai.impact\_analysis.max\_chunks property sets the value.|
|Attempts per chunk|3|The agent retries a failed chunk twice. After the third failed attempt, the analysis stops with a partial result, and running the analysis again resumes from that chunk.|
|Classes not reported as impacted|10 classes|The agent keeps CIs of these classes in the topology but doesn't report them as impacted: \{excl\}.|

**Parent Topic:**[Impact Analysis AI Agent reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-impact-analysis-reference.md)

