---
title: Delete a crew in Dispatcher Workspace
description: Delete a crew that you no longer need in Dispatcher Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/field-service-scheduling/delete-crew-in-dw.html
release: brazil
product: Field Service Scheduling
classification: field-service-scheduling
topic_type: task
last_updated: "2026-11-25"
reading_time_minutes: 1
breadcrumb: [Crew operations, Using Dispatcher Workspace, Assigning tasks from Dispatcher Workspace, Scheduling and dispatching, Use, Field Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Delete a crew in Dispatcher Workspace

Delete a crew that you no longer need in Dispatcher Workspace.

## Before you begin

-   No work order task can have the crew in its **Assigned crew** field, including closed tasks. To unassign the crew from a task, clear the **Assigned crew** field of the task.
-   Role required: wm\_admin

## About this task

Deleting a crew can't be undone. If you want to stop using a crew but keep its record, clear the **Active** check box on the crew record instead. You can't deactivate a crew that has an active task assignment.

**Note:** You can't delete a crew that is referenced in a work order task, including closed tasks.

## Procedure

1.  Navigate to **All** &gt; **Field Service Management** &gt; **Dispatching** &gt; **Dispatcher Workspace**.

2.  Select the **List** icon \(\[Omitted image "list-icon-black.png"\] Alt text: List icon.\).

3.  In the **List** panel, navigate to **Dispatching** &gt; **My Crews**.

4.  Open the crew that you want to delete.

5.  Select the **More** actions icon \(\[Omitted image "more\_actions.png"\] Alt text: More actions icon.\) and then select **Delete**.

6.  In the Confirmation dialog box, select **OK**.


## Result

The crew is deleted along with its members, including the leader. The crew's links to its groups are also deleted, but the groups themselves aren't.

