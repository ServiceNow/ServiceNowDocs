---
title: Google BigQuery
description: The Google BigQuery connector provides read-only access to data and metadata from the Google BigQuery data warehouse service.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/bigquery-zcc.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Primary connectors, Manage zero copy connections, Zero Copy Connectors, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Google BigQuery

The Google BigQuery connector provides read-only access to data and metadata from the Google BigQuery data warehouse service.

A connection admin can set up a connection to Google BigQuery in the Zero Copy Connector Hub and grant data stewards access to this connection. Data stewards can then use the established connection to create a data fabric table and map data from Google BigQuery. This allows users to access Google BigQuery data through the table list view or by using GlideRecord scripts. For details on creating data fabric tables and mapping data, see [Managing data fabric tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/managing-data-fabric-tables-zcc.md).

**Note:**

This connector is available starting with Yokohama patch 5.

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

The following table lists supported Google BigQuery data types and the default matching data types in a data fabric table.

**Note:** Google BigQuery data types not included in the table aren't supported for data mapping in Zero Copy Connector Hub.

|Source data type|Data fabric table|
|----------------|-----------------|
|bigint|Long|
|boolean|True/False|
|char|String|
|date|Date|
|decimal|Decimal|
|double|Floating Point Number|
|longnvarchar|String|
|longvarchar|String|
|nvarchar|String|
|time|Basic Time|
|timestamp|Basic Date/Time|
|varbinary|String|
|varchar|String|

**Related topics**  


[Create a Google BigQuery connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/create-bigquery-connection-zcc.md)

