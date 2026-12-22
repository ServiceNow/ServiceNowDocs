---
title: Dial visualization component setup
description: Shows a single data measure as the colored-in part of a semi-circle. The semi-circle represents the range of possible values, from minimum to maximum. The component is a visualization type within the component.Configure the behavior of with these properties.The following properties apply to Dial data visualizations that show table data.The following properties apply to Dial data visualizations that show indicator data.The following properties apply to Dial data visualizations that show Usage Insights data.These properties configure how Health Log Analytics data is presented on dial visualizations.The following formatting properties apply to all dial visualizations.Select event handlers to configure the actions \(events\) provided with the component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/dial-component-uib-setup.html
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

# Dial visualization component setup

Shows a single data measure as the colored-in part of a semi-circle. The semi-circle represents the range of possible values, from minimum to maximum. The  component is a visualization type within the  component.

## Before you begin

Role required: For UI Builder: admin or ui\_builder\_admin. For Visualization Designer in runtime: any internal role

## Procedure

1.  Define a label for your  that differentiates it from other components in the content tree.

    A descriptive label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

    \[Omitted image "image.data-vis-content-tree"\] Alt text: Data Visualization component with label displayed in the content tree

2.  Select the  component, using one of these methods:

    -   Click anywhere within the component.
    -   Select the  label you created for your component in the content tree.
    The configuration options appear in the panel on the right.

3.  Select the dial **Data Visualization Type**.

    The available data sources and properties change depending on the selected chart type.

4.  Click **Add data source** to select a table or indicator data source to base a visualization on.

5.  Add filters to the data as needed.

6.  Click **Add this source** to add your selected data source.

7.  Enter static input in the input fields by typing in the content or selecting it from a drop-down list.

    See the sections on each visualization type to see configurations options available based on the selected data source.

8.  Select the **Events** tab in the setup panel on the right and configure  for the actions provided for the data visualization component.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Dial visualization component properties

Configure the behavior of  with these properties.

To configure the properties, enter either static or dynamic input. Enter dynamic input by selecting the input type.

-   **Data binding**: Enables you to create dynamic property values derived from multiple sources, such as state variables \(@state\) in the page, URL variables \(@context\), or payloads from a data resource \(@data\). For details, see .
-   **Scripting**: Creates a scripted property value. For details on scripted values, see .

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

 

</td></tr><tr><td>



</td></tr><tr><td>

 

</td></tr><tr id="set-color-type"><td>

Set color type \[type\]

</td><td>

 -   -   


</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr></tbody>
</table>|Field \[property\]|Description|
|------------------|-----------|
| | |
| | |

### Table data properties

The following properties apply to Dial data visualizations that show table data.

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

The following properties apply to Dial data visualizations that show indicator data.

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

The following properties apply to Dial data visualizations that show Usage Insights data.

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

These properties configure how Health Log Analytics data is presented on dial visualizations.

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

The following formatting properties apply to all dial visualizations.

|Field \[property\]|Description|
|------------------|-----------|
| | |
| | |
| | |
| | |
| | |
| | |

## Dial visualization component events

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