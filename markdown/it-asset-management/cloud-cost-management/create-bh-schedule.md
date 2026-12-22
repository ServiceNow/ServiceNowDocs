---
title: Create Business hours schedule
description: Create and apply a Business hours schedule to the cloud resources for enforcing the on/off schedule.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/cloud-cost-management/create-bh-schedule.html
release: brazil
product: Cloud Cost Management
classification: cloud-cost-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Improve resource usage with Business hours, Use, Cloud Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create Business hours schedule

Create and apply a Business hours schedule to the cloud resources for enforcing the on/off schedule.

## Before you begin

**Important:** Starting with Cloud Cost Management v11.0.0, the `sn_change_write` role is no longer inherited by the insights\_admin and insights\_owner roles. Both roles now inherit the `sn_change_read` role instead. As a result, users with these roles can view change requests that are created when a recommendation is scheduled, but they can't create change requests directly. To schedule recommendations, configure a change creator user before using the Recommendations module. For more information, see [Create or migrate a change creator role for Cloud Cost Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/cloud-cost-management/configure-change-creator-ccm.md).

Role required: insights\_admin or insights\_owner

## Procedure

1.  Navigate to **Cloud Cost Management Workspace** &gt; **Operations** &gt; **Administration** &gt; **Business hours schedules**.

2.  Select **New**.

3.  On the form, fill in the fields.

<table id="table_kzc_y24_wxb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Unique name for the schedule.

</td></tr><tr><td>

Time zone

</td><td>

Time zone for the schedule. Default value: Floating, which means that the time zone is relative to whatever process is accessing the item at the time.

When a schedule is defined in a time zone, users in different time zones see the schedule with their own time zone applied.

</td></tr><tr><td>

Parent

</td><td>

Parent schedule that constraints the new schedule.

</td></tr><tr><td>

Application

</td><td>

Application scope of the schedule.Default value: Cloud Insights Core

</td></tr><tr><td>

Type

</td><td>

Text label that describes the purpose of the schedule.

</td></tr><tr><td>

Description

</td><td>

Description of the schedule.

</td></tr></tbody>
</table>4.  Select **Save**.


**Parent Topic:**[Improve resource usage with Business hours](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/cloud-cost-management/improve-res-use-business.md)

