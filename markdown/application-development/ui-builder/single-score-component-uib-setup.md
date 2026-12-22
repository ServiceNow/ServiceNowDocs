---
title: Single score component setup
description: The component is a visualization type within that lets you create single score visualizations.Select the data source for the with these properties.These properties configure how table data is presented on Single Score visualizations.These properties configure how indicator data is presented on Single Score visualizations.These properties configure how Usage Insights data is presented on Single Score visualizations.These properties configure how Health Log Analytics data is presented on single score visualizations.These properties apply to Single Score visualizations for all data sources. Access them through the Format values link under Metric.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/single-score-component-uib-setup.html
release: brazil
product: UI Builder
classification: ui-builder
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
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

# Single score component setup

The  component is a visualization type within  that lets you create single score visualizations.

## Before you begin

Role required: admin or ui\_builder\_admin

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A descriptive label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.data-vis-content-tree"\] Alt text: Data Visualization component with label displayed in the content tree

2.  Select the , using one of these methods:

    -   Click anywhere within the component.
    -   Select the data visualization label you created for your component in the content tree.
    The property fields appear in the **Config** tab in the setup panel on the right.

3.  Select the Single Score **Data Visualization Type**.

    The available data sources and properties change depending on the selected chart type.

4.  Click **Add data source** to select a table, indicator, or \(if enabled\) Usage Insights data source to base a visualization on.

    Alternatively, you can define the data manually in JSON or use a local data instance.

5.  Add filters to the data as needed.

6.  Click **Add this source** to add your selected data source.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Single Score visualization component properties

Select the data source for the   with these properties.

To configure the properties, enter either static or dynamic input. Enter dynamic input by selecting the input type.

-   **Data binding**: Enables you to create dynamic property values derived from multiple sources, such as state variables \(@state\) in the page, URL variables \(@context\), or payloads from a data resource \(@data\). For details, see .
-   **Scripting**: Creates a scripted property value. For details on scripted values, see .

<table id="id_rmw_jbq_frb"><tbody><tr><td>

 

</td></tr></tbody>
</table>|Field \[property\]|Description|
|------------------|-----------|
| | |
| | |
| | |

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

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr id="set-color-type"><td>

Set color type \[type\]

</td><td>

 -   -   


</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr></tbody>
</table>### Table data properties

These properties configure how table data is presented on Single Score visualizations.

<table id="table_data-props-table"><thead><tr><th>

Field \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

Format values

</td><td>

Opens the formatting values dialog. See the Formatting properties table.

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td><td>

 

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

These properties configure how indicator data is presented on Single Score visualizations.

<table id="table_data-props-indicator"><thead><tr><th>

Field \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

Format values

</td><td>

Opens the formatting values dialog. See the Formatting properties table.

</td></tr><tr><td colspan="2">

Date range options

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

Show change from \[showChangeFrom\]

</td><td>

If **Apply date range** and **Show change** are turned on, sets whether to show the change from the previous score, the aggregate of the previous period, or the score at the start of the previous period.

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td><td>

 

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
</table>### User Analytics Experience data properties

These properties configure how Usage Insights data is presented on Single Score visualizations.

<table id="table_it1_rtn_k5b"><thead><tr><th>

Field \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td class="sub-head" colspan="2">

Metric properties for Usage Insights data sources

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

Format values

</td><td>

Opens the formatting values dialog. See the Formatting properties table.

</td></tr><tr><td class="sub-head" colspan="2">

Date range options for Usage Insights data sources

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td class="sub-head" colspan="2">

Additional settings—User Experience Analytics data sources

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td class="sub-head" colspan="2">

Data update options—Usage Insights data sources

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr></tbody>
</table>### Health Log Analytics data properties

These properties configure how Health Log Analytics data is presented on single score visualizations.

<table id="table_data-props-indicator"><thead><tr><th>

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

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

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

These properties apply to Single Score visualizations for all data sources. Access them through the **Format values** link under Metric.

|Field \[property\]|Description|
|------------------|-----------|
| | |
| | |
| | |
| | |
| | |
| | |
| | |

## Single Score visualization component events

Select event handlers to configure the actions \(events\) provided with the  component.

The Events tab shows the events used by the  component. To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the  actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

### Event descriptions

<table id="table_msr_kpn_pnb"><thead><tr><th>

Event

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Visualization Clicked

</td><td>

Dispatched when the visualization is clicked.Payload:

-   [ItemSelectedPayload](https://developer.servicenow.com/dev.do#!/reference/now-experience/tokyo/shared-components/now-vis-score-wrapper/uib-config%23typedefs-ClickEventPayload) – Payload of the action dispatched when the visualization is clicked.

Payload type: `{title: string, type: string, params: PayloadParams, data: PayloadData}`

-   PayloadBreakdown - Breakdowns represented as a json object.

Payload type: `{sysId: string, elements: Array.<string>}`

-   PayloadParams – Parameters of the clicked visualization.

Payload type: `{table: string, query: string, indicatorSysid: string, breakdowns: Array.<PayloadBreakdown>, domain: string, aggregate: string, scoreDate: string}`

-   PayloadData - Payload from the data point \(timestamp, element name, value, color, cssColor\) is dispatched when clicking a visualization. For example, clicking on a data point in a timeseries chart passes the timestamp and value in the payload.

Payload type: `{change: string, elements: Array.<string>, value: string, color: string, cssColor: string}`


</td></tr></tbody>
</table>