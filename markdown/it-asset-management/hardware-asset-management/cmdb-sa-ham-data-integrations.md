---
title: Analyzing data integrations for improving HAM data coverage
description: Improve HAM data coverage by analyzing existing and suggested data integrations, including Discovery patterns and Service Graph Connectors.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/hardware-asset-management/cmdb-sa-ham-data-integrations.html
release: australia
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: concept
last_updated: "2026-11-10"
reading_time_minutes: 2
keywords: [HAM data integrations tab, discovery pattern attribute coverage, Service Graph Connector integration status, improve HAM data coverage, data integration source breakdown]
breadcrumb: [Use HAM advisor, Use, Hardware Asset Management, IT Asset Management, Asset Management]
---

# Analyzing data integrations for improving HAM data coverage

Improve HAM data coverage by analyzing existing and suggested data integrations, including Discovery patterns and Service Graph Connectors.

Use the **Data integrations** tab in the CMDB success advisor for HAM to assess the effectiveness of your current data integration sources in the Configuration Management Database \(CMDB\) and identify opportunities to improve HAM data coverage. The **Data integrations** tab provides a breakdown of active Discovery patterns and installed Service Graph Connectors, including how many key configuration item \(CI\) attributes each integration source is populating.

## Access data integrations

Navigate to the CMDB success advisor, and on the HAM card, select **View insights**. Select the **Data integrations** tab. To access the dashboard, see [Access CMDB success advisor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/cmdb-sa-access.md).

**Note:** The CMDB success advisor for HAM dashboard is available only after the setup process is complete. For more information, see [CMDB success advisor for HAM setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/cmdb-sa-ham-config-settings.md).

## Required roles

|Role|Description|
|----|-----------|
|sn\_cmdb\_admin|Required to access the CMDB success advisor.|
|cmdb\_inst\_admin|Required to manage Service Graph Connector connections in SGC Central.|
|pd\_admin|Required to manage Discovery patterns with create and write access.|
|pd\_user|Required to view Discovery patterns with read-only access.|
|pd\_mid|Required to view Discovery and Service Mapping Patterns with read-only access.|

## Use cases

For examples of how different people in your organization would use this feature, see these use cases.

<table id="table_lnc_zz1_2gc"><thead><tr><th>

User

</th><th>

Feature use

</th></tr></thead><tbody><tr><td>

CMDB administrator

</td><td>

-   Identify an inactive Discovery pattern that can populate attribute data for hardware assets.
-   Identify a Service Graph Connector relevant to hardware assets that is installed but without any active connections.
-   Prioritize which hardware-related integrations to improve to maximize CMDB data quality for improving the completeness, accuracy, and reconciliation of hardware asset records.

</td></tr></tbody>
</table>## Data integration features

|Feature|Description|
|-------|-----------|
|Integration overview|Displays a **Discovery patterns** card and a **Service Graph Connectors** card, each showing the number of suggested sources for the model categories in your scope.|
|Status indicators|Check whether Discovery patterns are active and Service Graph Connectors are installed with active connections. For more information, see [Reviewing data integrations for HAM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/cmdb-sa-ham-integration-details.md).|
|Attribute coverage insights|Select the link in the **Supported CI classes** field of a source to review which hardware asset attributes the Discovery pattern or Service Graph Connector populates. For more information, see [Evaluate HAM data integration coverage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/cmdb-sa-ham-evaluate-data-integration.md).|
|Access integration details|Configure integrations to improve attribute coverage. For more information, see [Evaluate HAM data integration coverage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/hardware-asset-management/cmdb-sa-ham-evaluate-data-integration.md).|

