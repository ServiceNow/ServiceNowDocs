---
title: Reviewing data integrations for HAM
description: Review both existing and suggested Discovery patterns and Service Graph Connectors to improve your HAM data coverage.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/cmdb-sa-ham-integration-details.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: concept
last_updated: "2026-11-10"
reading_time_minutes: 3
keywords: [review HAM data integrations, discovery pattern fields to monitor, Service Graph Connector fields to monitor, attribute coverage by model category, integration effectiveness evaluation]
breadcrumb: [Analyze data integrations, Use HAM advisor, Use, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Reviewing data integrations for HAM

Review both existing and suggested Discovery patterns and Service Graph Connectors to improve your HAM data coverage.

The **Data integrations** tab in CMDB success advisor for HAM provides insight into current integration usage for Discovery patterns and Service Graph Connectors. To make sure your CMDB is being correctly populated with high-quality HAM data, check the status of both integration types.

## Integration types

The **Data integrations** tab displays two key data sources that support HAM:

-   **Discovery patterns**

    Discovery patterns identify IT infrastructure components through network-based discovery.

    To evaluate Discovery pattern effectiveness for HAM, review the fields as described in the following table.

    |Field or button|Description|
    |---------------|-----------|
    |Status|Displays Active, Inactive, or Not installed. Only active patterns contribute data to the CMDB.|
    |Supported CI classes|Displays how many CI classes of your selected model categories the pattern supports, in the format n out of m. Select the link to review attribute coverage.|
    |View pattern|Opens the Discovery pattern configuration. Appears for a pattern that is installed.|
    |Install plugin|Opens the Application Manager for the plugin that provides the pattern. Appears for a pattern that isn't installed.|

    Low attribute coverage might occur if the Discovery pattern is limited in scope, not collecting detailed CI information, or if its identification rules are not aligned with the actual devices in your network. In such cases, required hardware attributes may be missing from the resulting CI records.

-   **Service Graph Connectors**

    Service Graph Connectors import asset and CI data from third-party platforms.

    To evaluate Service Graph Connectors effectiveness, review the fields as described in the following table.

    |Field or button|Description|
    |---------------|-----------|
    |Installed|Displays Yes or No.|
    |Supported CI classes|Displays how many CI classes of your selected model categories the connector supports, in the format n out of m. Select the link to review attribute coverage.|
    |Active connections|Displays the number of connections that have a successful status and an active import schedule. Appears for an installed connector if you have the cmdb\_inst\_admin role.|
    |Inactive connections|Displays the number of all other connections, including draft connections. Appears for an installed connector if you have the cmdb\_inst\_admin role.|
    |Install connector|Opens the Application Manager for the connector. Appears for a connector that isn't installed.|
    |Create connection|Opens SGC Central. Appears for an installed connector that has no active connections.|
    |View connections|Opens SGC Central. Appears for an installed connector that has at least one active connection.|

    If a Service Graph Connector shows low attribute coverage or no active connections, it may indicate that the specific version being evaluated has limited attribute coverage. This can happen if the connector is installed but not fully mapped to populate key attributes or if the data source is unavailable or misconfigured. As a result, critical hardware data, such as serial numbers, models, or manufacturers, may not be imported into the CMDB, affecting the completeness and reliability of asset records.


## Supported CI classes and attributes

Select the link in the **Supported CI classes** field of a source to open the Supported model categories and attributes dialog box. The dialog box contains the following information:

-   The source name and the suggested version. The attribute coverage in the dialog box applies to that version.
-   The installed version, if the source is installed.
-   A message indicating that upgrading to the suggested version or later improves attribute coverage, and a **View available versions** link. The message and link appear when the suggested version is later than the installed version.
-   An expandable entry for each supported CI class. The entry title shows the class label, the class name, and two numbers. The first number is the count of attributes that the source populates. The second number is the count of populated and suggested attributes combined.

Each expanded entry contains a table with an **Attribute** column and a **Supported** column. An icon in the **Supported** column shows whether the source populates the attribute.

Attributes that are required for hardware model normalization in HAM are marked with an asterisk and listed first.

## Suggestion criteria

For each CI class of your selected model categories, the tab considers the three sources with the highest attribute coverage for that class. The cards list the resulting sources, ranked from highest to lowest.

Connectors are ranked by how many of your CI classes they support and by how many attributes they populate. Class coverage has more weight. Patterns are also ranked by whether they are active and installed.

Connectors that map the cmdb\_ci\_ot or cmdb\_ci\_ot\_control class aren't suggested for HAM.

