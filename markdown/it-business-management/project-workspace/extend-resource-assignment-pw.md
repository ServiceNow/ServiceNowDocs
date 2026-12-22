---
title: Extend a resource assignment
description: Extend the date of an allocated resource assignment and allocate resources for the extended period.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/project-workspace/extend-resource-assignment-pw.html
release: australia
product: Project Workspace
classification: project-workspace
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 3
breadcrumb: [Resource assignments in Project Workspace, Manage resources, Project Workspace, Project Portfolio Management, Strategic Portfolio Management]
---

# Extend a resource assignment

Extend the date of an allocated resource assignment and allocate resources for the extended period.

## Before you begin

Role required: resource\_manager

## About this task

Assume that work on a project has started, but there’s a need to extend the date of an allocated resource assignment because the project has been extended. In this scenario, you can extend the date of the allocated resource assignment. The new date by which the resource assignment is extended doesn’t have any impact on the existing allocated hours. While extending the resource assignment, you can specify the new end date and the request type. Based on the request type selected, the required allocated hours are auto-filled.

For example, assume that you allocated 100 hours for 2 months, 50 hours for each month. Now, you want to extend the resource assignment by one month. For the extended month, allocation records are created based on the request type selected.

When you extend a resource assignment, the system checks the new end date against the employment dates of the resource.

-   User-based resource assignment: If the new end date is after the employment end date, the system extends the assignment. It informs you that the resource is not allocated for the complete duration.
-   Group resource assignment: The system checks each member of the group. It informs you separately about each member whose employment start or end date falls within the assignment dates.

## Procedure

1.  Navigate to **Workspaces** &gt; **Project Workspace** and open a project.

2.  Extend the resource assignment using one of the following options.

<table id="choicetable_t2q_fkv_1fc"><thead><tr><th align="left" id="d327914e93">

Option

</th><th align="left" id="d327914e96">

Procedure

</th></tr></thead><tbody><tr><td id="d327914e102">

**From resource assignment pane**

</td><td>

1.  From the resource assignment pane, select the row context menu \(\[Omitted image "icon-row-context-menu.png"\] Alt text: Row context menu.\) of resource assignment record and then select **Extend**.\[Omitted image "extend-resource-assignment-pw.png"\] Alt text: Extend resource assignment.
2.  From the Extend Assignment window, modify the **New end date** and effort.
3.  Select **Extend** to extend the resource assignment.


</td></tr><tr><td id="d327914e143">

**From resource assignment form**

</td><td>

1.  Navigate to **All** and enter enter `sn_plng_att_core_resource_assignment.LIST`.
2.  Select the resource assignment record you want to extend and then select **Extend**. \[Omitted image "extend-resource-assignment-form-view.png"\] Alt text: Extend resource assignment from resource assignment form.

**Note:** You can’t set the assignment's extended end date later than the task end date.

3.  From the Extend Assignment window, modify the **New end date** and effort and select **Ok**.


</td></tr></tbody>
</table>
## Result

-   The assignment end date is updated and allocation is created based on resource's availability.
-   The extended FTE or person days is divided equally for the extended resource period. For the **Hours** effort type, the extended effort is distributed in whole hours across the child resource assignments, and any remaining hours are distributed one hour at a time.

**Parent Topic:**[Resource assignments in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/resource-assignments-pw.md)

**Related topics**  


[Resource assignments in Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/resource-assignments-pw.md)

[Create resource assignments using Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/create-resource-assignment-prj-wksp.md)

[Update resource assignment from Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/update-resource-assignment-pw.md)

[Delete a resource assignment from Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/delete-resource-assignment-pw.md)

[Update the resource allocation in a heatmap](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/view-allocations-heatmap-prj-wksp.md)

[Realign resource assignments with project dates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/project-workspace/realign-resource-assignment-to-task.md)

