---
title: Create an engagement milestone
description: Create milestones for an engagement to track the progress of an engagement. You can also add audit tasks to a milestone.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/audit-management/create-milestones.html
release: brazil
product: Audit Management
classification: audit-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Audit milestone management, Audit Management overview, Audit Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create an engagement milestone

Create milestones for an engagement to track the progress of an engagement. You can also add audit tasks to a milestone.

## Before you begin

Activate the Advanced Audit plugin.

Role required: sn\_audit.manager

## Procedure

1.  Navigate to **All** &gt; **Audit** &gt; **Engagements**.

2.  Open the engagement for which you want to create a milestone.

3.  Click the Milestones related list.

4.  Click **New**.

5.  On the form, fill in the fields.

<table id="table_r2w_hbm_5mb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

Unique number of the milestone. This number is automatically generated.

</td></tr><tr><td>

Type

</td><td>

Audit milestone type. The choices are:-   Scoping
-   Planning
-   Fieldwork
-   Follow up
-   Reporting
-   Closure


</td></tr><tr><td>

Name

</td><td>

Name of the milestone.

</td></tr><tr><td>

Assignment group

</td><td>

Group responsible for the milestone. The group members must have the sn\_audit.user role.

</td></tr><tr><td>

Assigned to

</td><td>

Person responsible for working on the milestone.

</td></tr><tr><td>

State

</td><td>

State of the milestone. The default state is **Open**.

</td></tr><tr><td>

Percent complete

</td><td>

Percentage of milestone completion. When a value is entered in this field, the state changes to **Work in progress**.

</td></tr><tr><td>

Parent

</td><td>

Parent engagement of the milestone.

</td></tr><tr><td>

Key milestone

</td><td>

Option to mark the milestone as important.

</td></tr><tr><td>

Auto complete and close

</td><td>

Option to mark the milestone as close complete when all the associated audit tasks are completed and closed. If this option is enabled, then the percent complete is automatically updated as per the number of tasks marked as closed complete.

</td></tr><tr><td>

Description

</td><td>

Brief description of the milestone.

</td></tr><tr><td class="sub-head" colspan="2">

Schedule

</td></tr><tr><td>

Due date

</td><td>

Expected completion date of the milestone.

</td></tr><tr><td>

Completion date

</td><td>

Actual completion date of the milestone.

</td></tr><tr><td>

Closed date

</td><td>

Actual close date of the milestone.

</td></tr><tr><td class="sub-head" colspan="2">

Activity

</td></tr><tr><td>

Worknotes

</td><td>

Worknotes for the milestone.

</td></tr><tr><td>

Additional comments \(Customer visible\)

</td><td>

Comments related to the milestone, if any.

</td></tr></tbody>
</table>6.  Save the form.

    The Audit Tasks related list appears.

7.  On the Edit Members form, move the required audit tasks from the available audit tasks in the Collection column to the Audit Tasks List column, and then click **Save**.

    The milestone is created.


