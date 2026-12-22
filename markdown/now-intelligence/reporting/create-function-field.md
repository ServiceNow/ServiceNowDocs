---
title: Create a function field
description: Create a function field to be able to group and stack a report by the results of the field's calculation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/reporting/create-function-field.html
release: brazil
product: Reporting
classification: reporting
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Report on function fields, Advanced Core UI reporting topics, Core UI Reporting, Reporting, dashboards, and Performance Analytics in the Core UI, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Create a function field

Create a function field to be able to group and stack a report by the results of the field's calculation.

## Before you begin

Role required: admin, function\_field\_admin

Each function field requires a label, a return type, and a definition. The definition consists of the operation and one or more fields that the operation is performed on.

**Note:** It isn’t possible to change the label or the return type after you save a function field. If necessary, deactivate the function field and start again.

## Procedure

1.  Navigate to **Platform Analytics Administration** &gt; **Core UI artifacts** &gt; **Reports.**

2.  Select the report that you want to add a function field to or create a report to configure a function field on.

    When you configure a function field on a table, it is available anywhere you use the table on the ServiceNow AI Platform, including Platform Analytics experience visualizations on the same table. For example, a function field that calculates the age of open incidents is available for all reports and data visualizations on the incident table.

3.  Select **Edit** to open the Report Designer.

4.  Open the **Configure** tab and select **Configure function field**.

5.  Enter the field name in the search bar to see if someone has already created the function field.

    Hover over the search results to see the function definition.

6.  Select **Create**.

    There can be a maximum of 20 active function fields on the table the report is based on. If the table already has 20 function fields, a creator of one of the fields or a user with the admin role must deactivate or delete one.

7.  Specify the **Label**.

    The label is the name users can see when they group or stack data in a report.

8.  Select the **Return type**.

    The return type is the kind of information the function produces. For example, the `datediff()` function returns a Duration type because it calculates the duration between two dates.

    **Note:** You do not see a message if your return type is not a logical result of the function.

9.  Select the Operation.

    The **Syntax** text box shows the name of the function preceded by `glidefunction:`.

    \[Omitted image "create-ff-01.png"\] Alt text: Create function field window showing Label, Return type, and Add Operation. The subtract operation is highlighted.

10. Select the fields that the function operates on.

    Some functions require only one field; some require two or three fields. See [Report on function fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/reporting/function-fields-reporting.md). Make sure that you separate the fields with commas.

11. When the syntax is correct, you can save the function field.

    When the syntax is incorrect, you see the message: `Syntax error: Invalid expression`. You may also see other messages.

    \[Omitted image "create-ff-02.png"\] Alt text: Create function field window with the Add field option and the Syntax is correct message. The Child incidents field is highlighted.


## Result

Configured function fields appear in the **Group by** and **Additional group by** lists after you save the report.

Use the created function field it in your report or data visualization configuration. For information on using function fields elsewhere on the ServiceNow AI Platform, see [Function field](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/platform-support-functions.md).

**Parent Topic:**[Report on function fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/reporting/function-fields-reporting.md)

