---
title: Apache Iceberg \(Preview\)
description: The Apache Iceberg connector provides read-only access to data and metadata in the Iceberg format.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/apache-iceberg-primary-zcc.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Primary connectors, Manage zero copy connections, Zero Copy Connectors, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Apache Iceberg \(Preview\)

The Apache Iceberg connector provides read-only access to data and metadata in the Iceberg format.

A connection admin can set up a connection to Apache Iceberg in the Zero Copy Connector Hub and grant data stewards access to this connection. Data stewards can then use the established connection to create a data fabric table and map data from Apache Iceberg. This allows users to access Apache Iceberg data through the table list view or by using GlideRecord scripts. For details on creating data fabric tables and mapping data, see [Managing data fabric tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/managing-data-fabric-tables-zcc.md).

**Note:**

This connector is available starting with Zurich patch 9.

**Warning:** The Apache Iceberg primary connector is in preview. A primary connector in preview is developed and supported by ServiceNow, but is still being enhanced to include all planned functionality. While in preview, a connector may have limitations in platform support or available features.

A primary connector in preview is fully functional for its documented scope and receives the same ServiceNow support as other primary connectors. For details on specific functionality limitations, see [Workflow Data Fabric - Primary Connectors Limitations \[KBB0010487\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KBB0010487).

The connector has been enhanced to improve the performance of the following Glide queries and list view operations. These improvements allow the majority of queries to be executed at the data source.

-   Sort
-   Limit
-   Filter
-   GroupBy
-   avg\(\)
-   count\(\)
-   max\(\)
-   min\(\)
-   sum\(\)
-   References

## Supported data types

The following table lists supported Apache Iceberg data types and the default matching data types in a data fabric table.

**Note:** Apache Iceberg data types not included in the table aren't supported for data mapping in Zero Copy Connector Hub.

|Source data type|Data fabric table|
|----------------|-----------------|
|bigint|Long|
|boolean|True/False|
|date|Date|
|decimal|Decimal|
|double|Floating Point Number|
|integer|Integer|
|real|Floating Point Number|
|time|Basic Time|
|timestamp|Basic Date/Time|
|timestamp with time zone|Date/Time|
|varbinary|String|
|varchar|String|

**Related topics**  


[Create an Apache Iceberg connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/create-apache-iceberg-connection-primary.md)

