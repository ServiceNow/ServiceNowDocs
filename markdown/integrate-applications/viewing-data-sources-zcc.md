---
title: Available connectors
description: Discover available connectors to use in a zero copy connection.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/viewing-data-sources-zcc.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Explore, Zero Copy Connectors, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Available connectors

Discover available connectors to use in a zero copy connection.

In the Zero Copy Connector Hub, you can access a variety of data sources that enable you to retrieve real-time data from across your organization using zero copy connections.

## Key benefits

-   Discover integration opportunities to external data warehouses including Snowflake, Google BigQuery, and Amazon Redshift, data lakes such as Databricks, and databases, including Oracle.
-   Access external data using primary connectors developed by ServiceNow or community connectors developed by the open-source community.
-   Create a zero copy connection to a data source, enabling data stewards to build data fabric tables.

In the Zero Copy Connector Hub, a connection admin can navigate to the **Available connectors** tab to view primary and community connectors and create a zero copy connection. After the connection is established, the connection admin can grant access to a data steward. The data steward can then access the zero copy connection from the **Established connections** tab to create a data fabric table.

\[Omitted image "zcc-sources.png"\] Alt text: Available connectors in the Zero Copy Connectors app.

## Required ServiceNow AI Platform roles

The df\_connection\_admin role is required to view available connectors.

## Accessing available connectors

View available primary and community connectors on the **Available connectors** tab by navigating to **Admin** &gt; **Zero Copy Connector Hub** &gt; **Available connectors** or **All** &gt; **Zero Copy Connector Hub** &gt; **Available connectors**.

## Types of connectors

A connection admin with the df\_connection\_admin role can create connections to available data sources using primary, community, and REST connectors.

|Connector type|Description|
|--------------|-----------|
|[Primary connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/primary-connectors-zcc.md)|Developed, made available, and supported by ServiceNow. Primary connectors have been enhanced to improve the performance of Glide queries and list view operations, allowing the majority of queries to execute at the data source.|
|[Community connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/community-connectors-zcc.md)|Developed by the open-source community and made available by ServiceNow. These connectors are certified for essential functionality but are not part of the ServiceNow support scope.|
|[REST connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/rest-connectors.md)|Use APIs instead of JDBC to retrieve data and metadata from an external source. REST connectors require the Data Fabric REST Connectors app, included with the Workflow Data Fabric WDF Foundation subscription.|

