---
title: Create prioritization calculators and rules
description: Create a prioritization calculator for a findings table, and then add prioritization rules to the calculator. The rules assign a Priority rating to findings, independently of the finding's risk rating.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/sem-create-edit-prioritization-rules.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Configure rules to manage findings, Implement, Unified Security Exposure Management, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create prioritization calculators and rules

Create a prioritization calculator for a findings table, and then add prioritization rules to the calculator. The rules assign a **Priority rating** to findings, independently of the finding's risk rating.

## Before you begin

Role required: See [Access control lists \(ACLs\) for administration rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-acls-for-admin-rules.md)

## Procedure

1.  Navigate to **Workspaces** &gt; **Security Exposure Management Workspace** &gt; **Administration** &gt; **Rules** &gt; **Prioritization rules**.

2.  Select **Review** on the **Prioritization rules** tile.

3.  Select **New** to create a prioritization calculator:

<table id="table_prioritization_group_form"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the prioritization calculator.

</td></tr><tr><td>

Table

</td><td>

The findings table to which the prioritization rules applies. The list shows only the tables for which you have an administrator role. The options are **Vulnerable Item**, **Application Vulnerable Item**, **Container Vulnerable Item**, and **Test Result**. Create a separate calculator for each findings table that you want to prioritize.

</td></tr><tr><td>

Active

</td><td>

When selected, the calculator is active.**Note:** Only one prioritization calculator can be active for a table. If another calculator is already active for the table, the system deactivates it when you save this calculator as active.

</td></tr><tr><td>

Description

</td><td>

Description of the prioritization calculator.

</td></tr></tbody>
</table>4.  Select **Save**.

    The calculator opens and the **Table** field becomes read-only. The calculator form now shows a **Prioritization rules** list.

5.  Select **New** and fill in the fields on the form to create **Prioritization rules**.

<table id="table_prioritization_rule_form"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td colspan="2">

**Details**

</td></tr><tr><td>

Name

</td><td>

Name of the new prioritization rule.

</td></tr><tr><td>

Active

</td><td>

When selected, the rule is active.

</td></tr><tr><td>

Prioritization calculator

</td><td>

The prioritization calculator to which the rule belongs. The calculator determines the findings table to which the rule applies. This field is read-only and is automatically set when you create the rule from a prioritization calculator.

</td></tr><tr><td>

Description

</td><td>

Description of the new prioritization rule.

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

Condition for the rule, such as **Risk score** or **Risk rating** ranges, or asset attributes. You can add multiple conditions to refine the rule. You must define a condition to save the rule. This field appears when **Filter** is selected. Select a field, an operator, and a value.Select **New condition set** to add another set of conditions.

</td></tr><tr><td colspan="2">

**Set these values**

</td></tr><tr><td>

Value type

</td><td>

How the priority rating is set: -   **Basic**: Sets **Priority rating** to the value that you select.
-   **Script \(Advanced option\)**: Uses a script to set the value.


</td></tr><tr><td>

Priority rating

</td><td>

Priority rating to assign to findings that match this rule. Select **P1** through **P6**, where P1 is the highest priority and P6 is the lowest. You can also select **None** to set the priority rating to None instead of leaving it empty.

</td></tr></tbody>
</table>6.  Select **Save**.

7.  Select **Reapply** on the prioritization calculator to apply the rules to findings ingested before the rule was created.

    New rules apply automatically to findings as they're ingested. Use **Reapply** to also apply the rules in the calculator to existing findings.


## What to do next

To prioritize findings in another findings table, repeat these steps to create a calculator for that table.

A finding's **Priority rating** can also be set manually, overriding the rule-assigned value. A manual change is recorded in the finding's work notes. A rule-based change is recorded only when the **sn\_sec\_calculator.risk\_score\_changes\_add\_worknote** system property is set to true.

**Related topics**  


[Assigning priority ratings to findings using prioritization rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-configure-prioritization-rules.md)

[Prioritizing vulnerabilities and other findings using roll-up calculators](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sem-prioritizing-vulnerabilities-other-findings.md)

