---
title: Properties for the Service Graph Connector AI assets
description: Two system properties set how knowledge articles are retrieved for the Service Graph Connector assets.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-sgc-properties.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: reference
last_updated: "2026-12-11"
reading_time_minutes: 1
keywords: [Service Graph Connector, properties]
breadcrumb: [Service Graph Connector, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Properties for the Service Graph Connector AI assets

Two system properties set how knowledge articles are retrieved for the Service Graph Connector assets.

## System properties

**Tip:** To open the System Properties \[sys\_properties\] table, enter `sys_properties.list` in the navigation filter.

<table id="table_otto_cmdb_sgc_properties"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_nowassist\_sgc.ai\_search\_kb\_score\_threshold

</td><td>

Enter the relevancy score threshold for AI Search, used when retrieving knowledge articles.-   Type: integer
-   Default value: `5`
-   Location: System Property \[sys\_properties\] table

</td></tr><tr><td>

sn\_nowassist\_sgc.kb\_filtering\_strategy

</td><td>

Set the knowledge article filtering strategy for retrieving articles.-   Type: list
-   Default value: `strict`
-   Location: System Property \[sys\_properties\] table

The valid values are:

-   **strict**

Retrieves knowledge articles from the selected connector category only.

-   **non-strict**

Retrieves knowledge articles from the selected connector category and other connector categories.


</td></tr></tbody>
</table>**Parent Topic:**[AI assets for Service Graph Connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-sgc.md)

