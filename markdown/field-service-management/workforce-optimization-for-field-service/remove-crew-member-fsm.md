---
title: Remove a crew member from a planned crew
description: Remove a member from a planned crew when the member no longer works with that crew.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/field-service-management/workforce-optimization-for-field-service/remove-crew-member-fsm.html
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

# Remove a crew member from a planned crew

Remove a member from a planned crew when the member no longer works with that crew.

## Before you begin

Role required: wm\_crew\_moderator

## About this task

Removing a crew member doesn't update work order tasks that are already assigned to the member. The removed member remains in the task assignees of those tasks.

You can't remove the crew leader. To remove the leader, first select a different leader.

## Procedure

1.  Navigate to the **My Crews** module based on your role.

    -   Manager: Navigate to **Field Service** &gt; **Manager** &gt; **My Crews**.
    -   Dispatcher: Navigate to **Field Service** &gt; **Dispatching** &gt; **My Crews**.
2.  Open the crew from which you want to remove the member.

3.  In the **Members** related list, select the check box next to the member that you want to remove.

4.  Select **Remove** to remove the member from the crew.


## Result

The member is released from the crew and no longer appears in the **Members** list. If the number of active members is now less than the crew size, the message `Crew does not have enough active members` appears.

## What to do next

If the crew is undersized, add a member to the crew. For more information, see [Add Field Service crew members](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/field-service-management/workforce-optimization-for-field-service/add-crew-members.md).

