---
title: Publish a schedule plan for visibility into team coverage
description: Generate a preview of your schedule plan and publish it so that your agents can see their shifts and schedules ahead of time. You can unpublish a schedule to make changes and then publish it again.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/workforce-optimization-for-it-service-management/publish-schedule-wfo-itsm.html
release: brazil
product: Workforce Optimization for IT Service Management
classification: workforce-optimization-for-it-service-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Scheduling your teams' work, Scheduling, Workforce Optimization for ITSM, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Publish a schedule plan for visibility into team coverage

Generate a preview of your schedule plan and publish it so that your agents can see their shifts and schedules ahead of time. You can unpublish a schedule to make changes and then publish it again.

## Before you begin

**Important:** Starting with the Brazil release, Workforce Optimization for ITSM is being prepared for future deprecation. It will be hidden and no longer installed on new instances but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

Role required: sn\_shift\_planning.admin

## About this task

You can make a copy of a schedule and update it to create a new schedule. Updates could include modifying the schedule start and end dates as well as adding or removing shifts or agents.

When you make a copy of the schedule, the following updates are automatically made to the schedule copy:

-   The start date is set to the current date and the end date to 30 days from the current date.
-   The schedule state changes to **Draft**. You can make the necessary changes to the shift and click **Save**.
-   The schedule only displays agents in the assignment group of the current logged in user.

You can also unpublish a schedule make updates, and then publish it again.

When you unpublish a schedule:

-   If the start date is the either the current date or had occurred in the past, the schedule state remains as **Published** and the end date changes to tomorrow.
-   If the start date is in the future, the application changes the schedule state to **Draft**.
-   If you delete one or more groups in a schedule plan, all agents who are part of the deleted groups are removed from the shifts in the schedule. After you remove the groups, the schedule changes to draft state and the team calendar refreshes with the updated data.

## Procedure

1.  Navigate to **All** &gt; **Workforce Optimization for ITSM** &gt; **Manager Workspace**.

2.  Click the Schedule icon \(\[Omitted image "schedule-icon.png"\] Alt text: Schedule icon\).

3.  Generate a schedule preview.

    1.  Click the **Team Calendar** tab.
    2.  Click the show schedules icon \( \[Omitted image "show-schedules-icon.png"\] Alt text: Show Schedules icon.\)to display in the contextual side panel.
    The team calendar refreshes and generates the preview when you save a work shift.

4.  Publish a schedule.

    1.  Select a schedule and edit the schedule if necessary.
    2.  Edit the schedule if necessary and click **Save**.
    3.  Click **Publish**.

        **Note:** You can click **Delete** in **Draft** state and delete the schedule if you no longer need it.

    All the schedules that are in **Draft** state move to **Published** state. You can view the published schedule in the team calendar.

    **Note:** You can use pagination to scroll through your agents' schedules.


**Parent Topic:**[Scheduling your teams' work in Workforce Optimization for ITSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/workforce-optimization-for-it-service-management/scheduling-configurable-workforce-optimization-itsm.md)

