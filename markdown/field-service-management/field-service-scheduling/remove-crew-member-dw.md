---
title: Remove a crew member from a planned crew in Dispatcher Workspace
description: Remove a member from a planned crew in Dispatcher Workspace when the member no longer works with that crew.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/field-service-scheduling/remove-crew-member-dw.html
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

# Remove a crew member from a planned crew in Dispatcher Workspace

Remove a member from a planned crew in Dispatcher Workspace when the member no longer works with that crew.

## Before you begin

Role required: wm\_crew\_moderator

## About this task

You can't remove the crew leader. To remove the current leader, first select a different leader in the **Leader** field of the crew record.

Removing a member doesn't update work order tasks that are already assigned to the crew. The removed member remains in the task assignees of those tasks and continues to appear on those tasks in the Dispatcher Workspace calendar.

## Procedure

1.  Navigate to **All** &gt; **Field Service Management** &gt; **Dispatching** &gt; **Dispatcher Workspace**.

2.  Select the **List** icon \(\[Omitted image "list-icon-black.png"\] Alt text: List icon.\).

3.  In the Lists panel, navigate to **Dispatching** &gt; **My Crews**.

4.  Open the crew from which you want to remove the member.

5.  Select the **Members** tab.

6.  Select the check box next to the member that you want to remove.

7.  In the Members list, select **Remove** to release the member from the crew.

    If **Remove** isn't visible, select the More actions icon \(\[Omitted image "more\_actions.png"\] Alt text: More actions icon.\) in the Members list and then select **Remove**.

    **Important:** The member is removed immediately. No confirmation message appears.


## Result

The member is released from the crew and no longer appears in the **Members** list.

## What to do next

If the crew is undersized, add a member to the crew. For more information, see [Add Field Service crew members in Dispatcher Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/field-service-scheduling/add-crew-members-disp-wrkspc.md).

