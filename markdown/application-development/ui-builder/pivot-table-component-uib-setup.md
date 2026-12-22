---
title: Pivot Table component setup
description: The is a visualization type within the component that lets you create multilevel pivot visualizations. These visualizations help you analyze data across multiple dimensions.Configure the behavior of the data visualization type with these properties.These properties configure how table data is presented on Pivot Table visualizations.These properties configure how indicator data is presented on Pivot Table visualizations.The following properties apply to pivot data visualizations that show Usage Insights data.These properties configure how Health Log Analytics data is presented on Pivot Table visualizations.These properties apply to Pivot Table visualizations for all data sources. Access them through the Format values link under Metric.Select event handlers to configure the actions \(events\) provided with the data visualization type.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/pivot-table-component-uib-setup.html
release: brazil
product: UI Builder
classification: ui-builder
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 8
breadcrumb: [UIB Setup Information, UI Builder, Builder library, Developing your application, Classic app development, Building applications]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Pivot Table component setup

The  is a visualization type within the  component that lets you create multilevel pivot visualizations. These visualizations help you analyze data across multiple dimensions.

## Before you begin

This task assumes you have selected the  visualization type for the  component and are ready to configure the chart properties and events. For instructions on accessing and using the UI Builder toolbox, see . For instructions on overriding styles using the Styles pane, see .

Role required: ui\_builder\_admin, pa\_admin, or admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.data-vis-content-tree"\] Alt text: Data Visualization component with label displayed in the content tree

2.  Select the visualization, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.

3.  Click **Add data source** to select a table or indicator data source to base the visualization on.

    You can select multiple data sources for a .

4.  Add filters to the data as needed.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Pivot table visualization component properties

Configure the behavior of the  data visualization type with these properties.

To configure the properties, enter either static or dynamic input. Enter dynamic input by selecting the input type.

<table id="id_rmw_jbq_frb"><tbody><tr><td>

 

</td></tr></tbody>
</table>|Field \[property\]|Description|
|------------------|-----------|
| |
| |
| |

**Note:** Pivot table visualizations support multiple data sources, but all must be of the same type, such as table.

After selecting the data source, configure the appropriate data properties:

-   Table data properties
-   Indicator data properties
-   Usage Insights data properties
-   Health Log Analytics data properties

To find the tables for each of these properties, search for each table title on this page in your browser search function.

<table id="table_rx2_1cw_yqb"><thead><tr><th>

Field \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

 

</td></tr><tr><td>

Freeze row heading \[freezeHeader\]

</td><td>

Allows users to keep header visible while scrolling to another area in the pivot.

</td></tr><tr><td>

Freeze row footer \[freezeFooter\]

</td><td>

Allows users to keep footer visible while scrolling to another area in the pivot.

</td></tr><tr><td>

Freeze first column \[freezeFirstColumn\]

</td><td>

Allows users to keep the first column visible while scrolling.

</td></tr><tr><td>

Show alternative row colors \[showAlternateRowColors\]

</td><td>

Toggle on to display background color for alternating rows. This can make reading the pivot data easier.

</td></tr><tr><td>

Show alternative column colors \[showAlternateColumnColors\]

</td><td>

Toggle on to display background color for alternating columns. This can make reading the pivot data easier.

</td></tr><tr><td>

Display row lines \[showRowDividers\]

</td><td>

Displays border row lines to show separate rows.

</td></tr><tr><td>

Display column lines \[showColumnDividers\]

</td><td>

Displays border column lines to show separate columns.

</td></tr><tr><td class="sub-head" colspan="2">

Table size settings

</td></tr><tr><td>

Truncate first column \[truncateFirstColumn\]

</td><td>

When true, limits the width of the first column. First column contents beyond this width are truncated. First column headers are not truncated. Specify this width limit in **firstColumnMaxWidth**.

</td></tr><tr><td>

First Column max width, in px \[firstColumnMaxWidth\]

</td><td>

The maximum width of the first column, beyond which its contents are truncated. This maximum width cannot be less than the width of the first column header, which is never truncated. Values lower than the header width are ignored.Only takes effect when **truncateFirstColumn** is true. Default value is 200px.

</td></tr><tr><td>

Wrap column headers \[wrapColumnHeader\]

</td><td>

