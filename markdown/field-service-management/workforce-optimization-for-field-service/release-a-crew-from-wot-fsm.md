---
title: Remove a task-specific crew member from a work order task
description: Remove a task-specific \(ad-hoc\) crew member from an in-progress work order task. The member will then be no longer associated with this task.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/workforce-optimization-for-field-service/release-a-crew-from-wot-fsm.html
release: brazil
product: Workforce Optimization for Field Service
classification: workforce-optimization-for-field-service
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [Crew Operations, Set up workforce, Configure, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Remove a task-specific crew member from a work order task

Remove a task-specific \(ad-hoc\) crew member from an in-progress work order task. The member will then be no longer associated with this task.

## Before you begin

-   The work order task must be in the **Work in Progress** state.
-   Role required: wm\_admin, wm\_dispatcher, or wm\_manager

## About this task

Removing a crew member releases the member from the work order task. The system records the current time as the end of the member's work on the task. The crew leader can't be released.

If the work order task isn't in progress, remove the member from the crew instead. For more information, see [Remove a crew member from a planned crew](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/workforce-optimization-for-field-service/remove-crew-member-fsm.md).

## Procedure

1.  Navigate to the **Work Order Tasks** module based on your role.

    -   Manager: Navigate to **Field Service** &gt; **Manager** &gt; **&gt; Work Order Tasks**.
    -   Dispatcher: Navigate to **Field Service** &gt; **Dispatching** &gt; **&gt; Work Order Tasks**.
2.  Open the work order task that's assigned to the crew.

3.  In the **Task Assignees** related list, select the check box next to the crew member that you want to release.

4.  In the **Task Assignees** related list, select the **Actions on selected rows** list and then select **Release**.

    **Note:** The **Release** action isn't available for the crew leader.


## Result

The **Work end** field of the task assignee is set to the current time and the size of a task-specific crew is set automatically to the number of task assignees.

