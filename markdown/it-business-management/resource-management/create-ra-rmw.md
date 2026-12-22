---
title: Create resource assignments and operation resource assignments in Resource Management Workspace
description: Create and assign resource assignments and operation resource assignments from Resource Management Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/resource-management/create-ra-rmw.html
release: brazil
product: Resource Management
classification: resource-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Using Resource Management Workspace, Use, Resource Management Workspace, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create resource assignments and operation resource assignments in Resource Management Workspace

Create and assign resource assignments and operation resource assignments from Resource Management Workspace.

## Before you begin

Role required: resource\_user, resource\_manager, It\_project\_manager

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

1.  Navigate to **Workspaces** &gt; **Resource Management Workspace**.

2.  Select the Resource cards icon \(\[Omitted image "rmw-resource-cards-L1-icon.png"\] Alt text: Resource cards icon.\) from the menu and open a resource card.

3.  Create resource assignments using one of the following options.

<table id="choicetable_ibq_nxx_bcc"><thead><tr><th align="left" id="d269202e137">

Option

</th><th align="left" id="d269202e140">

Procedure

</th></tr></thead><tbody><tr><td id="d269202e146">

**Create a resource assignment**

</td><td>

1.  Select **New** or select **New Resource Assignment** from the more actions list.
2.  On the New Resource Assignment form, fill in the fields.

For a description of the field names, see [New Resource Assignment form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/resource-management/create-ra-form-rmw.md).

</td></tr><tr><td id="d269202e182">

**Create operational resource assignment**

</td><td>

1.  Select **New operational Assignment** from the more actions list.
2.  On the New Operational Assignment form, fill in the fields.

For a description of the field names, see [New Operational Assignment form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/resource-management/create-op-ra-form-rmw.md).

</td></tr></tbody>
</table>4.  Select **Submit**.


## Result

Resource assignment is created. You can filter and view this assignment in the lower tray of Unassigned tasks.

An assignment made for a resource from the resource board must be within the selected date range. If so, it shows up nested under the selected resource in real-time.

**Parent Topic:**[Using Resource Management Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/resource-management/using-rmw.md)

