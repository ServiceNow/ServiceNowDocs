---
title: Create a user criteria record for Change Management
description: Create a user criteria record to control user access to widgets.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/change-management/create-user-criteria.html
release: brazil
product: Change Management
classification: change-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Change model management, Explore, Change Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create a user criteria record for Change Management

Create a user criteria record to control user access to widgets.

## Before you begin

Role required: admin

## About this task

A user criteria record on a change model controls access to the model's widgets. The criteria is evaluated only when the record is active and linked to the change model through the **Available For** related list. If either condition is not met, the criteria is not invoked.

## Procedure

1.  Navigate to **All** &gt; **Change** &gt; **Models** &gt; **User Criteria**.

2.  Select **New** to open the record.

3.  On the form, fill the fields.

<table id="table_ryj_1mj_bwb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Unique name for the user criteria record.

</td></tr><tr><td>

Active

</td><td>

Option to make the condition active.

</td></tr><tr><td>

Users

</td><td>

Users to be granted access.

</td></tr><tr><td>

Groups

</td><td>

Groups to be granted access.

</td></tr><tr><td>

Roles

</td><td>

Roles to be granted access.

</td></tr><tr><td>

Companies

</td><td>

Companies to be granted access.

</td></tr><tr><td>

Locations

</td><td>

Locations to be granted access.

</td></tr><tr><td>

Departments

</td><td>

Departments to be granted access.

</td></tr><tr><td>

Match All

</td><td>

Determines whether all elements from each populated criteria field must match. If selected, only users who match all criteria are given access. If cleared, the user must meet one or more of the set criteria to be given access.By default, this check box is cleared so that any condition met provides a match.

</td></tr><tr><td>

Advanced

</td><td>

Displays or hides the **Script** field.

</td></tr><tr><td>

Script

</td><td>

Defines any additional criteria, and returns true or false. This field is available only if **Advanced** is selected.

</td></tr></tbody>
</table>4.  Select **Submit**.

    Add an existing user criteria record to the change model by selecting the **Available For** or **Not Available For** tab and then selecting **Edit**.


**Parent Topic:**[Change model management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/change-management/manage-change-models.md)

