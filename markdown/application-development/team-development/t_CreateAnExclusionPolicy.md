---
title: Create an exclusion policy
description: Create an exclusion policy to prevent pushes or pulls to particular instances in the team development hierarchy.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/team-development/t\_CreateAnExclusionPolicy.html
release: brazil
product: Team Development
classification: team-development
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [Configure, Team Development, Application planning, Classic app development, Building applications]
---

# Create an exclusion policy

Create an exclusion policy to prevent pushes or pulls to particular instances in the team development hierarchy.

## Before you begin

Role required: none

## Procedure

1.  Navigate to **All** &gt; **Team Development** &gt; **Exclusion Policy**.

2.  Select **New**.

3.  On the Exclusion Policy form, fill in the fields.

<table id="table_s5f_fmb_bq"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Unique description of the policy.

</td></tr><tr><td>

Policy

</td><td>

When the policy applies. Options include:-   Push only
-   Push and Pull
-   Pull only


</td></tr><tr><td>

Remote Instance

</td><td>

Specific remote instance to ignore changes from during pull operations. If left empty, changes from all remote instances are ignored.

</td></tr><tr><td>

Table

</td><td>

Table to ignore changes for.

</td></tr><tr><td>

Conditions

</td><td>

Any additional criteria a change must meet to be ignored other than the table name. This field appears only when the **Policy** is **Push only**.

</td></tr></tbody>
</table>4.  Select **Submit**.


