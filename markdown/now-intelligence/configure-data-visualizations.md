---
title: Configure data visualizations
description: Learn about advanced configuration options in depth. While most configuration options are discussed only in the context of creating a data visualization of a given type, these options are more complex and have characteristics shared across all visualization types.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/now-intelligence/configure-data-visualizations.html
release: australia
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 3
keywords: [data visualization configuration, advanced configuration, visualization options]
breadcrumb: [Data visualizations, Platform Analytics experience, Platform Analytics]
---

# Configure data visualizations

Learn about advanced configuration options in depth. While most configuration options are discussed only in the context of creating a data visualization of a given type, these options are more complex and have characteristics shared across all visualization types.

-   **[Selecting data sources for data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/selecting-data-sources.md)**  
The key purpose of a data visualization is to show data. Thus, one of the most important steps in creating a data visualization is to select the source of the data to show.
-   **[Filter data visualizations with the condition builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/filter-dv-condition-builder.md)**  
Use the condition builder to help you create a custom filter for a visualization based on table data. You can save filters as predefined conditions for other visualizations based on the same table.
-   **[Configure a data visualization to follow filters or not](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/configure-dv-follow-filters-or-not.md)**  
Data visualizations follow filters by default. A data visualization follows filters in the same dashboard tab as itself or above the tabs. Data visualizations either follow all such tabs that target their data sources, or none.
-   **[Control data source availability by role](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/dv-use-data-source-acl.md)**  
Limit by role the data sources for which users can create data visualizations.
-   **[Dot-walking from reference fields in a data visualization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/ext-table-fields-dot-walk-vis-des.md)**  
Dot-walking provides access to fields on extended, or related, tables, enabling you to create data visualizations on fields from those tables.
-   **[Value formatting in data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/value-formatting-dv.md)**  
In most data visualizations, you can configure how numerical values look when you publish the report.
-   **[Chart interactions in a data visualization](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/dv-chart-interactions.md)**  
You can set what occurs when a user interacts with a visualization, such as by selecting a bar column. Possibilities include navigating to a URL, opening another data visualization, and filtering all visualizations on the dashboard by the selected value.
-   **[Function fields in data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/function-fields-dvs.md)**  
While regular fields store a value in the database, a function field displays the results of a database query. The function field generates the value based on computations of other fields and constants. You can use these fields in reports and data visualizations as you would other fields.
-   **[Report\_view access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/report-view-access-control.md)**  
The report\_view operation is a record type ACL that restricts access to data visualizations and Core UI reports. Only users who have one of the required roles can view visualizations that contain the restricted resource.
-   **[ACL Assessment for Data Visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/report-view-acl-dashboard.md)**  
Use the ServiceNow® ACL Assessment for Data Visualizations to identify data visualizations and reports whose contents are blocked by report\_view or read ACLs \(access control lists\).
-   **[Questions in data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/questions-in-dv.md)**  
You can group or filter table data in data visualizations by questions. The table must support questions.
-   **[Service catalog variables in data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/dv-rep-sc-variables.md)**  
Group or filter data on visualizations by a variable on a selected service catalog item.
-   **[System tables in data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/sys-tables-dv.md)**  
System tables are excluded from data visualizations by default. However, you can exempt system tables from the prohibition. Some system tables are exempt from the restriction by default. Be very careful when creating data visualizations on these system tables.
-   **[Colors in data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/colors-dv.md)**  
Depending on the data visualization, you can select different colors: a fixed color for each Group by element, a predefined color palette, a spectrum spanning high and low values, or a single color.
-   **[Domain separation and data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/domain-sep-data-viz.md)**  
Domain separation is supported for data visualizations and relates to the data visualizations themselves and which data is visible. Domain separation enables you to separate data, processes, and administrative tasks into logical groupings called domains. You can control several aspects of this separation, including which users can see and access data.

**Parent Topic:**[Data visualizations in Platform Analytics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/now-intelligence/analytics-center-data-visualizations.md)

**Related topics**  


[Exploring the Data Visualizations library]()

[Creating data visualizations]()

[Common data visualization tasks]()

[View data visualizations]()

[Data visualization reference]()

