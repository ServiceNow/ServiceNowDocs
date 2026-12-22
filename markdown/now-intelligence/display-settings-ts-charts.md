---
title: Display settings for time series data visualizations
description: Each time series visualization type has a different set of display settings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/display-settings-ts-charts.html
release: brazil
topic_type: reference
last_updated: "2026-11-13"
reading_time_minutes: 5
keywords: [time series display settings, chart display settings]
breadcrumb: [Time series visualizations, Create, Data visualizations, Platform Analytics experience, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Display settings for time series data visualizations

Each time series visualization type has a different set of display settings.

## Area visualization display settings

<table id="table_gvk_2mr_qtb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Line stroke width

</td><td>

Sets the line stroke width for the items on the chart in pixels.

</td></tr><tr><td>

Disable tooltip

</td><td>

Option to remove tooltips on hover.Default: false

</td></tr><tr><td>

Show only one data point in tooltip

</td><td>

When turned on, the tooltip shows only the data point being hovered over. When turned off, the tooltip shows all data points.Default: Off, except when zoom is 400%, which automatically turns it on.

</td></tr><tr><td>

Show data table

</td><td>

Shows a table with chart and graph data for easier screen reader access. Data includes the percentage of the total for each value, when appropriate.

</td></tr><tr><td>

Show markers

</td><td>

Display a symbol at each data point on the chart to simplify identifying specific values. Available for line, spline, area, and step charts.

</td></tr><tr><td>

Show 0 when no data available

</td><td>

Choose whether to show 0 when there is no value in the selected dataset or for the configuration.**Note:** When enabled, the application fills missing values within an existing time series. However, it does not generate values for timestamps beyond the available dataset. As a result, if the selected date range extends past the last recorded data point, the visualization will not display a trailing 0, because no data point exists for that timestamp.

</td></tr><tr><td>

Show % of total in tooltip

</td><td>

Enable to show the percentage each data point contributes to the total alongside absolute values in the tooltip.

</td></tr><tr><td>

Show continuous line

</td><td>

Available when **Show 0 when no data available** is not selected. When selected and there is no data for a specific time, there is no gap in the chart and it shows continuous line.

</td></tr><tr><td>

Metric data label position

</td><td>

Position of the data labels relative to the data points of the metric. Options are Above, Middle, and Below. Middle centers the label on the data point. The default is Above.

</td></tr><tr><td>

Show overlapping labels

</td><td>

Option to display values that overlap.**Note:** Only available when **Show data labels** is true.

</td></tr></tbody>
</table>## Scatter visualization display settings

<table id="table_v5y_nkv_c2c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Disable tooltip

</td><td>

Option to remove tooltips on hover.Default: false

</td></tr><tr><td>

Show only one data point in tooltip

</td><td>

When turned on, the tooltip shows only the data point being hovered over. When turned off, the tooltip shows all data points.Default: Off, except when zoom is 400%, which automatically turns it on.

</td></tr><tr><td>

Show data table

</td><td>

Shows a table with chart and graph data for easier screen reader access. Data includes the percentage of the total for each value, when appropriate.

</td></tr><tr><td>

Show 0 when no data available

</td><td>

Choose whether to show 0 when there is no value in the selected dataset or for the configuration.**Note:** When enabled, the application fills missing values within an existing time series. However, it does not generate values for timestamps beyond the available dataset. As a result, if the selected date range extends past the last recorded data point, the visualization will not display a trailing 0, because no data point exists for that timestamp.

</td></tr><tr><td>

Show % of total in tooltip

</td><td>

Enable to show the percentage each data point contributes to the total alongside absolute values in the tooltip.

</td></tr><tr><td>

Metric data label position

</td><td>

Position of the data labels relative to the data points of the metric. Options are Above, Middle, and Below. Middle centers the label on the data point. The default is Above.

</td></tr><tr><td>

Show overlapping labels

</td><td>

Option to display values that overlap.**Note:** Only available when **Show data labels** is true.

</td></tr></tbody>
</table>## Column visualization display settings

<table id="table_mjd_wkv_c2c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Chart variation

</td><td>

Select whether to display the group-by values in stacked columns, side-by-side, or normalized. The normalized display shows columns of equal height so you can compare the proportional contribution of each series across time periods.

</td></tr><tr><td>

Disable tooltip

</td><td>

Option to remove tooltips on hover.Default: false

</td></tr><tr><td>

Show only one data point in tooltip

</td><td>

When turned on, the tooltip shows only the data point being hovered over. When turned off, the tooltip shows all data points.Default: Off, except when zoom is 400%, which automatically turns it on.

</td></tr><tr><td>

Show data table

</td><td>

Shows a table with chart and graph data for easier screen reader access. Data includes the percentage of the total for each value, when appropriate.

</td></tr><tr><td>

Show % of total in tooltip

</td><td>

Enable to show the percentage each data point contributes to the total alongside absolute values in the tooltip.

</td></tr><tr><td>

Metric data label position

</td><td>

Position of the data labels relative to the columns. Options are Top, Middle, Bottom, and Above. The default is Above. If a label with the Above position does not fit above a column, it moves to the Top position.

</td></tr><tr><td>

Show overlapping labels

</td><td>

Option to display values that overlap.**Note:** Only available when **Show data labels** is true.

</td></tr></tbody>
</table>Chart variation options:

-   \[Omitted image "dv-column-stacked.png"\] Alt text: A stacked column visualization
-   \[Omitted image "dv-column-side-by-side.png"\] Alt text: A side-by-side column visualization
-   \[Omitted image "dv-column-normalized.png"\] Alt text: A normalized column visualization

## Spline, line, and step visualization display settings

<table id="table_xvh_rlv_c2c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Line stroke width

</td><td>

Sets the line stroke width for the items on the chart in pixels.

</td></tr><tr><td>

Disable tooltip

</td><td>

Option to remove tooltips on hover.Default: false

</td></tr><tr><td>

Show only one data point in tooltip

</td><td>

When turned on, the tooltip shows only the data point being hovered over. When turned off, the tooltip shows all data points.Default: Off, except when zoom is 400%, which automatically turns it on.

</td></tr><tr><td>

Show data table

</td><td>

Shows a table with chart and graph data for easier screen reader access. Data includes the percentage of the total for each value, when appropriate.

</td></tr><tr><td>

Show markers

</td><td>

Display a symbol at each data point on the chart to simplify identifying specific values. Available for line, spline, area, and step charts.

</td></tr><tr><td>

Show 0 when no data available

</td><td>

Choose whether to show 0 when there is no value in the selected dataset or for the configuration.**Note:** When enabled, the application fills missing values within an existing time series. However, it does not generate values for timestamps beyond the available dataset. As a result, if the selected date range extends past the last recorded data point, the visualization will not display a trailing 0, because no data point exists for that timestamp.

</td></tr><tr><td>

Show % of total in tooltip

</td><td>

Enable to show the percentage each data point contributes to the total alongside absolute values in the tooltip.

</td></tr><tr><td>

Show continuous line

</td><td>

When selected and there is no data for a specific time, there is no gap in the chart and it shows continuous line.

</td></tr><tr><td>

Metric data label position

</td><td>

Position of the data labels relative to the data points of the metric. Options are Above, Middle, and Below. Middle centers the label on the data point. The default is Above.

</td></tr><tr><td>

Show overlapping labels

</td><td>

Option to display values that overlap.**Note:** Only available when **Show data labels** is true.

</td></tr></tbody>
</table>**Parent Topic:**[Create time series data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/create-dv-time-series-ac.md)

