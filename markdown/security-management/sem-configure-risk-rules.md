---
title: Create a risk calculator and rules
description: Create a risk calculator for a findings table, and then add risk rules to the calculator. The rules assign a Risk rating to findings.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/security-management/sem-configure-risk-rules.html
release: australia
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
breadcrumb: [Configure rules to manage findings, Implement, Unified Security Exposure Management, Security Operations]
---

# Create a risk calculator and rules

Create a risk calculator for a findings table, and then add risk rules to the calculator. The rules assign a **Risk rating** to findings.

## Before you begin

Role required: See [Access control lists \(ACLs\) for administration rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/sem-acls-for-admin-rules.md)

## Procedure

1.  Navigate to **Workspaces** &gt; **Security Exposure Management Workspace** &gt; **Administration** &gt; **Rules** &gt; **Risk calculators**.

2.  Select **Review** on the **Risk calculators** tile.

3.  Select **New** to create a risk calculator.

<table id="table_prioritization_group_form"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the risk calculator.

</td></tr><tr><td>

Applies to

</td><td>

The findings table to which the risk rules apply. The list shows only the tables for which you have an administrator role. The options are **Vulnerable Item**, **Application Vulnerable Item**, **Container Vulnerable Item**, and **Test Result**. Create a separate calculator for each findings table that you want to prioritize.

</td></tr><tr><td>

Target field

</td><td>

Field to be used for risk score calculation.

</td></tr><tr><td>

Active

</td><td>

When selected, the calculator is active.**Note:** Only one risk calculator can be active for a table. If another calculator is already active for the table, the system deactivates it when you save this calculator as active.

</td></tr><tr><td>

Description

</td><td>

Description of the risk calculator.

</td></tr></tbody>
</table>4.  Select **Save**.

    The calculator opens and the **Applies to** field becomes read-only. The calculator form now shows a **Risk rules** list.

5.  In the **Risk rules** section, select **New** and fill in the fields.

<table id="table_prioritization_rule_form"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td colspan="2">

**Details**

</td></tr><tr><td>

Name

</td><td>

Name of the new risk rule.

</td></tr><tr><td>

Calculator

</td><td>

Risk calculator to which the rule belongs. The calculator determines the findings table to which the rule applies. This field is read-only and is automatically set when you create the rule from a risk calculator.

</td></tr><tr><td>

Active

</td><td>

When selected, the rule is active.

</td></tr><tr><td>

Order

</td><td>

Number that determines the sequence in which the rules in the calculator are evaluated. Default value is 1000.

</td></tr><tr><td colspan="2">

**If this condition is met**

</td></tr><tr><td>

Condition type

</td><td>

Type of condition for the rule.-   **Filter**: Basic filter conditions for determining whether to use the rule or not.
-   **Filter group**: Set of multiple conditions that are used together. Select an existing filter group. The filter group must be for the same table as the prioritization calculator.
-   **Script \(Advanced option\)**: Scripted condition used to determine when to apply this rule. The script returns true when the finding matches the rule and false when it doesn't.


</td></tr><tr><td>

Condition

</td><td>

Condition for the rule. You can add multiple conditions to refine the rule. You must define a condition to save the rule. This field appears when **Filter** is selected. Select a field, an operator, and a value.Select **New condition set** to add another set of conditions.

</td></tr><tr><td colspan="2">

**Set these values**

</td></tr><tr><td>

Value type

</td><td>

How the risk rating is set: -   **Basic**: Sets **Risk score** to the value that you select.
-   **Scoring criteria**: Sets the criteria to add risk scores.
-   **Script \(Advanced option\)**: Uses a script to set the value.


</td></tr></tbody>
</table>6.  Select **Save**.

7.  Select **Reapply** on the risk calculator to apply the rules to findings ingested before the rule was created.

    -   New rules apply automatically to findings as they're ingested. Use **Reapply** to also apply the rules in the calculator to existing findings.
    -   Multi-threaded jobs are run.

**Parent Topic:**[Configure rules to manage findings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/security-management/sem-configure-rules-manage-findings.md)

