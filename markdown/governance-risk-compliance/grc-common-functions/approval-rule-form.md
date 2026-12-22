---
title: Approval Rule form
description: Use the Approval Rule form to create an approval rule.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-common-functions/approval-rule-form.html
release: brazil
product: GRC Common Functions
classification: grc-common-functions
topic_type: reference
last_updated: "2026-11-27"
reading_time_minutes: 4
breadcrumb: [Set up an approval rule, Approver Configurator for setting up approvals, Common GRC features, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Approval Rule form

Use the Approval Rule form to create an approval rule.

<table id="table_ln3_y5g_3rb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the approval rule.

</td></tr><tr><td>

Active

</td><td>

Option to include the approval rule when the approvers for the approval level are evaluated. Selected by default.

</td></tr><tr><td>

Description

</td><td>

Brief note about the approval rule.

</td></tr><tr><td>

Source

</td><td>

Table to which the approval rule is applied.The source table and the **Applies to** table of the approval configuration serve different purposes. The **Applies to** table holds the records that are submitted for approval. The source table holds the records that the approval rule queries to determine the approvers. The source table can be the same table as the **Applies to** table, or a different table that references it.

</td></tr><tr><td>

Additional condition

</td><td>

Filter conditions applied on the source table.

</td></tr><tr><td>

Query using field

</td><td>

Field that connects the approving table and the source table.This field appears and is mandatory only when the source table is different from the **Applies to** table of the approval configuration. Select a reference field on the source table that points to the **Applies to** table. If you select a field that references a different table, an error message is displayed and the record isn't saved.

</td></tr><tr><td>

Approver type

</td><td>

Type of approver.-   Specific approvers: Your choice of approvers. Select the approvers in the **Users** field, the **Group** field, or both.
-   Approver from source: Users or groups from the source table. Select the **User field**, the **Group field**, or both to identify the approvers in the source table.
-   Dynamic approvers: Approvers selected dynamically from any table by applying a filter condition, an advanced dynamic condition, or both.
-   Scripted approvers: Script to determine approvers. See the script shown as an example below.\[Omitted image "approval-rule-sample-script.png"\] Alt text: Sample script.

**Note:**

For security reasons, the BCM admin doesn’t have write access to the **Script** field on the Approval Rule form. Only the Approver Configurator developer \[sn\_grc\_appr.developer\] role has create and write access to the **Script** and **Dynamic condition** fields on the Approval Rule form. The Approver Configurator admin \[sn\_grc\_appr.admin\] role has read access to these fields. To set up an approval rule that uses scripted approvers or an advanced dynamic condition, you need the Approver Configurator developer role, which contains the Approver Configurator admin role.

If you have the BCM admin role, you can set up an approval rule only with the following types of approvers from the Approver type list:

-   Specific approvers
-   Approver from source

For more information on the roles in the GRC: Approver Configurator application, see [Roles installed with GRC: Approver Configurator](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/roles-installed-with-approver-configurator.md).

</td></tr><tr><td>

Approval required from

</td><td>

One or more stakeholders from whom the approval is required.Select **All** to require a response from every approver, or **Anyone** to require a response from any one approver. A rejection by any approver rejects the approval level.

</td></tr><tr><td class="sub-head" colspan="2">

**Approvers** \(appears for every approver type except Scripted approvers\)

</td></tr><tr><td>

Users

</td><td>

One or more users designated as approvers.This field is available only if the Approver type is **Specific approvers**.

</td></tr><tr><td>

Group

</td><td>

Group of approvers.This field is available only if the Approver type is **Specific approvers**.

</td></tr><tr><td>

Approvers from

</td><td>

Approver table. This field is available only if the Approver type is **Approver from source** or **Dynamic approvers**. When the Approver type is **Approver from source**, this field is set to the source table and is read-only.

</td></tr><tr><td>

Filter by

</td><td>

Conditions to filter records from the approver table.This field is available only if the Approver type is **Dynamic approvers**.

</td></tr><tr><td>

Advanced

</td><td>

Option to set a scripted dynamic condition.This field is available only if the Approver type is **Dynamic approvers**.

</td></tr><tr><td>

Dynamic condition

</td><td>

Script field to apply advanced filter on approver table.This field is available only if the Approver type is **Dynamic approvers** and the **Advanced** option is selected.

</td></tr><tr><td>

User field

</td><td>

User reference or list of approvers from the approver table.This field is available only if the Approver type is **Approver from source** or **Dynamic approvers**.

</td></tr><tr><td>

Group field

</td><td>

User group reference as approver from the approver table.This field is available only if the Approver type is **Approver from source** or **Dynamic approvers**.

</td></tr><tr><td class="sub-head" colspan="2">

**Scripted approvers** \(appears only when the Approver type is Scripted approvers\)

</td></tr><tr><td>

Script

</td><td>

Script to determine approvers. This field is available only if the Approver type is **Scripted approvers**. The script runs once for each source record that matches the approval rule. In the script, **parent** is the source record. To select approvers, add their sys\_ids to the predefined **users** and **groups** arrays.

-   **users**: Array of user sys\_ids.
-   **groups**: Array of group sys\_ids.

You can select users, groups, or both. Add each user sys\_id with a separate users.push\(\) call, and each group sys\_id with a separate groups.push\(\) call.

In this example, the script selects the owner of the source record as a user approver and its assignment group as a group approver.

```
(function execute(parent, users, groups) {
                                users.push(parent.getValue('owner'));
                                groups.push(parent.getValue('assignment_group'));
                                })(parent, users, groups); 
```

If the script adds no approvers, the approval rule selects no approvers. If no rule in an approval level selects approvers, approvers for that level and all later levels aren't evaluated. If the script throws an error, the error is written to the system log.

</td></tr></tbody>
</table>**Parent Topic:**[Set up an approval rule for the approval level](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-common-functions/set-up-approval-rules.md)

