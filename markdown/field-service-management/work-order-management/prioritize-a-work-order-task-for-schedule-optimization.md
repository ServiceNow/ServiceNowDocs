---
title: Prioritize a work order task for Schedule Optimization
description: Add penalties and values to a work order task to define the importance of the task.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/work-order-management/prioritize-a-work-order-task-for-schedule-optimization.html
release: brazil
product: Work Order Management
classification: work-order-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manage work order tasks, Prepare work orders, Use, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Prioritize a work order task for Schedule Optimization

Add penalties and values to a work order task to define the importance of the task.

## Before you begin

An admin must [Configure the policy to enable dispatchers to prioritize work order tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/configure-the-policy-to-enable-dispatchers-to-prioritize-work-order-tasks.md).

Role required: wm\_dispatcher

## About this task

Optimization penalties and values are only used for Schedule Optimization.

## Procedure

1.  Navigate to **All** &gt; **Field Service** &gt; **Work Order** &gt; **All Work Order Tasks**.

2.  Select the work order task that you want to prioritize.

3.  Select the **Scheduling** tab.

4.  On the form, fill in the fields.

<table id="id_yty_gbw_klc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Scheduling preference

</td><td>

Preferred method by which work order tasks are prioritized during scheduling. The options available are:-   Prioritize Rating
-   Prioritize ETA
-   Prioritize Nearest


</td></tr><tr><td>

Scheduling method

</td><td>

Scheduling method used to assign the work order task such as Schedule Optimization, intelligent task recommendation, dynamic scheduling, route optimization, or manual assignment.

</td></tr><tr><td>

Allow overtime

</td><td>

Authorizes additional work time that exceeds the regular working hours.

</td></tr><tr><td>

Optimization value

</td><td>

Value that is utilized to guide the Schedule Optimization engine in prioritizing a task for scheduling purposes. Higher numbers indicate higher priority.

</td></tr><tr><td>

Penalty due

</td><td>

Due date marking the commencement of penalties for Schedule Optimization on the engine. This date is automatically populated when there is an active Task SLA on the task. This date can be added or changed manually.

</td></tr><tr><td>

Penalty fixed cost

</td><td>

Total fixed penalty cost incurred after the penalty due date has passed.

</td></tr><tr><td>

Penalty per minute cost

</td><td>

Penalty cost incurred every minute after penalty due date has passed. The penalty due date must be entered. If the penalty due field is empty, the fixed cost will be used.

</td></tr></tbody>
</table>    For a list of field descriptions on a work order task, see [Create a work order task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/work-order-management/t_CreateAWorkOrderTask.md)

5.  Select **Update**.


