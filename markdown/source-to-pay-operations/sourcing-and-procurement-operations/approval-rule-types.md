---
title: Approval rule types
description: Approval rule types determine the methods by which approvals are created during the purchase requisition process.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/approval-rule-types.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: reference
last_updated: "2026-11-19"
reading_time_minutes: 8
breadcrumb: [Create an approval rule, Sourcing and Purchasing Automation, Explore, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Approval rule types

Approval rule types determine the methods by which approvals are created during the purchase requisition process.

As a procurement administrator, you can define an approval strategy and create approval rules to approve a purchase internally before it’s converted to a purchase order and sent to a supplier. This is a one-place configuration that can drive any kind of approval process that your organization may need.

You can create these approval rule types that go on to determine the conditions under which approval plans are generated and routed:

<table id="table_rxr_hcz_flb"><thead><tr><th>

Approval rule type

</th><th>

Description

</th><th>

Example Scenario

</th></tr></thead><tbody><tr><td>

Dynamic Users or Groups

</td><td>

Approvals are dynamically created and sent to the specified user or group. Approvals are triggered based on the purchasing user's attributes. The approval routing method is restricted to just sending approvals in parallel.

</td><td>

If approval is required from the purchasing user's cost center manager, then at the time when the purchase requisition is sent to pending approval, the rule looks at the record for the user in the **Business Owner** field, dot-walks to the referenced cost center, and sends an approval to whoever is the referenced user in the **Manager** field on the cost center.

</td></tr><tr><td>

Managerial Job Code Hierarchy

</td><td>

Approvals are triggered based on the purchasing user's job code and manager's job code. The approval routing method can be parallel or sequential, and the approval decision method can be all approvers or any approver.

</td><td>

If approval is required from all users up to the user with an authorized code, then an approval is sent to all users within a management hierarchy up to the user with an authorized job code for the approved purchasing limit that covers the total amount of the purchase requisition.

 If approval is required from the most junior user with an authorized code, then an approval is sent to the most junior user within a management hierarchy up to the user with an authorized job code for the approved purchasing limit that covers the total amount of the purchase requisition.

</td></tr><tr><td>

Managerial Hierarchy

</td><td>

Approvals are triggered based on the purchasing user's manager's hierarchy. The approval routing method can be parallel or sequential, and the approval decision method can be all approvers or any approver.

</td><td>

If approval is required from all managers in hierarchy, then an approval is sent to all users in the purchasing user's \(business owner\) management hierarchy up to the job code specified, when the approval trigger conditions are met.

 If approval is required from the direct manager alone, then an approval is sent to the user's manager in the purchasing user's \(business owner\) management hierarchy.

 If approval is required from the most senior manager, then an approval is sent to the most senior manager in the purchasing user's \(business owner\) management hierarchy up to the job code specified.

</td></tr><tr><td>

Specified Users or Groups

</td><td>

Approvals are triggered based on the specified users or groups. The approval routing method is restricted to just sending approvals in parallel.

</td><td>

If approvals for certain purchases must always go to the same people, the rule sends an approval to every user in the **Users** field and to every member of the groups in the **Groups** field.

</td></tr><tr><td>

Cost Center Managers

</td><td>

Approvals are triggered only for purchase requisitions, from multiple cost center managers.​ The approval routing method is restricted to just sending approvals in parallel.

</td><td>

If the cost of a purchase requisition is allocated across many cost centers, approvals are sent to each cost center manager for the cost allocation amount needing approval.

 If an individual item in the purchase requisition has cost allocated across multiple cost centers, all the cost center managers must provide their approval for the amount of that item to be approved.​ The purchase requisition can be partially or completely approved depending on the approval decision for each individual item or purchase line.

 Cost center managers receive email notifications for their approval with details of the purchase and the allocated amount needing approval. They can provide their approval directly from the email, or​ complete their approval in Shopping Hub, Employee Center, Virtual Agent, or Shopping Hub Mobile.

</td></tr></tbody>
</table>## How approvers are chosen

Each rule type picks its approvers differently. A rule creates an approval plan only when it finds at least one approver.

<table id="table_approvers_chosen_a1"><thead><tr><th>

Approval rule type

</th><th>

How the approver is chosen

</th></tr></thead><tbody><tr><td>

Specified Users or Groups

</td><td>

The users in the **Users** field and the members of the groups in the **Groups** field.

</td></tr><tr><td>

Dynamic Users or Groups

</td><td>

The user or group found through each field selected in **Base approvals on**. You can dot-walk, for example from the purchase requisition to its cost center and then to the cost center manager. A field that resolves to a group adds the members of that group. Fields that are empty or can't be resolved are skipped.

</td></tr><tr><td>

Managerial Hierarchy

</td><td>

The rule starts from the user in **Base approvals on** and uses the option in **Send approval request to**:

 -   **Direct Manager**: the manager of that user.
-   **Most Senior Manager** and **All Managers in Hierarchy**: the rule walks up the management chain, one manager at a time, until it reaches the job level in **Up to job level** or runs out of managers. **Most Senior Manager** picks the last manager reached. **All Managers in Hierarchy** picks every manager reached. If **Up to job level** is empty, the walk continues to the top of the chain.

 If the user has no manager, or is already at the job level in **Up to job level**, there is no approver.

</td></tr><tr><td>

Managerial Job Code Hierarchy

</td><td>

The rule compares the total amount of the purchase requisition, in the reference currency, with the authorized job codes and approval limits on the rules. If the job code of the user in **Base approvals on** is authorized for that amount, that user is the approver. Otherwise, the rule walks up the management chain until it finds a manager with an authorized job code:

 -   **All Users up to the User with Authorized Code**: picks every manager reached, including the manager with the authorized job code.
-   **Most Junior User with an Authorized Code**: picks only the first manager with an authorized job code.

 A job code counts as authorized if it's listed in any active Managerial Job Code Hierarchy rule for the same approving object whose approval limit covers the amount, not only in the current rule. Outside an approval rule group, only one Managerial Job Code Hierarchy rule applies to a purchase requisition: the active rule with the lowest approval limit that still covers the requisition total.

 If the chain ends before a manager with an authorized job code is found, there is no approver. If the requisition amount is empty or zero, the rule doesn't walk up the chain.

</td></tr><tr><td>

Cost Center Managers

</td><td>

The manager of each cost center that the lines of the purchase requisition are allocated to. Each manager receives one approval for the total amount allocated to their cost center.

</td></tr></tbody>
</table>## When no approver is found

If a rule applies to a purchase requisition but finds no approver, that rule creates no approval plan and is skipped. If no rule creates an approval plan for a purchase requisition, no approval is requested and the requisition lines are marked as approved.

## Routing and decision methods

Two settings on the rule control how the approval requests reach the approvers and how many approvals are needed:

-   **Approval sequence**: **Send Approvals in Parallel** sends the approval requests to all approvers at the same time. **Send Approvals Sequentially** sends them one at a time.
-   **Approval required from**: **All Approvers Must Approve** requires every approver to approve. **Any Approver Can Approve** requires only one approver to approve.

## When several rules apply

Each approval rule is evaluated separately. A rule applies to the purchase requisition lines that meet its approval trigger conditions, so one requisition can have several approval plans, one for each rule. For Specified Users or Groups, Dynamic Users or Groups, Managerial Hierarchy, and Cost Center Managers rules, the business owner and the person who submitted the requisition are removed from the approvers, unless the business owner is the only approver. For more information, see Self-approved purchases. To trigger rules in a defined order, group them as described in [Approval rule grouping and sequencing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/approval-rule-sequencing.md).

## Self-approved purchases

For requesters who possess the right purchasing authority, job code, or belong to designations that meet a defined purchasing approval matrix, their purchases are self-approved. An audit trail is made available, where an approval plan is created with the approval type as Self Approved, and in the Closed Complete state, though no actual approval tasks are created.

Such requesters can also complete approval tasks, if configured, and provide approvals for invoices from suppliers to be routed for payment. In the Approval Rules form, an admin can configure the need for a requester to provide an explicit approval decision, through the **Allow automatic approval** flag. By default, this flag is checked or set to true, enabling the self-approval functionality, where the requester has the approving authority. However, if the flag is cleared or set to false, the requester is included to be an active approver in the approval engine’s generated approval list, thus overriding the default self-approval functionality. The requester now must provide an explicit approval decision by completing an approval task.

**Note:** In case of any issues related to approvals not getting created as expected, ensure that the flag on the rule is in the correct state and the rule conditions are met.

**Parent Topic:**[Create an approval rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/create-approval-rule.md)

