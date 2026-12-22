---
title: Aggregate a report on standard deviation
description: When you create a report, you can aggregate the data on several calculations including the number of records, averages, and standard deviation. The standard deviation aggregation shows variation from average values for a duration or numeric field in a visualization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/reporting/aggregate-report-standard-dev.html
release: brazil
product: Reporting
classification: reporting
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Aggregation in Core UI reporting, Core UI Reporting reference, Core UI Reporting, Reporting, dashboards, and Performance Analytics in the Core UI, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Aggregate a report on standard deviation

When you create a report, you can aggregate the data on several calculations including the number of records, averages, and standard deviation. The standard deviation aggregation shows variation from average values for a duration or numeric field in a visualization.

## Before you begin

Role required: itil, report\_user, report\_group, report\_global, report\_admin, or admin. To create a meaningful report, you must have the right to access the data you want to report on.

## Standard deviation

Select **Standard deviation** \(SD\) to see variation from average values for a duration or numeric field. For example, apply the Standard deviation aggregation to business duration of incidents. The report shows deviation from the average business duration of incidents in each priority.

Standard deviation is always expressed in the same unit as the data. In the following example, the data is in time units and so is the aggregation.

\[Omitted image "aggregation-standard-deviation.png"\] Alt text: Bar chart aggregated by Standard deviation with bars representing incident categories and priorities, one showing the standard deviation for critical software incidents of approximately 10 days, 9 hours.

## Procedure

1.  Navigate to **All** &gt; **Reports** &gt; **View / Run**.

2.  Select the report that you want to aggregate.

3.  On the Configure tab, choose **Standard Deviation** from the **Aggregation** list.

4.  Select **Run**.


## Result

The sections of the visualization are grouped by the highest or lowest value for the selected records.

**Parent Topic:**[Aggregation in Core UI reporting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/reporting/aggregation-reporting.md)

