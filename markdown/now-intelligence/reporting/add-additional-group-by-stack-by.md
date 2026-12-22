---
title: Add an additional group by or stack by
description: You can configure a report to let users adjust its grouping and stacking.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/reporting/add-additional-group-by-stack-by.html
release: brazil
product: Reporting
classification: reporting
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 2
breadcrumb: [Advanced Core UI reporting topics, Core UI Reporting, Reporting, dashboards, and Performance Analytics in the Core UI, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Add an additional group by or stack by

You can configure a report to let users adjust its grouping and stacking.

## Before you begin

Role required: itil, report\_user, report\_group, report\_global, report\_admin, or admin. To create a meaningful report, you must have the right to access the data you want to report on.

## About this task

**Note:** This topic refers to Core UI reports, not Platform Analytics data visualizations. In Platform Analytics experience, additional group by functionality is described in the data options for each visualization type.

Configure **Additional group by** and **Stack by** choices that users can select when viewing the chart. Additional group bys can be added to any report that supports group bys \(such as bar or pie\) and to list reports as columns. When you configure an additional group by to a bar or horizontal bar, it is also added as an additional stack by. You can add variables and variable groups as additional group bys.

**Note:**

-   Available **Stack by** fields are limited to catalog variables, reference fields, choice lists, and Boolean values. date/time, integer, long, string, list, and text fields cannot be used as stacked fields.
-   You can see choices in the **Additional group by** list that do not appear in the main **Group by** list. The report does not support grouping or stacking by the extra fields you see. Unlike the main **Group by** choices, the **Additional group by** fields are not filtered. If you select an unsupported field, it has no effect.
-   When you select an Additional Group by field on a report and then export that report, the export shows only the initial group by set on the report. It does not show the additional group by that you have selected.

## Procedure

1.  Navigate to **All** &gt; **Reports** &gt; **View / Run**.

2.  Select a report.

3.  On the Configure tab, select **Additional group by**.

    \[Omitted image "additional-group-by-stack-by.png"\] Alt text: Additional group by example

4.  Move one or more fields to the **Selected** list.

5.  Select a **Stack by** field used to show the relationship of individual items from the selected field to the whole.

    For example, group a bar chart of incidents by **Category** and stack by **Priority**. The viewer can then determine at a glance the proportion of high, medium, and low priority issues for each category.

    Users viewing the report can select one of these fields to group or stack the report data. The report **Group by** and **Stack by** field values are the default choices.

    **Note:** Only bar and horizontal bar reports use stacked data. Other report types allow only grouping.

6.  Arrange the fields in the **Selected** column in the order you want them to appear to users.\[Omitted image "additional-group-by-stack-by-order.png"\] Alt text: Additional group by - ordering example

7.  Select **OK**.

8.  Select **Save**.


**Parent Topic:**[Advanced Core UI reporting topics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/reporting/c_AdvancedReporting.md)

