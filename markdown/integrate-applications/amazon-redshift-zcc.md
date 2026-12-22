---
title: Amazon Redshift
description: The Amazon Redshift connector provides read-only access to data and metadata from the Redshift data warehouse service.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/amazon-redshift-zcc.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Primary connectors, Manage zero copy connections, Zero Copy Connectors, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Amazon Redshift

The Amazon Redshift connector provides read-only access to data and metadata from the Redshift data warehouse service.

A connection admin can set up a connection to Amazon Redshift in the Zero Copy Connector Hub and grant data stewards access to this connection. Data stewards can then use the established connection to create a data fabric table and map data from Amazon Redshift. This allows users to access Amazon Redshift data through the table list view or by using GlideRecord scripts. For details on creating data fabric tables and mapping data, see [Managing data fabric tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/managing-data-fabric-tables-zcc.md).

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

The following table lists supported Amazon Redshift data types and the default matching data types in a data fabric table.

**Note:** Amazon Redshift data types not included in the table aren't supported for data mapping in Zero Copy Connector Hub.

|Source data type|Data fabric table|
|----------------|-----------------|
|bigint|Long|
|boolean|True/False|
|date|Date|
|decimal|Decimal|
|double|Floating Point Number|
|integer|Integer|
|real|Floating Point Number|
|smallint|Integer|
|time|Basic Time|
|timestamp|Basic Date/Time|
|timestamp with time zone|Date/Time|
|varbinary|String|
|varchar|String|

**Related topics**  


[Create an Amazon Redshift connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/create-amazon-redshift-connection-zcc.md)

