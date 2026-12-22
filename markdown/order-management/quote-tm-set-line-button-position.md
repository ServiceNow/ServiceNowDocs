---
title: Set the location of a line-level button
description: Control whether a line-level button displays at the start or end of a quote line in ServiceNow Quote Experience.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/quote-tm-set-line-button-position.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [Layouts, ServiceNow Quote Experience, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set the location of a line-level button

Control whether a line-level button displays at the start or end of a quote line in ServiceNow Quote Experience.

## Before you begin

Role required: admin

## About this task

Line-level buttons display at either the start or end of a quote line, in a left-aligned or right-aligned action column. By default, a line-level button displays at the end of a quote line. Use this procedure to set the location to the start of a quote line.

For a description of layout elements and their properties, see [Quote transaction layouts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-tm-layouts.md).

## Procedure

1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction** &gt; **Layouts**.

2.  Create a layout or open one.

    To create a layout, see [Create a quote transaction layout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-tm-create-layout.md).

    The layout opens on the **Arrange Layout** tab with the **Visual Editor** button selected by default.

3.  In the lineGridMain-Line Level Buttons section of the layout, select a line-level button or select the **+** icon to add one.

4.  In the **Line Button Properties** dialog, for **Action Column Location**, select **Left**.

    \[Omitted image "cpq-quote-tm-set-position10.png"\] Alt text: Line Button Properties dialog box showing Action Column Location set to Left

5.  Expand the Raw Value section to view the line-level button's YAML.

    ```
    uiEffect:
      type: reconfigure
      target: modal
      options:
        actionLocation: header
    location: start
    ```

    `location: start` is added to the YAML file for the line-level button. When you select **Right**, the `location` property is removed from the layout YAML and from Raw Value.

6.  Save the layout.

7.  Deploy the blueprint.


## Result

The line-level button displays at the start of a quote line in a left-aligned action column.

**Note:**

To set the location using the Code Editor instead, select the **Code Editor** on the **Arrange Layout** tab and add `location: start` to each line-level button in the layout YAML. To have the button display on the right \(the default\), omit the `location` property.

The following YAML places the Reconfigure line-level button at the start of a quote line.

```
lineLevelButtons:
  - variableName: reconfigureLine
    label: Reconfigure line
    uiEffect:
      type: reconfigure
      target: modal
      options:
        actionLocation: header
    location: start
```