Breaks header text into lines matching content width, with a minimum limit of 100px. Does not apply to first column.**wrapColumnHeader** and **truncateColumnHeader** cannot both be true.

</td></tr><tr><td>

Truncate column headers \[truncateColumnHeader\]

</td><td>

Truncates header text into lines matching content width, with a minimum limit of 100px. Does not apply to first column.**wrapColumnHeader** and **truncateColumnHeader** cannot both be true.

</td></tr><tr><td>

 

</td></tr><tr id="set-color-type"><td>

Set color type \[type\]

</td><td>

 -   -   Single color: A single color each for the values and the cell backgrounds.

</td></tr><tr><td>

Color \[color\]

</td><td id="pivot-color-values">

Color for values in the cells. Select from the hexadecimal codes.

</td></tr><tr><td>

Background color \[backgroundColor\]

</td><td id="pivot-background-color">

Background color for the cells. Select from the hexadecimal codes.

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

Color \[color\]

</td><td id="pivot-color-rule-met">

Color for values in the cells when the condition is met. Select from the hexadecimal codes.

</td></tr><tr><td>

Background color \[backgroundColor\]

</td><td id="pivot-background-color-rule-met">

Background color for the cells when the condition is met. Select from the hexadecimal codes.

</td></tr><tr><td>

 

</td></tr></tbody>
</table>### Table data properties

These properties configure how table data is presented on Pivot Table visualizations.

<table id="table_data-props-table"><thead><tr><th>

Field \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

Column

</td><td>

Fields whose values are each represented in a vertical column.

</td></tr><tr><td>

Rows \[rowGroupBy\]

</td><td>

List of the specified row group-bys.

</td></tr><tr id="group-by-field"><td>

Field for &lt;table&gt; \[groupByField\]

</td><td id="entry_group-by-field">

The field to group by. Specify one or more values for the column and for each row. If you have multiple table data sources, the column must be a field that is common to all tables. A row group-by can refer to different fields in different tables.**Note:**

-   It is not possible to group or stack data by the **Tags** field, or by certain field types, such as MEDIUMTEXT.
-   Grouping or stacking by Variables or Questions fields is not supported.

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

Show row total \[showRowGrandTotal\]

</td><td>

Show the total value of elements in each row.

</td></tr><tr><td>

Show column total \[showColumnGrandTotal\]

</td><td>

Show the total value of elements at the bottom of each column.

</td></tr><tr><td>

Show parent row totals \[showSubTotals\]

</td><td>

For a hierarchy of rows, each parent row shows total of all child rows per column, depending on metric aggregation.

</td></tr><tr><td colspan="2">

**Sorting**

</td></tr><tr><td>

Sort by \[sortBy\]

</td><td>

Criterion for sorting groups or categories

</td></tr><tr><td>

Sort by order \[sortByOrder\]

</td><td>

Order in which to sort groups or categories

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr></tbody>
</table>### Indicator data properties

These properties configure how indicator data is presented on Pivot Table visualizations.

<table id="table_oqd_rvx_k5b"><thead><tr><th>

Field \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

Format values

</td><td>

Opens the formatting values dialog. See [Formatting properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/pivot-table-component-uib-setup.md).

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td colspan="2">

**Sorting**

</td></tr><tr><td>

Sort by \[sortBy\]

</td><td>

Criterion for sorting groups or categories

</td></tr><tr><td>

Sort by order \[sortByOrder\]

</td><td>

Order in which to sort groups or categories

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr></tbody>
</table>### User Experience Analytics data properties

The following properties apply to pivot data visualizations that show Usage Insights data.

**Important:** Pivot table visualizations are only suitable for Events data, not Users or Sessions. Only Events have a value to group by.

<table id="table_qgm_svx_k5b"><thead><tr><th>

Field \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

Format values

</td><td>

Opens the formatting values dialog. See [Formatting properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/pie-donut-component-uib-setup.md).

</td></tr><tr><td>

 

</td></tr><tr><td>

Columns

</td><td>

Properties of the event in a Usage Insights data source, to be shown as vertical columns.

**Note:** Available only for Events metrics, in which case it is mandatory.

</td></tr><tr><td>

Rows

</td><td>

Properties of the event in a Usage Insights data source, to be shown as horizontal rows.

</td></tr><tr><td>

 

