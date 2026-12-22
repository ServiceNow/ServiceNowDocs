---
title: Create rank configuration for high-level planning
description: To enable high-level planning on a table that is not a planning item in Strategic Planning Workspace, create a rank configuration for the global rank column of the table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/scenario-planning-in-spw/create-rank-configuration-enable-high-level-planning.html
release: brazil
product: Scenario Planning in SPW
classification: scenario-planning-in-spw
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [High-level planning configuration in Strategic Planning, Configure, Portfolio Planning in Strategic Planning Workspace, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create rank configuration for high-level planning

To enable high-level planning on a table that is not a planning item in Strategic Planning Workspace, create a rank configuration for the global rank column of the table.

## Before you begin

[Create global rank column for high-level planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/scenario-planning-in-spw/create-global-rank-field-to-enable-high-level-planning.md).

Role required: admin

## About this task

Create a configuration for the global\_rank column for the table that you want to enable for high-level planning. Completing this task would allow you assigning a global rank value to the records of this table.

In this task, consider the example of creating a rank configuration for the Strategic Priority \[sn\_gf\_strategy\] table.

## Procedure

1.  Navigate to **All** &gt; **rank\_configuration.list**.

    A list of tables that have a configuration for their Global rank field is shown.

2.  Select **New**.

3.  On the form, fill in the fields.

<table id="table_fjy_wfd_cxb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Table

</td><td>

Table that you want to enable high-level planning.For example, Strategic Priority \[sn\_gf\_strategy\]

</td></tr><tr><td>

Column

</td><td>

Global rank column of your table.

</td></tr></tbody>
</table>4.  Select **Submit**.


## What to do next

Create a portfolio plan configuration for your high-level planning table. See [Create portfolio plan configuration for high-level planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/scenario-planning-in-spw/create-portfolio-plan-configuration-for-high-level-planning.md).

