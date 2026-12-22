---
title: Resource assignment form
description: Use this form to create resource assignments from Project Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/project-workspace/pw-resource-assignment-form.html
release: brazil
product: Project Workspace
classification: project-workspace
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Form field information for Project Workspace, Project Workspace reference, Project Workspace, Project Portfolio Management, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Resource assignment form

Use this form to create resource assignments from Project Workspace.

<table id="table_v5p_d5w_bxb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Resource

</td><td>

Category of resource. To request any member of group or user, select the name from the resource list.

</td></tr><tr><td>

Effort Type

</td><td>

Type of effort selected during the creation of resource assignment. If you select any of the following choices, then a field is displayed for that choice.-   Hours
-   FTE
-   Person days

For example, if you select **Hours**, then the **Hours** field is displayed.

</td></tr><tr><td>

Effort

</td><td>

Effort of the resource assignment.-   If you select **Hours**, the number of allocated hours for a selected resource is displayed.
-   If you select **FTE**, the number of units for the full-time equivalent value for a selected resource is displayed. By default resource assignment is created with 1 FTE \(1FTE=8 hours\) effort.
-   If you select **Person days**, the number of days for the selected resource is displayed.

</td></tr><tr><td>

Name

</td><td>

Name of the resource assignment. If you leave this field empty, the system populates it with the resource assignment number and its attributes.

</td></tr><tr><td>

Start date

</td><td>

Start date for the resource assignment. By default, this field shows the **Planned start date** of the associated project record or task record. If both planned and actual start dates are available on the project tasks, the actual dates are considered by default for resource assignment start date.

</td></tr><tr><td>

End date

</td><td>

End date for the resource plan. By default, the date is derived from the **Planned end date** of the associated project record or task record. Edit the default date, if necessary. If both planned and actual end dates are available on the project tasks, the actual end dates are considered by default for resource assignment.

</td></tr><tr><td>

Role

</td><td>

Role associated with a role resource assignment. **Note:** You can define project-specific roles for the team members based on their skills and competencies.

</td></tr><tr><td>

Group

</td><td>

Group associated with the resource assignment.**Note:** When you select a group in the resource field, the assignment is created for all the members of the group. You can associate roles, skills, locations, and other attributes to groups, which then apply to users within a group. Groups can also be assigned as primary groups based on your requirements.

</td></tr><tr><td>

Skill

</td><td>

Skills that the requested resources possess to allocate the resources to the resource assignment.

</td></tr><tr><td>

Resource status

</td><td>

State of the resource assignment.**Note:** If the resource assignment is for a user or group, then the assignment is created in the Pending state.

If the assignment is attribute-based, then the assignment is created in the Unassigned state.

</td></tr><tr><td>

Employee Type

</td><td>

Type of employee. For example, internal or external resources.

</td></tr><tr><td>

Allocation status

</td><td>

Status of the resource allocation. This field is automatically set to **Allocated**.

</td></tr><tr><td>

Task

</td><td>

Task to which the assignment applies. If the resource assignment was created from a project task, the task number appears here.

</td></tr><tr><td>

Top task

</td><td>

Parent task for which the assignment is created.

</td></tr><tr><td>

Resource allocation

</td><td>

Allocation number of the resource.

</td></tr><tr><td>

Assignment type

</td><td>

Type of resource assignment.-   Group
-   User

</td></tr><tr><td>

Allocation type

</td><td>

Type of allocation.-   Monthly
-   Weekly

For example, if you select **Monthly**, the allocation hours are split evenly for the month and if you select **Weekly**, the allocation hours are split evenly for the week.

</td></tr><tr><td>

Offset

</td><td>

Difference between actual or planned start date of project or task and resource assignment start date.

</td></tr><tr><td>

Notes

</td><td>

Additional details about the resource assignment to help the resource manager or project manager.

</td></tr></tbody>
</table>**Parent Topic:**[Form field information for Project Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/project-workspace/form-field-information-for-project-workspace.md)

