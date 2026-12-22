---
title: Create a change task
description: You can create change tasks for a change request. A change task is a piece of work related to the change request. For example, there can be tasks to plan the change, implement the change, and test, and review the work.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/change-management/create-a-change-task.html
release: brazil
product: Change Management
classification: change-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 5
keywords: [change task dependency, sequential change tasks, predecessor]
breadcrumb: [Create a change request, Use, Change Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create a change task

You can create change tasks for a change request. A change task is a piece of work related to the change request. For example, there can be tasks to plan the change, implement the change, and test, and review the work.

## Before you begin

Before creating a change task, confirm you have the required roles. If not, contact your administrator to request access.

Role required: itil, admin, or sn\_change\_write

**Note:**

If the change task form is read-only, confirm that you have a required role and that the change request is in an editable state. Editing is not available in certain states, such as **Closed**. For state-based restrictions, see [State model and transitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/c_ChangeStateModel.md).

## About this task

Change tasks can be created manually or from a workflow. The **Change Tasks** related list is displayed by default and includes all manual and workflow-generated change tasks.

To edit existing tasks or create tasks, from the **Related Links** section, select the **Change Tasks** tab and then select **New**.

If the Change task related list is not visible, scroll down the change form or verify that your role has permission to view it. If the list is still not visible, contact your IT administrator to verify your permissions and form configuration.

Change tasks don't have a dependency field. To run change tasks in sequence, create them from a flow or workflow that waits for each task to close before it opens a next task. A task that's waiting for an earlier task is in the **Pending** state. For more information, see [Change flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/change-flows.md).

## Procedure

1.  Navigate to **All** &gt; **Change** &gt; **Open**.

2.  Select the change request to add a change task.

3.  In the **Related Links** section, select **Change Tasks** tab and then, select **New**.

4.  To associate an existing change task with the change request, open the change task record and update the **Change** field to the target change request and save the record.

    **Note:** The **New** button creates a change task and doesn't attach an existing change task. To carry tasks to the new change request, copy the change request. For more information, see [Copy a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/copy-a-change-request.md).

5.  Fill in the fields, as appropriate.

<table id="table_blp_xnl_sy"><thead><tr><th>

Name

</th><th>

Definition

</th></tr></thead><tbody><tr><td>

Configuration item

</td><td>

The configuration item \(CI\) or service that the change task applies to.

</td></tr><tr><td>

Planned start date

</td><td>

The date you plan to begin working on the task.

</td></tr><tr><td>

Planned end date

</td><td>

The date the change task is planned to be completed.If the task type is **Implementation**, the **Planned start date** and **Planned end date** values must fall within the planned start and end dates specified in the change request.

</td></tr><tr><td>

Number of copies

</td><td>

The number of change tasks to generate for each scheduled date.**Note:** This field appears only when you choose **Multiple Dates** option.

</td></tr><tr><td>

Change Task Types

</td><td>

Tasks that are implemented for each phase of work they represent:-   **Planning**: Tasks that plan and prepare the change before implementation.
-   **Implementation**: Tasks that carry out the change. The **Planned start date** and **Planned end date** values must fall within the planned dates of the change request.
-   **Testing**: Tasks that verify the change works as expected.
-   **Review**: Tasks for post-implementation review.
The default workflow generates tasks in type **Planning**.

</td></tr><tr><td>

State

</td><td>

The state of the change task:-   **Pending**: Not yet ready to be worked on. The task is waiting for an earlier task in the flow or workflow to close, or for its scheduled start time. The task moves to **Open** when the earlier task is closed.
-   **Open**: Ready to be worked but not yet started.
-   **In progress**: Actively being worked on.
-   **Closed**: Inactive and closed. Set the **Close code** and **Close notes** fields before you move the task to **Closed**.
-   **Canceled**: No longer required. The task is closed without being completed.


</td></tr><tr><td>

On hold

</td><td>

The **On hold** check box indicates whether the change task is on hold. Provide an **On hold reason** if a change task is placed on hold.

</td></tr><tr><td>

Assignment group

</td><td>

The group that the change task is assigned to.

</td></tr><tr><td>

Assigned to

</td><td>

The user that the change task is assigned to. If an assignment rule applies, the change task is automatically assigned to the appropriate user or group.

</td></tr><tr><td>

Short description

</td><td>

A summary of the task.

</td></tr><tr><td>

Description

</td><td>

A detailed description of the task.

</td></tr></tbody>
</table>6.  To enter work notes for the change task, select the **Notes** tab.

7.  To record the reasons for closing a task, select the **Closure Information** tab and set the **Close code** and **Close notes** fields.

    Each change task is closed individually. The **Close code** applies to the current change task and not to other change tasks on the change request.

    **Important:**

    Close codes and close notes apply to individual change tasks only and do not affect other change tasks on the change request. Once you submit or close a change task, you cannot revert it to an earlier state, such as **Open** or **In Progress**.

8.  Select **Submit**.

    The change task is added to the change request. The assigned user receives a notification that a task was assigned to them.


**Parent Topic:**[Create a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/t_CreateAChange.md)

**Related topics**  


[Create a change request from a configuration item \(CI\)]()

[Create a standard change request from the catalog]()

[Copy a change request]()

[Unauthorized change request]()

[Change flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/change-flows.md)

[Copy a change request](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/copy-a-change-request.md)

