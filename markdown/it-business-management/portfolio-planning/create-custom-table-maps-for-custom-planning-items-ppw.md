---
title: Create a table map
description: Create a table map to define the mapping between tables in Portfolio Planning with the tables in Project Portfolio Management \(PPM\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/portfolio-planning/create-custom-table-maps-for-custom-planning-items-ppw.html
release: brazil
product: Portfolio Planning
classification: portfolio-planning
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create custom mapping configurations, Configuring Portfolio Planning with PPM, Configure, Portfolio Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create a table map

Create a table map to define the mapping between tables in Portfolio Planning with the tables in Project Portfolio Management \(PPM\).

## Before you begin

Role required: sn\_align\_core.apw\_admin

## Procedure

1.  Navigate to **All** &gt; **Portfolio Planning** &gt; **Integrations**.

2.  Select **ServiceNow Internal**.

3.  Create a new table map by selecting **New** in the **Table maps** tab.

4.  In the [Table map form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/portfolio-planning/table-map-form-ppw.md), fill in the fields.

5.  Select **Submit**.


## Result

A new table map is created with your alignment and execution table configurations.

**Note:** To create or update a table map for a planning item type other than demand or project, the SPM Pro license is required. Contact your administrator for more details.

## What to do next

Create a business rule to support export of this new table map configuration to PPM. For more information, see [Create a business rule for a custom table map configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/portfolio-planning/create-a-bussiness-rule-ppw.md).

