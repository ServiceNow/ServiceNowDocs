---
title: Create resource assignments using Project Workspace
description: Create an attribute-based resource assignment in the Project Workspace application for any project or project task.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/resource-management/create-ra-pws-rmw.html
release: australia
product: Resource Management
classification: resource-management
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 3
breadcrumb: [Manage resource assignments from Project Workspace, Use, Resource Management Workspace, Project Portfolio Management, Strategic Portfolio Management]
---

# Create resource assignments using Project Workspace

Create an attribute-based resource assignment in the Project Workspace application for any project or project task.

## Before you begin

After a resource assignment is created, a Resource Plan is created automatically in the back-end. The resources are allocated to the project and approved by the Resource Manager. You can edit the assignment throughout the project life cycle.

Role required: it\_project\_manager

## About this task

When you create a resource assignment, the system checks the employment dates of the resource against the assignment dates. The result depends on the resource and on how the dates overlap.

For a user-based resource assignment, the following use cases apply:

-   No employee profile: If the resource has no employee profile, the system does not save the assignment. Generate an employee profile for the resource, and try again.
-   Resource unavailable for the whole assignment: For example, the employment end date is before the assignment start date. The system does not save the assignment. Select another resource or change the dates.
-   Resource leaves during the assignment: The employment end date falls between the assignment start and end dates. The system saves the assignment and informs you that the resource is not allocated for the complete duration.
-   Resource joins during the assignment: The employment start date falls after the assignment start date and on or before the assignment end date. The system saves the assignment and gives you the same information.

The system informs you about a partial allocation only when the assignment has effort.

For a group resource assignment, the system checks each member of the group separately. If the employment start or end date of a member falls within the assignment dates, the system informs you about that member. If several members are affected, the system informs you about each one. If the employment of a member ended before the assignment start date, the system does not inform you about that member.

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

    You can use this option to create a resource assignment using the resource form. On the New Resource Assignment form, fill in the fields and select **Submit**. For a description of the field names, see [New Resource Assignment form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/resource-management/create-ra-form-rmw.md).


## What to do next

[Update resource assignment from Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/update-resource-assignment-pw.md)

**Parent Topic:**[Manage resource assignments from Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/resource-management/use-ra-rmw.md)

**Related topics**  


[Delete a resource assignment from Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/delete-resource-assignment-pw.md)

[Update the resource allocation in a heatmap](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/view-allocations-heatmap-prj-wksp.md)

[Realign resource assignments with project dates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/realign-resource-assignment-to-task.md)

