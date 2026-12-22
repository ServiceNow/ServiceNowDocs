---
title: Multiple metrics in time series data visualizations
description: If you are showing multiple metrics in a time series data visualization, you can set the group by, visualization type, and Y-axis scale for each metric. You can also have filters on a dashboard apply only to specific metrics.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/chart-options-multi-metrics.html
release: brazil
topic_type: concept
last_updated: "2026-11-06"
reading_time_minutes: 3
keywords: [multiple metrics, time series, chart options]
breadcrumb: [Time series visualizations, Create, Data visualizations, Platform Analytics experience, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Multiple metrics in time series data visualizations

If you are showing multiple metrics in a time series data visualization, you can set the group by, visualization type, and Y-axis scale for each metric. You can also have filters on a dashboard apply only to specific metrics.

**Note:** Additional data sources must use the same unit as the first metric. Otherwise, only the first metric is used in the visualization.

\[Omitted video\] Description: Multiple metrics being added to a time series visualization

## Group-by element labels with multiple metrics

For time series visualizations, group-by element labels differ between single and multiple metric visualizations. For a single metric, the labels show only the group-by field or breakdown name. For multiple metrics, the names are prefixed with the metric label. If more than one metric has the same label, the metric labels are duplicated. \(If no group-by fields or breakdown are defined, the metrics are numbered.\)

To disambiguate metrics on the same data source in group-by element labels, give the metrics custom labels.

\[Omitted image "ts-multi-metric-labels.png"\] Alt text: Time series data visualization with two metrics on one data source. Both metrics have custom labels.

## Separate visualization for each metric

When you have a data visualization with more than one data source, you have a separate metric for each data source. In time series data visualizations, you can select a separate visualization type for each metric, to make the visualization easier to read. In each Metric tile, selecting the visualization icon opens a list of visualization types to choose from.

\[Omitted image "ts-chart-choice-multi-metrics.png"\] Alt text: Metrics tile when there are 2 metrics, showing visualization selection menu.

**Note:** When a Data snapshots indicator is selected, the Metrics component is the same as the source table.

Dot-walk fields are limited to those fields defined in the snapshot indicator's source.

## Multiple Y-axes

In some time series, the difference between the range of values of metrics makes it difficult to read the metrics when they share the same Y-axis scale. In this case, you can have separate Y-axis scales for the metric. Add a Y-axis for a metric by selecting the More options icon in the metric tile. Be sparing with this function, however, because having too many Y-axis scales also makes the visualization difficult to read. Also, be sure to give a short but clear label for each Y-axis if you have more than one.

\[Omitted image "ts-metric-multi-addaxis.png"\] Alt text: Adding Y-axis visualizations for each metric.

## Group by per metric

You can also set separate group-by values for each metric.

\[Omitted image "dv-group-by-per-metric.png"\] Alt text: Dialog setting different breakdowns for two different indicators as group-bys.

If you have no more than three metrics, you can also set alternative group-bys. You can select any field or breakdown that can apply to any of your metrics. The dialog where you select the alternative group-bys says how many of your selections apply to each metric. In runtime, the viewer can select a group-by for each metric, but only from the choices that can apply to that metric.

\[Omitted image "dv-alt-groupby-multi-metric.png"\] Alt text: Selecting alternative group-bys for two metrics.

## Follow filters per metric

If **Follow filters** is activated on a time series or bar visualization that shows multiple metrics, the configuration panel shows an expandable item called **Follow filters per metric**. Expand this item to toggle filter following on or off for each metric.

For example, consider a bar visualization that shows the Number of open problems and the Average age of open problems. You can configure this visualization so that the Number of open problems follows any applicable filters on a dashboard, but the Average age of problems does not.

\[Omitted image "dv-follow-filters-per-metric.png"\] Alt text: Bar visualization configured so that of two metrics, one follows filters on a dashboard and one does not.

**Parent Topic:**[Create time series data visualizations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/create-dv-time-series-ac.md)

