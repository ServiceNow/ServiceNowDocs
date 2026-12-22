---
title: Reviewing data integrations for Data Foundations
description: Review both existing and suggested Discovery patterns and Service Graph Connectors to improve your Data Foundations data coverage.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/configuration-management-database-cmdb/cmdb-sa-df-integration-details.html
release: brazil
product: Configuration Management Database \(CMDB\)
classification: configuration-management-database-cmdb
topic_type: concept
last_updated: "2026-11-10"
reading_time_minutes: 3
keywords: [reviewing data integrations, discovery pattern fields to monitor, service graph connector fields to monitor, integration attribute coverage, active and inactive connections]
breadcrumb: [Analyze data integrations, Use Data Foundations advisor, CMDB success advisor, Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Reviewing data integrations for Data Foundations

Review both existing and suggested Discovery patterns and Service Graph Connectors to improve your Data Foundations data coverage.

The **Data integrations** tab in CMDB success advisor for Data Foundations provides insight into current integration usage for Discovery patterns and Service Graph Connectors. To make sure your CMDB is being correctly populated with high-quality CI data for your principal classes, check the status of both integration types.

## Integration types

The **Data integrations** tab displays two key data sources that support Data Foundations:

-   **Discovery patterns**

    Discovery patterns identify IT infrastructure components through network-based discovery.

    To evaluate Discovery pattern effectiveness for Data Foundations, review the fields as described in the following table.

    |Field or button|Description|
    |---------------|-----------|
    |Status|Displays Active, Inactive, or Not installed. Only active patterns contribute data to the CMDB.|
    |Supported CI classes|Displays how many of your principal classes the pattern supports, in the format n out of m. Select the link to review attribute coverage.|
    |View pattern|Opens the Discovery pattern configuration. Appears for a pattern that is installed.|
    |Install plugin|Opens the Application Manager for the plugin that provides the pattern. Appears for a pattern that isn't installed.|

    Low attribute coverage might occur if the Discovery pattern is limited in scope, not collecting detailed CI information, or if its identification rules are not aligned with the actual devices in your network. In such cases, required CI attributes may be missing from the resulting CI records.

-   **Service Graph Connectors**

    Service Graph Connectors import CI data from third-party platforms.

    To evaluate Service Graph Connectors effectiveness for Data Foundations, review the fields as described in the following table.

    |Field or button|Description|
    |---------------|-----------|
    |Installed|Displays Yes or No.|
    |Supported CI classes|Displays how many of your principal classes the connector supports, in the format n out of m. Select the link to review attribute coverage.|
    |Active connections|Displays the number of connections that have a successful status and an active import schedule. Appears for an installed connector if you have the cmdb\_inst\_admin role.|
    |Inactive connections|Displays the number of all other connections, including draft connections. Appears for an installed connector if you have the cmdb\_inst\_admin role.|
    |Install connector|Opens the Application Manager for the connector. Appears for a connector that isn't installed.|
    |Create connection|Opens SGC Central. Appears for an installed connector that has no active connections.|
    |View connections|Opens SGC Central. Appears for an installed connector that has at least one active connection.|

    If a Service Graph Connector shows low attribute coverage or no active connections, it may indicate that the specific version being evaluated has limited attribute coverage. This can happen if the connector is installed but not fully mapped to populate key attributes or if the data source is unavailable or misconfigured. As a result, critical CI data, such as ownership, location, or relationship information, may not be imported into the CMDB, affecting data quality for your principal classes.


## Supported CI classes and attributes

Select the link in the **Supported CI classes** field of a source to open the Supported principal classes and attributes dialog box. The dialog box contains the following information:

-   The source name and the suggested version. The attribute coverage in the dialog box applies to that version.
-   The installed version, if the source is installed.
-   A message indicating that upgrading to the suggested version or later improves attribute coverage, and a **View available versions** link. The message and link appear when the suggested version is later than the installed version.
-   An expandable entry for each supported principal class. The entry title shows the class label, the class name, and the number of attributes that the table lists for that class.

Each expanded entry contains a table with an **Attribute** column and a **Supported** column. The table lists the suggested attributes and any other attributes that the source populates for the class. An icon in the **Supported** column shows whether the source populates the attribute. Suggested attributes are marked with an asterisk and listed first.

## Suggestion criteria

For each of your principal classes, the tab considers the three sources with the highest attribute coverage for that class. The cards list the resulting sources, ranked from highest to lowest.

Connectors are ranked by how many of your principal classes they support and by how many attributes they populate. Class coverage has more weight. Patterns are also ranked by whether they are active and installed.

