---
title: Geomap visualization component setup
description: The component is a visualization type within the Data Visualization component that lets you create geomap visualizations.Configure the of with these properties.The Events tab shows the events used by the Geomap component.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/geomap-component-uib-setup.html
release: brazil
product: UI Builder
classification: ui-builder
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [UIB Setup Information, UI Builder, Builder library, Developing your application, Classic app development, Building applications]
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
solution_area: Platform
solution_area_id: SOLU014
---

# Geomap visualization component setup

The  component is a visualization type within the Data Visualization component that lets you create geomap visualizations.

## Before you begin

Role required: For UI Builder workspace\_admin or ui\_builder\_admin. For Visualization Designer in runtime: any internal role

## Procedure

1.  Define a label for Geomap that differentiates it from other components in the content tree.

    A descriptive label makes finding the component easier in a large list of components. For instructions on using the content tree, see .

2.  Select the Geomap component using one of these methods:

    -   Click anywhere within the component on the page.
    -   Select the label you created for your component in the content tree.
    The configuration options appear in the panel on the right.

3.  Select the geomap **Data Visualization Type**.

    The available data sources and properties change depending on the selected chart type.

4.  Click **Add data source** to select a table data source to base a visualization on.

5.  Add filters to the data as needed.

6.  Click **Add this source** to add your selected data source.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Geomap visualization component properties

Configure the of  with these properties.

To configure the properties, enter either static or dynamic input. Enter dynamic input by selecting the input type.

-   **Data binding**: Links the property to data from another component by using data resources. For details, see .
-   **Scripting**: Creates a scripted property value. For details on scripted values, see .

<table id="id_rmw_jbq_frb"><tbody><tr><td>

 

</td></tr></tbody>
</table>|Field \[property\]|Description|
|------------------|-----------|
| | |
| | |
| |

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

Opens the formatting values dialog.

</td></tr><tr><td>

 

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
| | |
| | |
| | |
| | |

<table id="table_czj_b1d_zxb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>



</td></tr><tr id="ac-dv-sortby"><td>

Map

</td><td>

Map to plot the data.

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

 

</td><td>

 

</td></tr><tr><td>

Set color type \[type\]

</td><td>

Type of color scheme to apply to the component. The choices are:

-   -   Color range: A spectrum of colors between a color for the low values \[minColor\] and a color for the high value \[maxColor\]. You can select these colors from a set of icons, from a list of colors including their icons, or by searching for the color name or hexadecimal value. The colors are taken from the Color Definition \[sys\_report\_color\] table.

</td></tr></tbody>
</table>## Geomap visualization component events

The Events tab shows the events used by the Geomap component.

To view the available events, select **+ Add event mapping**. Select the event in the list to add one or more event handlers.

### Event handlers

Event handlers work with data resources to link the Geomap actions to the data you want to display to your users. Select the event in the list to add one or more event handlers.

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