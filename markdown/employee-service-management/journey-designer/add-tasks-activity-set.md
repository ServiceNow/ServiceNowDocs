---
title: Add tasks to an activity set using Journey designer
description: Add tasks to a Lifecycle Events activity set to personalize an employee’s journey. Adding tasks gives you the flexibility to tailor journeys to individual employee needs without modifying the underlying journey configuration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/journey-designer/add-tasks-activity-set.html
release: brazil
product: Journey Designer
classification: journey-designer
topic_type: task
last_updated: "2026-01-14"
reading_time_minutes: 2
breadcrumb: [Work with journeys in Employee Center, Use, Journey designer, Employee Journey Management, HR Service Delivery, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Add tasks to an activity set using Journey designer

Add tasks to a Lifecycle Events activity set to personalize an employee’s journey. Adding tasks gives you the flexibility to tailor journeys to individual employee needs without modifying the underlying journey configuration.

## Before you begin

An administrator must enable team tasks before you can add tasks to an activity set from the Journey detail page. For more information about enabling this feature, see [Enable team tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/journey-designer/enable-team-tasks.md).

Role required: manager \[sn\_jny.reader or sn\_jny.writer\]

## Procedure

1.  Navigate to **All** &gt; **Employee Center** &gt; **Journeys**.

2.  Select a journey for an employee on your team.

    The Journey detail page for the employee you selected appears.

3.  In the topic header widget, select **Edit Journey**.

    **Tip:** The topic header widget is the widget that reflects the name of the journey.

4.  In the Stages widget, select the activity set to which you want to add a task.

    A corresponding widget that lists the tasks associated with the selected activity set appears.

5.  Select **Add tasks**.

    The Create a new task panel appears.

6.  In the panel, set the following fields.

<table id="table_vhm_cz5_yhc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Task type

</td><td>

The type of task that you want to assign to your employee.Use the drop-down list to select the task that you want to assign. You can select from the following options:

-   **Add a catalog request**
-   **Add a learning assignment**
-   **Add an order guide**
-   **Complete a general to-do**
-   **Schedule a meeting**


</td></tr><tr><td>

Task name

</td><td>

A title for the task that you want to create.

</td></tr><tr><td>

This task is for

</td><td>

The employee to whom you want to assign the task.

</td></tr><tr><td>

Watchlist

</td><td>

Option to add additional employees to be notified about this task.

</td></tr><tr><td>

Task description

</td><td>

Details you want to provide about the task.

</td></tr><tr><td>

Date

</td><td>

Option to specify when the employee must complete the task.

</td></tr><tr><td>

Attachment

</td><td>

A link to attach files that are pertinent to the task.

</td></tr><tr><td>

This task is optional

</td><td>

Check box to specify whether the task is optional.

</td></tr></tbody>
</table>    **Note:** The fields that appear on this panel are dynamic and change based on your selections.

7.  Select **Create task**.

    The task appears in the list of tasks for the selected activity set with a draft label.

8.  In the topic header widget, select **Republish** to publish the task and make it visible to the employee.


**Parent Topic:**[Managers, mentors, and employees work with journeys in the Employee Center](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/journey-designer/jny-working-with-journeys.md)

