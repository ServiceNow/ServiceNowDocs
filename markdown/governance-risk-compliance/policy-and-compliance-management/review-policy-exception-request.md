---
title: Review the policy exception and extension request
description: After reviewing a policy exception request, a compliance manager can accept or reject the request. However, if the compliance manager doesn't have enough information decide, they can request a risk assessment by the risk manager.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/policy-and-compliance-management/review-policy-exception-request.html
release: brazil
product: Policy and Compliance Management
classification: policy-and-compliance-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Manage policy exceptions and extensions, Classic UI, Use, Policy and Compliance Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Review the policy exception and extension request

After reviewing a policy exception request, a compliance manager can accept or reject the request. However, if the compliance manager doesn't have enough information decide, they can request a risk assessment by the risk manager.

## Before you begin

Role required: compliance manager

## Procedure

1.  Navigate to **All** &gt; **Policy and Compliance** &gt; **My Policy Exceptions**.

2.  Select the policy exception.

3.  Perform one of the following actions.

<table id="choicetable_qjq_2vw_x1b"><thead><tr><th align="left" id="d362485e87">

Option

</th><th align="left" id="d362485e90">

Action

</th></tr></thead><tbody><tr><td id="d362485e96">

**To view or add impacted controls to the policy exception**

</td><td>

1.  Select the **Impacted Controls** tab.

**Note:** You can add a single control objective if your **Source type** is **Control objective**. However, if your **Source type** is **Controls**, then you can select multiple controls from different control objectives. For more information, see [Request a policy exception](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/policy-and-compliance-management/request-policy-exception.md).

2.  Select the **Add** or **Add All** buttonto add the manually created controls.
3.  Choose the controls to associate to the policy exception.


</td></tr><tr><td id="d362485e147">

**To view mitigating controls on the policy exception**

</td><td>

Click the Mitigating Controls tab.

</td></tr><tr><td id="d362485e159">

**To view or add risks to the policy exception**

</td><td>

Click the Risks tab.

 **Note:** This option is available when Risk Management plugin is also activated.

</td></tr><tr><td id="d362485e174">

**To view or add approvers to the policy exception**

</td><td>

Click the Approvers tab.

</td></tr><tr><td id="d362485e190">

**To request extension**

</td><td>

1.  Click the **Request extension** button.
2.  Select a valid date that is later to the **Valid to** date in the **Extension date** field.
3.  Select a reason from the list in the **Extension reason** field.
4.  Enter an explanation for the request extension in the **Justification** field. Justification is also displayed in the **Additional comments** field of the **Comments** tab.
5.  Click **Request**.


</td></tr></tbody>
</table>4.  Perform one of the following actions.

<table><thead><tr><th align="left" id="d362485e250">

Option

</th><th align="left" id="d362485e253">

Action

</th></tr></thead><tbody><tr><td id="d362485e259">

**To approve the policy exception**

</td><td>

Click **Approve**.

 An email notification is sent to the requester that the PER was approved and goes into effect.

</td></tr><tr><td id="d362485e277">

**To reject the policy exception**

</td><td>

Click **Reject**.

 An email notification is sent to the requester that the PER was rejected and the request is closed.

</td></tr><tr><td id="d362485e295">

**To approve the policy extension**

</td><td>

Click **Approve Extension**.

 An email notification is sent to the requester that the extension request was approved and goes into effect.

</td></tr><tr><td id="d362485e313">

**To reject the policy extension**

</td><td>

Click **Reject Extension**.

 An email notification is sent to the requester that the extension request was rejected and the request is closed.

</td></tr><tr><td id="d362485e332">

**To request a risk assessment on the policy exception**

</td><td>

Click **Request Risk Assessment**.

 An email notification is sent to the risk managers group.

 **Note:** This option is available when Risk Management is also activated.

</td></tr><tr><td id="d362485e356">

**To request business owner approval**

</td><td>

Click **Request Business Owner Approval** .

 An email notification is sent to the business owner.

</td></tr></tbody>
</table>5.  Click **Update**.


**Parent Topic:**[Manage policy exceptions and extensions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/policy-and-compliance-management/manage-policy-exceptions.md)

