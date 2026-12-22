---
title: Disable function field creation
description: Configure a system property to remove the ability to create function fields in the Report Designer.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/reporting/disable-function-field-creation.html
release: brazil
product: Reporting
classification: reporting
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Report on function fields, Advanced Core UI reporting topics, Core UI Reporting, Reporting, dashboards, and Performance Analytics in the Core UI, Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Disable function field creation

Configure a system property to remove the ability to create function fields in the Report Designer.

## Before you begin

Role required: admin.

## Procedure

1.  Navigate to **All** &gt; **sys\_properties.list**.

2.  Search for the property **glide.report.enable\_function\_field\_ui**.

3.  Select the property's name to open its form.

4.  Set the property's value to `false`.

5.  Select **Update**.


## Result

The option to configure function fields doesn’t appear in the Report Designer for any user.

**Parent Topic:**[Report on function fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/reporting/function-fields-reporting.md)

