---
title: Bar visualization component setup
description: Present data as vertical or horizontal bars or Pareto charts. In general, use horizontal bars to graph nominal data, use vertical bars to graph ordinal data, and use Pareto bars to show the most important dimensions of complex data. Bars are a type of component.Configure the data and presentation of bar visualizations with these properties.The following properties apply to bar data visualizations that show table data.The following properties apply to Bar data visualizations that show indicator data.The following properties apply to Bar data visualizations that show Usage Insights data.These properties configure how Health Log Analytics data is presented on bar visualizations.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/bar-component-setup.html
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
---

# Bar visualization component setup

Present data as vertical or horizontal bars or Pareto charts. In general, use horizontal bars to graph nominal data, use vertical bars to graph ordinal data, and use Pareto bars to show the most important dimensions of complex data. Bars are a type of  component.

## Before you begin

This task assumes you have placed the  on the stage and are ready to configure the  properties and events. For instructions on accessing and using the UI Builder toolbox, see .

Role required: admin or ui\_builder\_admin.

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A descriptive label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.data-vis-content-tree"\] Alt text: component with label displayed in the content tree

2.  Select the , using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The configuration options appear in the panel on the right.

3.  Select the Horizontal, Vertical Bar, or Pareto Bar **Data Visualization Type**.

    The available data sources and properties change depending on the selected chart type.

    **Note:** Pareto bar visualizations only accept one data source, one metric and one groupby. You cannot select **Sort by**since Pareto bar visualizations default by descending.

4.  Click **Add data source** to select a data source to base a visualization on.

5.  Add filters to the data as needed.

6.  Click **Add this source** to add your selected data source.

7.  Enter static input in the input fields by typing in the content or selecting it from a drop-down list.

    See the sections on each  type to see configurations options available based on the selected data source.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Bar visualization component properties

Configure the data and presentation of bar visualizations with these properties.

<table id="id_rmw_jbq_frb"><tbody><tr><td>

 

</td></tr></tbody>
</table>|Field \[property\]|Description|
|------------------|-----------|
| | |
| | |
| | |

**Note:** Bar visualizations support multiple data sources, but they must all be the same type, such as table.

After selecting the data source, configure the appropriate data properties:

-   Table data properties
-   Indicator data properties
-   Usage Insights data properties
-   Health Log Analytics data properties

To find the tables for each of these properties, search for each table title on this page in your browser search function.

|Field \[property\]|Description|
|------------------|-----------|
| | |
| | |
| | |
| | |
| | |
| | |
| | |

<table id="table_qff_hb2_grb"><thead><tr><th>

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

 

</td></tr><tr id="set-color-type"><td>

Set color type \[type\]For Pareto bar charts, only Default and Single color are available.

</td><td>

 -   -   -   -   


</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr></tbody>
</table>### Table data properties

The following properties apply to bar data visualizations that show table data.

<table id="table_data-props-table"><thead><tr><th>

Field \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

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

 

</td></tr><tr><td>

 

</td></tr></tbody>
</table>### Indicator data properties

The following properties apply to Bar data visualizations that show indicator data.

<table id="table_oqd_rvx_k5b"><thead><tr><th>

Field \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td>

 

</td><td>

 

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

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr></tbody>
</table>### User Experience Analytics data properties

The following properties apply to Bar data visualizations that show Usage Insights data.

**Important:** Bar visualizations are only suitable for Events data, not Users or Sessions. Only Events have a value to group by.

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

 

</td></tr><tr><td>

 

</td></tr></tbody>
</table>### Health Log Analytics data properties

These properties configure how Health Log Analytics data is presented on bar visualizations.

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

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr></tbody>
</table>## Bar visualization component events

Select event handlers to configure the actions \(events\) provided with the  component.

Event handlers work with data resources to link the list actions to the data you want to display to your users. Expand the event in the list and add one or more event handlers. For information about event handlers, see .

<table id="table_msr_kpn_pnb"><thead><tr><th>

Event

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Visualization Clicked

</td><td>

Dispatched when the visualization is clicked.Payload:

-   [ItemSelectedPayload](https://developer.servicenow.com/dev.do#!/reference/now-experience/tokyo/shared-components/now-vis-bar-wrapper/uib-config%23typedefs-ClickEventPayload): Payload of the action dispatched when the visualization is clicked.

Payload type: `{title: string, type: string, params: PayloadParams, data: PayloadData}`

-   PayloadBreakdown: Breakdowns represented as a json object.

Payload type: `{sysId: string, elements: Array.<string>}`

-   PayloadParams: Parameters of the clicked visualization.

Payload type: `{table: string, query: string, indicatorSysid: string, breakdowns: Array.<PayloadBreakdown>, domain: string, aggregate: string, scoreDate: string}`

-   PayloadData - Payload from the data point \(timestamp, element name, value, color, cssColor\) is dispatched when clicking a visualization. For example, clicking on a data point in a timeseries chart passes the timestamp and value in the payload.

Payload type: `{elements: Array.<string>, groupBy: Array.<string>, value: string, value: string, color: string, cssColor: string}`


-   Pareto.ClickEventPayload: `{title: string, type: string, nativeEvent: object, params: Pareto.PayloadParams, data: Pareto.PayloadData}`

-   Pareto.PayloadParams: Parameters of the clicked visualization.

Payload type: `{dataSourceType: string, table: string, query: string, indicatorSysid: string, breakdowns:<Pareto.PayloadBreakdown>, domain: string, aggregate: string, scoreDate: string}`

-   Pareto.PayloadData - Payload data of the clicked area. `{value: string, groupBy: string, elements: string}`

Pareto.PayloadBreakdown - Breakdowns represented as a json object.`{sysId: string,elements: string}`


</td></tr></tbody>
</table>