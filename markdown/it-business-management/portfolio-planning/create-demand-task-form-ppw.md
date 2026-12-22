---
title: Demand task form
description: The Demand Task form enables you to create or modify a demand task.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/portfolio-planning/create-demand-task-form-ppw.html
release: brazil
product: Portfolio Planning
classification: portfolio-planning
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Forms, Reference, Next Experience for Demand Management in Portfolio Planning, Portfolio Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Demand task form

The Demand Task form enables you to create or modify a demand task.

<table id="demand_task_form_fields"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**Short description**

</td><td>

Brief summary of the task.

</td></tr><tr><td>

**Assignment group**

</td><td>

Team or group responsible for handling the task.

</td></tr><tr><td>

**Number**

</td><td>

System-generated ID number with a configurable prefix.

</td></tr><tr><td>

**Assigned to**

</td><td>

Resource responsible for executing or progressing the task. Only users with the it\_demand\_user, it\_project\_user, sn\_stm.team\_member\_read, or sn\_stm.team\_member\_read\_write role are listed. For more information about the team member roles, see [Managing SPM work in Collaborative Work Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/cwm-team-member-roles.md).

</td></tr><tr><td>

**Priority**

</td><td>

Urgency and importance of the task such as high, moderate, or low.

</td></tr><tr><td>

**Additional assignee list**

</td><td>

Users assigned to the demand task and the single primary resource defined in the **Assigned to** field. The same users that are available for the **Assigned to** field are available for selection.

</td></tr><tr><td>

**State**

</td><td>

Current state of the demand task. All new demand task records are created in the **Open** state.The available values are:

-   Pending
-   Open
-   Work in Progress
-   Closed Complete
-   Closed Incomplete
-   Closed Skipped

</td></tr><tr><td>

**Category**

</td><td>

Category of the demand task.The available values are:

-   Initial review
-   Effort estimate
-   Cost estimate
-   Benefit estimate
-   Risk assessment

</td></tr><tr><td>

**Due date**

</td><td>

Expected completion date and time for the task.

</td></tr><tr><td>

**Actual effort**

</td><td>

Actual time spent on the demand task, derived from the approved time card.If this field doesn't appear by default, you need to customize the Demand Task form.

</td></tr><tr><td>

**Actual cost**

</td><td>

Actual cost of the demand task, derived from hours worked and the hourly rate defined in the rate card. If no rate card is defined, the hourly rate comes from the default labor rate card or default system property.

</td></tr><tr><td>

**Description**

</td><td>

Brief description of the demand task.

</td></tr><tr><td>

**Work notes**

</td><td>

Information about the demand task.

</td></tr></tbody>
</table>