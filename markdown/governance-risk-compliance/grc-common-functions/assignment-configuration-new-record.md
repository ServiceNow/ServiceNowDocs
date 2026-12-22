---
title: Create assignment configuration form
description: Use the Assignment Configuration new record form to create auto-assignments for regulatory events of the type regulatory alert.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/assignment-configuration-new-record.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: reference
last_updated: "2026-12-03"
reading_time_minutes: 2
breadcrumb: [Set up an approval configuration record, Approver Configurator for setting up approvals, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create assignment configuration form

Use the Assignment Configuration new record form to create auto-assignments for regulatory events of the type regulatory alert.

<table id="table_ln3_y5g_3rb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the assignment configuration. For example, `Assign manual regulatory alerts to coordinator.`

</td></tr><tr><td>

Applies to

</td><td>

Table that contains the records you want to assign. For example, `Regulatory Alert`. The condition and assignee fields come from this table.

</td></tr><tr><td>

Order

</td><td>

Sequence in which assignment configurations for the same table are evaluated. When more than one configuration matches a record, the configuration with the lowest value is applied. The default is 100.

</td></tr><tr><td>

Description

</td><td>

Purpose of the assignment configuration.

</td></tr><tr><td>

Active

</td><td>

Option to mark the assignment configuration record as active.

</td></tr><tr><td class="sub-head" colspan="2">

**Conditions**

</td></tr><tr><td>

Choose a field

</td><td>

Field to check on each record. For example, to apply the configuration based on how the alert was created, add `Source`.

</td></tr><tr><td>

Operator

</td><td>

How to check the field, such as **is**, **is not**, or **contains**. The available operators depend on the type of field you choose.

</td></tr><tr><td>

Value

</td><td>

Value that the field must match for the configuration to apply. For example, if you choose `Source`, `is`, and `Manual`, the configuration applies only to alerts that are created manually.

</td></tr><tr><td class="sub-head" colspan="2">

**Action**

</td></tr><tr><td>

Assign to

</td><td>

How the assignee is determined.-   **Individuals based on given user or group**: Assigns matching records to the user or group that you specify.
-   **Individuals referenced on user or group**: Assigns each record to the user or group that a field on the record points to.
-   **Individuals based on script logic**: Assigns each record to the user or group that a script returns. Only users with the sn\_grc\_appr.developer role can select this choice or edit these configurations.

</td></tr><tr><td>

User based on

</td><td>

Field on the record that the configuration fills in with the assigned user. For example, `Coordinator`.

</td></tr><tr><td>

Group based on

</td><td>

Field on the record that the configuration fills in with the assigned group. For example, `Assignment group`.

</td></tr><tr><td>

Assignee \(user\)

</td><td>

User to assign. Required when **User based on** is set.-   When **Assign to** is **Individuals based on given user or group**, select the user.
-   When **Assign to** is **Individuals referenced on user or group**, select the field on the record that holds the user, such as `Opened by`.

</td></tr><tr><td>

Assignee \(group\)

</td><td>

Group to assign. Required when **Group based on** is set.-   When **Assign to** is **Individuals based on given user or group**, select the group.
-   When **Assign to** is **Individuals referenced on user or group**, select the field on the record that holds the group.

</td></tr><tr><td>

Script

</td><td>

Script that decides who to assign each record to. Available only when **Assign to** is **Individuals based on script logic**. Only users with the sn\_grc\_appr.developer role can create or edit this script.

</td></tr></tbody>
</table>**Parent Topic:**[Set up an approval configuration record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/set-up-approval-configurator.md)

