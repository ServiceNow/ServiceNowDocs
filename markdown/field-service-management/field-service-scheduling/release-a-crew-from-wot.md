---
title: Remove task-specific crew member from a work order task in Dispatcher Workspace
description: Remove a task specific \(ad-hoc\) member from an in-progress work order task in Dispatcher Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/field-service-scheduling/release-a-crew-from-wot.html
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

# Remove task-specific crew member from a work order task in Dispatcher Workspace

Remove a task specific \(ad-hoc\) member from an in-progress work order task in Dispatcher Workspace.

## Before you begin

Role required: wm\_admin, wm\_dispatcher, or wm\_manager

## About this task

Releasing a member doesn't remove the member from the crew or from the task. The crew leader can't be released.

For task-specific crews, removing a member removes the assignee entry automatically unless the task is Closed Complete, Closed Incomplete, or Cancelled.

If the work order task isn't in progress, remove the member from the crew instead. For more information, see [Remove a crew member from a planned crew in Dispatcher Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/remove-crew-member-dw.md).

## Procedure

1.  Navigate to **All** &gt; **Field Service Management** &gt; **Dispatching** &gt; **Dispatcher Workspace**.

2.  Select the **List** icon \(\[Omitted image "list-icon-black.png"\] Alt text: List icon.\).

3.  In the Lists panel, navigate to **Dispatching** &gt; **My Crews**.

4.  Open the crew that's assigned to the work order task.

5.  Select the **Task Assignees** tab.

6.  Select the check box next to the crew member that you want to remove.

7.  Select **Remove**.


## Result

The member is removed and **Work end** field of the task assignee is set to the current time.