</td></tr><tr><td>

Show row total \[showRowGrandTotal\]

</td><td>

Show the total value of elements in each row.

</td></tr><tr><td>

Show column total \[showColumnGrandTotal\]

</td><td>

Show the total value of elements at the bottom of each column.

</td></tr><tr><td>

Show parent row totals \[showSubTotals\]

</td><td>

For a hierarchy of rows, each parent row shows total of all child rows per column, depending on metric aggregation.

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr></tbody>
</table>### Health Log Analytics data properties

These properties configure how Health Log Analytics data is presented on Pivot Table visualizations.

<table id="table_oqd_rvx_k5b"><thead><tr><th>

Field \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

Format values

</td><td>

Opens the formatting values dialog. See the Formatting properties table.

</td></tr><tr><td>

 

</td></tr><tr><td>

Select column \(max 1\)

</td><td>

The field whose values are each represented in a vertical column.Select no more than one column. If you have multiple data sources, select a column common to all of them.

</td></tr><tr><td>

Rows \[rowGroupBy\]

</td><td>

List of the specified row group-bys.

</td></tr><tr id="group-by-field"><td>

Field for &lt;table&gt; \[groupByField\]

</td><td id="entry_group-by-field">

The field to group by. Specify one or more values for the column and for each row. If you have multiple table data sources, the column must be a field that is common to all tables. A row group-by can refer to different fields in different tables.**Note:**

-   It is not possible to group or stack data by the **Tags** field, or by certain field types, such as MEDIUMTEXT.
-   Grouping or stacking by Variables or Questions fields is not supported.

</td></tr><tr><td>

 

</td></tr><tr><td>

Show row total \[showRowGrandTotal\]

</td><td>

Show the total value of elements in each row.

</td></tr><tr><td>

Show column total \[showColumnGrandTotal\]

</td><td>

Show the total value of elements at the bottom of each column.

</td></tr><tr><td>

Show parent row totals \[showSubTotals\]

</td><td>

For a hierarchy of rows, each parent row shows total of all child rows per column, depending on metric aggregation.

</td></tr><tr><td colspan="2">

**Sorting**

</td></tr><tr><td>

Sort by \[sortBy\]

</td><td>

Sort by name or value

</td></tr><tr><td>

Sort by order \[sortByOrder\]

</td><td>

Sort in ascending or descending order Default: descending

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

Enable drilldown\[enableDrilldown\]

</td><td>

Enables the viewer to open the Health Log Analytics log viewer by interacting with the chart, such as by clicking on a value.

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr></tbody>
</table>### Formatting properties

These properties apply to Pivot Table visualizations for all data sources. Access them through the **Format values** link under Metric.

|Field \[property\]|Description|
|------------------|-----------|
| |
| |
| |
| |
| |
| |
| |

## Pivot table visualization component events

Select event handlers to configure the actions \(events\) provided with the  data visualization type.

The Events tab shows the events used by the . To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the list actions to the data you want to display to your users. Expand the event in the list and add one or more event handlers. For information about event handlers, see .

### Event descriptions

<table id="table_msr_kpn_pnb"><thead><tr><th>

Event

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Visualization Clicked

</td><td>

Dispatched when the visualization is clicked.Payload:

-   [ItemSelectedPayload](https://developer.servicenow.com/dev.do#!/reference/now-experience/tokyo/shared-components/now-vis-pie-wrapper/uib-config%23typedefs-ClickEventPayload) – Payload of the action dispatched when the visualization is clicked.

Payload type: `{title: string, type: string, params: PayloadParams, data: PayloadData}`

-   PayloadBreakdown - Breakdowns represented as a json object.

Payload type: `{sysId: string, elements: Array.<string>}`

-   PayloadParams – Parameters of the clicked visualization.

Payload type: `{table: string, query: string, indicatorSysid: string, breakdowns: Array.<PayloadBreakdown>, domain: string, aggregate: string, scoreDate: string}`

-   PayloadData - Payload from the data point \(timestamp, element name, value, color, cssColor\) is dispatched when clicking a visualization. For example, clicking on a data point in a timeseries chart passes the timestamp and value in the payload.

Payload type: `{elements: Array.<string>, groupBy: Array.<string>, value: string, value: string, color: string, cssColor: string}`


</td></tr></tbody>
</table>