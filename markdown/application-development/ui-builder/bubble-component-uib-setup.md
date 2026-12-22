---
title: Bubble visualization component setup
description: The bubble chart is a visualization type within the component. Bubble charts show table data along an x-y graph representing two fields, with colors for an optional third field. The size of the bubbles reflects the metric.Select the data source, the fields of the x and y axes, and the field for the bubble size in these properties. Also configure data update and chart appearance.Select event handlers to configure the actions \(events\) provided with the .
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ui-builder/bubble-component-uib-setup.html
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

# Bubble visualization component setup

The bubble chart is a visualization type within the  component. Bubble charts show table data along an x-y graph representing two fields, with colors for an optional third field. The size of the bubbles reflects the metric.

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

3.  Select the Horizontal or Vertical Bar **Data Visualization Type**.

    The available data sources and properties change depending on the selected chart type.

4.  Click **Add data source** to select a table or indicator data source to base a visualization on.

5.  Add filters to the data as needed.

6.  Click **Add this source** to add your selected data source.

7.  Enter static input in the input fields by typing in the content or selecting it from a drop-down list.

    See the sections on each visualization type to see configurations options available based on the selected data source.


**Parent Topic:**[UIB Setup Information](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/ui-builder/uib-setup-information.md)

## Bubble visualization component properties

Select the data source, the fields of the x and y axes, and the field for the bubble size in these properties. Also configure data update and chart appearance.

<table id="id_rmw_jbq_frb"><tbody><tr><td>

 

</td></tr></tbody>
</table>|Field \[property\]|Description|
|------------------|-----------|
| | |
| | |
| | |

**Note:** Bubble visualizations support multiple data sources, but all must be of the same type, such as table.

<table id="table_mbj_xc3_dvb"><thead><tr><th>

Field \[property\]

</th><th>

Description

</th></tr></thead><tbody><tr><td class="sub-head" colspan="2">

Metric \(bubble size\)

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

 

</td></tr><tr><td>

Format values

</td><td>

Opens the formatting values dialog. See the Duration Formatting Options table.

</td></tr><tr><td class="sub-head" colspan="2">

Dimensions \(values in the groupBy\[dimension.id\] property\)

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
</table>| | |
|---|---|
| | |
| | |
| | |
| | |
| | |

<table id="table_bf2_rn3_dvb"><thead><tr><th>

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

 

</td></tr><tr id="set-color-type"><td>

Set color type \[type\]

</td><td>

 -   -   


</td></tr><tr><td>

 

</td></tr></tbody>
</table>## Bubble visualization component events

Select event handlers to configure the actions \(events\) provided with the .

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


</td></tr></tbody>
</table>