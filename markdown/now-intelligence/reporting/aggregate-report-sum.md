---
title: Aggregate a report on sum
description: When you create a report, you can aggregate the data on several calculations including the number of records, averages, and standard deviation. The sum aggregation shows the sum of the field you aggregate on.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/reporting/aggregate-report-sum.html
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

# Aggregate a report on sum

When you create a report, you can aggregate the data on several calculations including the number of records, averages, and standard deviation. The sum aggregation shows the sum of the field you aggregate on.

## Before you begin

Role required: itil, report\_user, report\_group, report\_global, report\_admin, or admin. To create a meaningful report, you must have the right to access the data you want to report on.

## Sum

Select **Sum** to show the sum of the field you aggregate on. For example, select a duration field. The aggregated data is expressed in terms of days, hours, minutes, and seconds. \(You can configure durations to show the level of detail you want.\) Select an integer field, such as **Priority**, and the data is expressed as a whole number.

\[Omitted image "aggregation-sum-dur.png"\] Alt text: Bar chart aggregated by Sum duration with five bars representing incident categories, one showing the sum duration for software incidents of approximately 100 days, 17 hours.

## Procedure

1.  Navigate to **All** &gt; **Reports** &gt; **View / Run**.

2.  Select the report that you want to aggregate.

3.  On the Configure tab, choose Sum from the **Aggregation** list.

4.  Choose the field to aggregate.

5.  Select **Run**.


## Result

The sections of the visualization are grouped by the sum of the selected records. Select a duration field and the aggregated data is expressed in terms of days, hours, minutes, and seconds. Select an integer field, such as **Priority**, and the data is expressed as whole numbers.

**Parent Topic:**[Aggregation in Core UI reporting](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/reporting/aggregation-reporting.md)

