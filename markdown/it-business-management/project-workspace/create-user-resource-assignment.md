---
title: Create a resource assignment for a user in Project Workspace
description: Use Project Workspace to create a user-based Resource assignment. User records store information about individuals who access your instance or application. These records can be assigned to groups and roles to determine what records and actions can be accessed by individuals.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/project-workspace/create-user-resource-assignment.html
release: brazil
product: Project Workspace
classification: project-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Create resource assignments using Project Workspace, Resource assignments in Project Workspace, Resource planning with Project Workspace, Project Workspace, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create a resource assignment for a user in Project Workspace

Use Project Workspace to create a user-based Resource assignment. User records store information about individuals who access your instance or application. These records can be assigned to groups and roles to determine what records and actions can be accessed by individuals.

## Before you begin

Role required: admin or it\_project\_manager

## About this task

When you create a resource assignment, the system checks the employment dates of the resource against the assignment dates. The result depends on the resource and on how the dates overlap.

For a user-based resource assignment, the following use cases apply:

-   No employee profile: If the resource has no employee profile, the system does not save the assignment. Generate an employee profile for the resource, and try again.
-   Resource unavailable for the whole assignment: For example, the employment end date is before the assignment start date. The system does not save the assignment. Select another resource or change the dates.
-   Resource leaves during the assignment: The employment end date falls between the assignment start and end dates. The system saves the assignment and informs you that the resource is not allocated for the complete duration.
-   Resource joins during the assignment: The employment start date falls after the assignment start date and on or before the assignment end date. The system saves the assignment and gives you the same information.

The system informs you about a partial allocation only when the assignment has effort.

## Procedure

1.  Navigate to **Workspaces** &gt; **Project Workspace** and open a project.

2.  View the resource assignment pane by enabling the **Resource assignments** toggle button.

    **Note:** If the **sn\_pw.enable\_resource\_planning** property is set to true, then the **Resource assignment** toggle button and resource assignment pane are displayed in Project Workspace. The default value is false. You must have the pps\_admin role to enable this property.

3.  From the Planning pane, double-click the **Resource assignees** field for a project task.

    You can assign the resources from both planning and resource assignment pane.

4.  From the resource assignment pane, create a resource assignment for a project or task by selecting **Add resource**.

    You can create a resource assignment for a project from the resource assignment pane only.

5.  From the resource assignee list, select a user or group and press **Enter**.

    When you create a resource assignment, the user or group allocation is based on the selected effort type. For example, when you add a user and the effort type is selected as hours, the allocations are displayed in hours.

    A resource assignment record is created and auto-saved. The resource assignment form auto-populates the project or task information.

6.  From the resource assignment pane, create a resource assignment for a project or task by selecting **New Resource**.

    You can use this option to create a resource assignment using the resource form. On the New Resource Assignment form, fill in the fields and select **Submit**. For a description of the field names, see [New Resource Assignment form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/resource-management/create-ra-form-rmw.md).


**Parent Topic:**[Create resource assignments using Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/create-resource-assignment-prj-wksp.md)

**Related topics**  


[Update resource assignment from Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/update-resource-assignment-pw.md)

[Extend a resource assignment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/extend-resource-assignment-pw.md)

