---
title: Review the policy exception and extension request using the Compliance Workspace
description: After reviewing a policy exception request using the Compliance Workspace, a compliance manager can accept or reject the request. However, if the compliance manager doesn't have enough information to decide, they can request a risk assessment by the risk manager.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-compliance-management-workspace/review-policy-ext-and-extension-req-ws.html
release: brazil
product: GRC: Compliance Management Workspace
classification: grc-compliance-management-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Manage policy exceptions and extensions using the Compliance Workspace, Use, GRC Compliance workspace, Use, Policy and Compliance Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Review the policy exception and extension request using the Compliance Workspace

After reviewing a policy exception request using the Compliance Workspace, a compliance manager can accept or reject the request. However, if the compliance manager doesn't have enough information to decide, they can request a risk assessment by the risk manager.

## Before you begin

Role required: sn\_compliance.manager

## Procedure

1.  Navigate to **All** &gt; **Policy and Compliance** &gt; **Compliance Workspace**.

2.  In the Compliance Workspace, select \[Omitted image "ws-list-icon.png"\] Alt text: List icon from the sidebar.

3.  Select **All policy exceptions** in the Policy exceptions list.

4.  Select the link to the policy exception record in the **Name** column.

5.  Perform one of the following actions.

<table id="choicetable_qjq_2vw_x1b"><thead><tr><th align="left" id="d400909e110">

Option

</th><th align="left" id="d400909e113">

Action

</th></tr></thead><tbody><tr><td id="d400909e119">

**To view or add impacted controls to the policy exception**

</td><td>

1.  Click the Impacted Controls tab.
2.  Click **Add** or **Add All**.
3.  Choose the controls to associate to the policy exception.


</td></tr><tr><td id="d400909e146">

**To view mitigating controls on the policy exception**

</td><td>

Click the Mitigating Controls tab.

</td></tr><tr><td id="d400909e155">

**To view or add risks to the policy exception**

</td><td>

Click the Risks tab.**Note:** This option is available when Risk Management plugin is also activated.

</td></tr><tr><td id="d400909e167">

**To view or add approvers to the policy exception**

</td><td>

Click the Approvers tab.

</td></tr><tr><td id="d400909e180">

**To request extension**

</td><td>

1.  Click the **Request extension** button in the **Details** tab.
2.  Select a valid date that is later to the **Valid to** date in the **Extension date** field.
3.  Select a reason from the list in the **Extension reason** field.
4.  Enter relevant information, if any, in the **Additional comments** field.
5.  Click the **Request** button.


</td></tr></tbody>
</table>6.  Perform one of the following actions.

<table id="choicetable_rg1_mrb_gqb"><thead><tr><th align="left" id="d400909e238">

Option

</th><th align="left" id="d400909e241">

Action

</th></tr></thead><tbody><tr><td id="d400909e247">

**To approve the policy exception**

</td><td>

Click **Approve**.

 An email notification is sent to the requester that the PER was approved and goes into effect.

</td></tr><tr><td id="d400909e265">

**To reject the policy exception**

</td><td>

Click **Reject**.

 An email notification is sent to the requester that the PER was rejected and the request is closed.

</td></tr><tr><td id="d400909e283">

**To approve the policy extension**

</td><td>

Click **Approve Extension**.

 An email notification is sent to the requester that the extension request was approved and goes into effect.

</td></tr><tr><td id="d400909e301">

**To reject the policy extension**

</td><td>

Click **Reject Extension**.

 An email notification is sent to the requester that the extension request was rejected and the request is closed.

</td></tr><tr><td id="d400909e320">

**To request a risk assessment on the policy exception**

</td><td>

Click **Request Risk Assessment**.

 An email notification is sent to the risk managers group.

 **Note:** This option is available when Risk Management is also activated.

</td></tr><tr><td id="d400909e344">

**To request business owner approval**

</td><td>

Click **Request Business Owner Approval** .

 An email notification is sent to the business owner.

</td></tr></tbody>
</table>7.  Click **Update**.


