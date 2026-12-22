---
title: Properties
description: System properties control the data that the Configuration item summarization AI agent adds to a CI summary.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-properties.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-11-17"
reading_time_minutes: 1
keywords: [Configuration item summarization AI agent properties, sn\_cmdb\_gen\_ai, system properties]
breadcrumb: [Reference, Configuration item summarization AI agent, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Properties

System properties control the data that the Configuration item summarization AI agent adds to a CI summary.

## System properties

These properties are available for the Configuration item summarization AI agent.

**Note:** To open the System Properties \[sys\_properties\] table, enter `sys_properties.list` in the navigation filter.

<table id="table_cisum_properties"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**sn\_cmdb\_gen\_ai.ci\_summarization\_aggregation**

</td><td>

Specifies whether the CI summary includes aggregate counts of the records in the related lists that are configured for the CI summarization skill. -   Type: Boolean
-   Default value: false
-   Other possible values:
    -   true: The summary includes related list counts.
    -   false: The summary omits related list counts.
-   Location: System Property \[sys\_properties\] table

</td></tr><tr><td>

**glide.cmdb.health.ci\_ownership\_field**

</td><td>

Specifies the attribute of the Configuration Item \[cmdb\_ci\] table that identifies the owner of a CI. When the value isn't managed\_by\_group, the CI summary includes the value of the specified attribute as the ownership of the CI. -   Type: String
-   Default value: managed\_by\_group
-   Location: System Property \[sys\_properties\] table
-   Learn more: [CMDB Health system properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/r_CMDBHealthProperties.md)

</td></tr><tr><td>

**glide.identification\_engine.multisource\_enabled**

</td><td>

Specifies whether CMDB 360 is enabled. When CMDB 360 is enabled and the ITOM Discovery License plugin is active, the CI summary includes the discovery sources that it reports for the CI. -   Type: Boolean
-   Default value: false
-   Other possible values:
    -   true: CMDB 360 is enabled.
    -   false: CMDB 360 is turned off.
-   Location: System Property \[sys\_properties\] table
-   Learn more: [CMDB 360](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/multisource-cmdb.md)

</td></tr></tbody>
</table>**Parent Topic:**[Configuration item summarization AI agent reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-agt-ci-summarization-reference.md)

