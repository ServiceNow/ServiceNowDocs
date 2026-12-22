---
title: Select a Workflow Data Fabric data source for a data visualization
description: Select Performance Analytics Workflow Data Fabric \(WDF\) values to display in your data visualization. You can filter the indicator scores by breakdowns.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/now-intelligence/select-wdf-data-source.html
release: australia
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 3
keywords: [WDF data source, Workflow Data Fabric values, breakdown filters]
breadcrumb: [Selecting data sources, Configure, Data visualizations, Platform Analytics experience, Platform Analytics]
---

# Select a Workflow Data Fabric data source for a data visualization

Select Performance Analytics Workflow Data Fabric \(WDF\) values to display in your data visualization. You can filter the indicator scores by breakdowns.

## Before you begin

Role required: Anyone with access to data can create a visualization of that data on any dashboard that they can edit. Users with the itil, report\_user, admin, or viz\_creator role can create a visualization in the Visualization Designer. When you create a visualization in the Visualization Designer, it is saved to the Library. For more information on access, see [Report\_view access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/report-view-access-control.md) and [Platform Analytics roles](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/platform-analytics-roles.md).

## About this task

This procedure assumes that you are in the process of creating or editing a data visualization and need more information about selecting the data source. It also assumes that you are working in either the Visualization Designer or the inline dashboard editor. More options are available in the UI Builder.

\[Omitted image "add-wdf-data-source.png"\] Alt text: An Add data source form for a table data source starting with WDF with no conditions applied and a preview record list.

## Procedure

1.  Start to create a new data visualization, or open an existing visualization for editing.

    For more information, see [Creating data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/creating-data-visualizations.md).

2.  Choose one of the following:

    -   If you have not yet selected the visualization type, select **Add data source** from the main panel.
    -   If you have selected the visualization type, select **Add data source** from the Data sources section of the configuration panel.
3.  To select an indicator data source, choose one of the following:

    -   Enter the WDF source name or the first few letters of the name in the **Search sources** field.
    -   Locate the WDF source in the **Suggested** list. Indicators are marked by an indicator icon. \[Omitted image "icon-indicator.png"\] Alt text: Indicator icon
    -   Expand the **Indicators** list and navigate down to the desired indicator.
4.  Review the conditions and the record list.

5.  Select **Apply**.

    You return to the data visualization editor. In the configuration panel, you can add Group by fields and set other data properties, depending on the visualization type.


**Parent Topic:**[Selecting data sources for data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/selecting-data-sources.md)

**Related topics**  


[Select a table data source for a data visualization]()

[Select an indicator data source for a data visualization]()

[Usage Insights data sources for data visualizations]()

[Multiple data sources]()

[Creating data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/creating-data-visualizations.md)

[Indicator management and Performance Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/indicator-data-sources-pa.md)

