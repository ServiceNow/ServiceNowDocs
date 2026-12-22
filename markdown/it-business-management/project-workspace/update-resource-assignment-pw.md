---
title: Update resource assignment from Project Workspace
description: Update a resource assignment that is associated with a project or project task.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/project-workspace/update-resource-assignment-pw.html
release: australia
product: Project Workspace
classification: project-workspace
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 3
breadcrumb: [Resource assignments in Project Workspace, Manage resources, Project Workspace, Project Portfolio Management, Strategic Portfolio Management]
---

# Update resource assignment from Project Workspace

Update a resource assignment that is associated with a project or project task.

## Before you begin

Role required: it\_project\_manager

In resource assignments, any changes made to the status of group resource assignment roll down to all associated child resource assignments status. Similarly, any changes made to the status of child resource assignments automatically roll up to the corresponding group resource assignment status.

## About this task

Before updating a resource assignment, verify the following for accurate and effective resource allocation:

-   Resource availability: Check that the resource has available capacity during the assignment period. Overallocated resources are indicated with a warning icon.
-   Primary attributes: Verify the resource has the required primary attributes such as, skills or roles matching the project task requirements.
-   Existing allocations: Review the resource's current assignments across all projects to avoid conflicts or overutilization.
-   Group vs. individual: If updating a group resource assignment, note that status changes roll down to all child \(individual\) resource assignments. Similarly, individual status changes roll up to the group assignment.
-   Effort changes: If you change the effort on a group resource assignment, the effort is redistributed across all child resource assignments. The same distribution rules that were applied when the assignment was created are used.
-   Assignment status: Verify the assignment is in the correct state \(Requested, Assigned, or Approved\) before making changes.

When you update a resource assignment, the system checks the employment dates of the resource against the assignment dates. The result depends on the resource and on how the dates overlap.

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

3.  On the resource assignment pane, double-click any cell to edit the entire row.

4.  Edit the desired field, and select anywhere on the data grid to save the details.

    The resource assignment is updated in the resource assignment pane.

    When a resource is added on an empty resource assignment, which has more than one Full-time equivalent \(FTE\) effort, then an additional row is created automatically. The resource assignment is auto-updated in both the rows.

    Extend, edit, or delete the resource assignments using the row context menu in resource assignment pane.


**Parent Topic:**[Resource assignments in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/resource-assignments-pw.md)

**Related topics**  


[Extend a resource assignment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/extend-resource-assignment-pw.md)

[Delete a resource assignment from Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/delete-resource-assignment-pw.md)

[Update the resource allocation in a heatmap](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/view-allocations-heatmap-prj-wksp.md)

[Realign resource assignments with project dates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/realign-resource-assignment-to-task.md)

