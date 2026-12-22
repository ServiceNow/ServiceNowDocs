---
title: Delete a crew
description: Delete a crew that you no longer need.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/workforce-optimization-for-field-service/delete-crew-fsm.html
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

# Delete a crew

Delete a crew that you no longer need.

## Before you begin

-   No work order task can have the crew in its **Assigned crew** field, including closed tasks. To unassign the crew from a task, clear the **Assigned crew** field of the task.
-   Role required: wm\_admin

## About this task

Deleting a crew can't be undone. If you want to stop using a crew but keep its record, clear the **Active** check box on the crew record instead. You can't deactivate a crew that has an active task assignment.

## Procedure

1.  Navigate to the **My Crews** module based on your role.

    -   Manager: Navigate to **Field Service** &gt; **Manager** &gt; **My Crews**.
    -   Dispatcher: Navigate to **Field Service** &gt; **Dispatching** &gt; **My Crews**.
2.  Open the crew that you want to delete.

3.  Select **Delete**.

4.  In the Confirmation dialog box, select **OK**.


## Result

The crew is deleted along with its members, including the leader. The crew's links to its groups are also deleted, but the groups themselves aren't.

