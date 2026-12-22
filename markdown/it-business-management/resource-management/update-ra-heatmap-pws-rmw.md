---
title: Update resource assignments using Project Workspace
description: Use the allocation heatmap capability in Project Workspace to view and update the resource allocation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/resource-management/update-ra-heatmap-pws-rmw.html
release: australia
product: Resource Management
classification: resource-management
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 3
breadcrumb: [Manage resource assignments from Project Workspace, Use, Resource Management Workspace, Project Portfolio Management, Strategic Portfolio Management]
---

# Update resource assignments using Project Workspace

Use the allocation heatmap capability in Project Workspace to view and update the resource allocation.

## Before you begin

Role required: it\_project\_manager

## About this task

The **Allocation heatmap** toggle button provides a detailed breakdown of the allocation of an individual resource. The allocation heatmap represents the total utilization of a resource for a week or month. By default, allocation information is displayed for the week. This information helps project managers to plan their resources effectively at the project or task level.

Integrate your ServiceNow® instance with your organization's Microsoft Teams to enable collaboration of your projects and resource allocations in Microsoft Teams. With the Microsoft Teams integration, you can communicate with the project team members and share real-time updates on the project and resource allocation status. For more information, see [Setting up PPM collaboration for Microsoft Teams](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-management/setup-collab-ppm-msteams.md).

When you update a resource assignment, the system checks the employment dates of the resource against the assignment dates. The result depends on the resource and on how the dates overlap.

For a user-based resource assignment, the following use cases apply:

-   No employee profile: If the resource has no employee profile, the system does not save the assignment. Generate an employee profile for the resource, and try again.
-   Resource unavailable for the whole assignment: For example, the employment end date is before the assignment start date. The system does not save the assignment. Select another resource or change the dates.
-   Resource leaves during the assignment: The employment end date falls between the assignment start and end dates. The system saves the assignment and informs you that the resource is not allocated for the complete duration.
-   Resource joins during the assignment: The employment start date falls after the assignment start date and on or before the assignment end date. The system saves the assignment and gives you the same information.

The system informs you about a partial allocation only when the assignment has effort.

For a group resource assignment, the system checks each member of the group separately. If the employment start or end date of a member falls within the assignment dates, the system informs you about that member. If several members are affected, the system informs you about each one. If the employment of a member ended before the assignment start date, the system does not inform you about that member.

## Procedure

1.  [Create resource assignments using Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/create-resource-assignment-prj-wksp.md).

2.  View the resource allocations in the heatmap by enabling the **Allocation heatmap** toggle button.

    You can switch from the week view to the month view based on your requirement.

3.  Edit the desired field and select anywhere on the data grid to save the details.

    Work allocation is based on capacity. The allocations are color-coded to display the availability of the resources as shown here. These colors help to identify the availability of the resource for a particular task.

    \[Omitted image "heatmap-legend.png"\] Alt text: heatmap -legend

4.  Edit the resource allocation window by selecting the allocation hours cell.

    \[Omitted image "resource-allocation-cell.png"\] Alt text: allocation-hours-cell

    Enable the **Show actuals** toggle to view the actuals of each resource. The actuals can't be edited from Project Workspace.

5.  From the resource allocation window, view and track the assigned **Project**, **Owner**,**Task**, and **Task effort** of a resource.

    The resource allocation is made according to the schedule of the resource, provided that the resource has a schedule.

    The Allocation heatmap modal provides the **Resource status**, **Remaining capacity**, and **Utilization** columns to support resource managers in evaluating task efforts.

6.  Send a direct message to the project owner on Microsoft Teams by selecting the **Project Owner** field.

    \[Omitted image "resource-allocation-window.png"\] Alt text: resource-allocation-window

    **Note:** The **Project Owner** field can only be selected if your ServiceNow® instance is integrated with your organization's Microsoft Teams. Resource assignments on demands are visible in the allocation window both before and after they become projects.


**Parent Topic:**[Manage resource assignments from Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/resource-management/use-ra-rmw.md)

**Related topics**  


[Create resource assignments using Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/create-resource-assignment-prj-wksp.md)

