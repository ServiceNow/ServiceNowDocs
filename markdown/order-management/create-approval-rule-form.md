---
title: Create Approval Rule form
description: Field descriptions for the Create Approval Rule form in Advanced Approval Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-approval-rule-form.html
release: brazil
topic_type: reference
last_updated: "2026-12-15"
reading_time_minutes: 4
breadcrumb: [Advanced Approval Management reference, Configure, price, quote, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create Approval Rule form

Field descriptions for the Create Approval Rule form in Advanced Approval Management.

<table id="table_ahv_gbt_j3c"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Functional name of the approver associated with this approval rule, for example, Contract Manager or VP Finance.

</td></tr><tr><td>

Approval trigger condition

</td><td>

Approval condition that triggers this approval rule.

</td></tr><tr><td>

Approval chain

</td><td>

Optional sequence of approval rules that an approval request must meet before the request is fully approved. A rule belongs to an approval chain. If you leave this field empty, the rule is in the General chain, which starts when the request is submitted and runs in parallel with other chains.

</td></tr><tr><td>

Order

</td><td>

Sequence in which the approval rule is triggered within a set of rules. Order is mandatory or relevant when an approval chain is provided. Rules in a chain run one at a time, starting with the lowest Order. The default is 1.

</td></tr><tr><td>

Advanced rule

</td><td>

Option, when selected, for entering a script that identifies the functional approver. Only users with the sn\_adv\_appr\_mgmt.approval\_rule\_admin role can enter an approver using a script.

</td></tr><tr><td>

Scripted approver

</td><td>

Script that returns the approvers for this approval rule. The script receives `headerGr`, the record being approved, and `ruleGr`, this approval rule. Set `answer` to an array of sys\_ids: users from the User \[sys\_user\] table when **Approver type** is User, or groups from the Group \[sys\_user\_group\] table when **Approver type** is Group. This field appears only when **Advanced rule** is selected. Only users with the approval rule admin role can enter a scripted approver.**Note:**

-   Return sys\_ids, not names.
-   Return active users. Inactive users that the script returns aren't removed from the approval plan.
-   If the script returns an empty array, no valid sys\_ids, or a value that isn't an array, such as a single string or a comma-separated string, the rule is left out of the approval plan. No message appears.
-   When **Approver type** is Dynamic, the script isn't used, even if **Advanced rule** is selected.

</td></tr><tr><td>

Description

</td><td>

Brief explanation of the rule. For example the description of the Contract Manager approval rule could be `Reviews contracts and terms`.

</td></tr><tr><td>

Active

</td><td>

Option indicating that the approval rule is in use. To deactivate the approval rule, deselect this option. The approval engine doesn't evaluate inactive rules.

</td></tr><tr><td>

Approver type

</td><td>

Type of approver:-   User: Specific approval user who can approve a request, such as Contract Manager.
-   Group: A group that can approve a request, such as the Contracts group.
-   Dynamic: An approver read from a field on the record being approved, such as a user or group field on the quote. You specify the field in the **Dynamic approver** field.

</td></tr><tr><td>

Dynamic approver

</td><td>

Rule logic that determines the approver dynamically when an approval request is submitted. It's a dot-walkable field from the approval entity such as Quote.

</td></tr><tr><td>

Approval criteria

</td><td>

Option that determines how approval requests are handled:-   All: All designated approvers must approve the request. For a group, every member of the group must approve. This is the default.
-   Anyone: Indicates that only one approver from multiple approvers must approve the request. The first approval from any designated approver completes the step, and the other approvers no longer need to act.

With either option, one rejection rejects the step.

</td></tr><tr><td>

Auto escalate

</td><td>

Option that turns on escalations for the approval rule. Escalation is a mechanism for reassigning an approval request to another approver when the original approver hasn't acted on the request within the defined time set in the **Expected days to complete** field.Auto escalate works only when **Allow escalations** is selected in the approval configuration. For details, see [Approval Configuration form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/approval-configuration-form.md).

</td></tr><tr><td>

Expected days to complete

</td><td>

The number of days, hours, minutes, and seconds that defines the total time allotted to approve or reject the request.The time counts only during the business hours of the escalation schedule. The default Approval Escalation SLA uses the 8-5 weekdays schedule, so a request submitted after business hours starts counting on the next business morning.

</td></tr><tr><td>

Escalation schedule

</td><td>

The escalation schedule to be applied. The default schedule is the Approval Escalation SLA.

</td></tr><tr><td>

Escalation type

</td><td>

Type of approver for the escalation:-   User: Specific approval user who can approve a request, such as Contract Manager.
-   Group: A group that can approve a request, such as the Contracts group.
-   Dynamic: An approver determined by the advanced approval engine when an approval request is submitted, based on relationships, roles, or rules provided in the **Dynamic escalated assignee** field.

</td></tr><tr><td>

Escalated assignee

</td><td>

The approver designated to act on the approval request instead of the original approver.

</td></tr><tr><td>

Dynamic escalated assignee

</td><td>

Rule logic that determines the escalated assignee dynamically when an approval request is submitted.

</td></tr></tbody>
</table>**Parent Topic:**[Advanced Approval Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/advanced-approval-management-reference.md)

**Related topics**  


[Create approval rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-approval-rules.md)

