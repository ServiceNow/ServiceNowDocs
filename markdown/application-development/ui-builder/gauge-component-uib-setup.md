---
title: Gauge visualization component setup
description: The is a visualization type within the component that lets you create gauge visualizations. A gauge can be a useful alternative to a visualization if you have a fixed maximum value that you want to indicate progress towards.Configure the behavior of a with these properties.The following properties apply to Gauge data visualizations that show table data.The following properties apply to Gauge data visualizations that show indicator data.The following properties apply to Gauge data visualizations that show Usage Insights data.These properties configure how Health Log Analytics data is presented on gauge visualizations.The following properties are available for formatting all Gauge visualizations. Access them from the Format values link under Metric.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/gauge-component-uib-setup.html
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

# Gauge visualization component setup

The  is a visualization type within the  component that lets you create gauge visualizations. A gauge can be a useful alternative to a  visualization if you have a fixed maximum value that you want to indicate progress towards.

## Before you begin

Role required: For UI Builder: admin or ui\_builder\_admin. For Visualization Designer in runtime: any internal role

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A descriptive label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.data-vis-content-tree"\] Alt text: Data Visualization component with label displayed in the content tree

2.  Select the , using one of these methods:

    -   Click anywhere within the component.
    -   Select the data visualization label you created for your component in the content tree.
    The configuration options appear in the panel on the right.

3.  Select the gauge **Data Visualization Type**.

    The available data sources and properties change depending on the selected chart type.

4.  Click **Add data source** to select a table or indicator data source to base a visualization on.

5.  Add filters to the data as needed.

6.  Click **Add this source** to add your selected data source.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Gauge visualization component properties

Configure the behavior of a  with these properties.

<table id="id_rmw_jbq_frb"><tbody><tr><td>

 

</td></tr></tbody>
</table>|Field \[property\]|Description|
|------------------|-----------|
| | |
| | |
| |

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

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>



</td></tr><tr><td>

 

</td></tr><tr><td class="sub-head" colspan="2">

Ranges

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

Configure ranges \[ranges=\{numberOfRanges:\{id, label\}, rangeColorScheme:\{id, label\}, data:\{range\_1...range\_n\}\}\]

</td><td>

Specifics for a number of ranges to divide the gauge into, default 3. You select the number of ranges, the start and end values of each range, the labels, and the color spectrum.

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td class="sub-head" colspan="2">

Labels

</td></tr><tr><td>

Score label \[scoreLabel\]

</td><td>

The label of the score in the center of the gauge:

-   No label \(None\)
-   The same label as the visualization metric \(Metric label\)
-   The label that you set for the range that the score falls into, in Configure ranges \(Range label\)

 Labels are disabled and replaced by legends at 400% zoom.

</td></tr><tr><td>

Show range limit \[showRangeLimit\]

</td><td>

When true, the limits that you configured for the ranges are shown. If you did not configure any ranges, the default min and max values are shown.

</td></tr><tr><td>

Show range labels \[showRangeLabels\]

</td><td>

When true, any labels you configured for ranges are shown. This property is available only if you configured ranges and specified labels for them.

</td></tr></tbody>
</table>### Table data properties for Gauge visualizations

The following properties apply to Gauge data visualizations that show table data.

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

The following properties apply to Gauge data visualizations that show indicator data.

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
</table>### User Experience Analytics data properties

The following properties apply to Gauge data visualizations that show Usage Insights data.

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

These properties configure how Health Log Analytics data is presented on gauge visualizations.

<table id="table_data-props-indicator"><thead><tr><th>

Field \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

Format values

</td><td>

Opens the formatting values dialog. See the Formatting Properties table.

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

The following properties are available for formatting all Gauge visualizations. Access them from the **Format values** link under Metric.

|Field \[property\]|Description|
|------------------|-----------|
| | |
| | |
| | |
| | |
| | |
| | |

## Gauge visualization component events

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

-   PayloadBreakdown - Breakdowns represented as a json object. Payload type: `{sysId: string, elements: Array.<string>}`
-   PayloadParams – Parameters of the clicked visualization.

Payload type: `{table: string, query: string, indicatorSysid: string, breakdowns: Array.<PayloadBreakdown>, domain: string, aggregate: string, scoreDate: string}`

-   PayloadData - Payload from the data point \(timestamp, element name, value, color, cssColor\) is dispatched when clicking a visualization. For example, clicking on a data point in a timeseries chart passes the timestamp and value in the payload.

Payload type: `{elements: Array.<string>, value: string, color: string, cssColor: string}`


</td></tr></tbody>
</table>