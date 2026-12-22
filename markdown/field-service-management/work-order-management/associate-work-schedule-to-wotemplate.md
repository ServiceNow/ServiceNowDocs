---
title: Associate work order template to a work schedule
description: Map a single or multiple work order templates to a planned work schedule. Add conditions to identify the relevant templates for the planned work records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/field-service-management/work-order-management/associate-work-schedule-to-wotemplate.html
release: australia
product: Work Order Management
classification: work-order-management
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [Configure work plans, Planned Work Management, Set up work orders and tasks, Configure, Field Service Management]
---

# Associate work order template to a work schedule

Map a single or multiple work order templates to a planned work schedule. Add conditions to identify the relevant templates for the planned work records.

## Before you begin

Role required: sn\_fsm\_planned\_wm.planned\_work\_admin and model\_manager

Configure a work schedule. For more information, see [Configure a work schedule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/work-order-management/configure-work-plan.md).

## About this task

For example, to fulfill the maintenance requirement of two MRI machines from different brands, at the same time. You must create a schedule for these machines and then map it to different work order templates. Add conditions so that the schedule can identify the appropriate template to generate work orders that are specific to each MRI machine.

**Note:** When grouping of work orders is enabled for a work plan, you can add conditions only on the fields that are selected as criteria for grouping of work orders. For more information, see [Add grouping criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/work-order-management/add-grouping-criteria.md).

## Procedure

1.  Navigate to **All** &gt; **Field Service** &gt; **Planned Work Management** &gt; **Plans**.

2.  Open a plan from the list of work plans.

3.  In the Planned Work Schedules related list, select a schedule to which you want to associate a work order template.

4.  In the Planned Work Schedule Templates related list, select **New**.

5.  On the form, fill in the fields.

<table id="table_vxv_csf_25b"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Model

</td><td>

Work order template to be associated with the planned work schedule.

</td></tr><tr><td>

Schedule

</td><td>

Planned work schedule to which you’re adding the template.This field is automatically set to the selected planned work schedule.

</td></tr><tr><td>

Table

</td><td>

Table that is associated with the corresponding work plan of this planned schedule.This field is automatically set to the table name selected for the work plan.

</td></tr><tr><td>

Condition

</td><td>

Filter conditions to determine the work order template to be used to create work orders based on the planned schedule.

</td></tr></tbody>
</table>6.  Select **Submit**.


## Result

Work orders created by the scheduled jobs running on the associated work schedule contain the selected template.

## What to do next

[Create planned work records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/work-order-management/create-planned-work-records.md)

**Related topics**  


[Associate task plan template to a work schedule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/field-service-management/work-order-management/map-schedule-to-task-template.md)

