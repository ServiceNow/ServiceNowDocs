---
title: Review an ACH dispute from cardholder intake
description: Review and adjust disputed transactions submitted through cardholder intake before an ACH dispute case moves to transaction processing.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/review-a-dispute-from-cardholder-intake-ach.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 3
breadcrumb: [ACH case processing, ACH disputes, Non-card disputes, Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Review an ACH dispute from cardholder intake

Review and adjust disputed transactions submitted through cardholder intake before an ACH dispute case moves to transaction processing.

## Before you begin

Role required: sn\_bom\_credit\_card.dispute\_agent or sn\_bom\_credit\_card.dispute\_agent\_connector

## About this task

The Review playbook stage appears only for cases that a customer or contributor opened. When a dispute agent opens a case and submits the intake, the case skips this stage and goes directly to transaction processing.

You can verify disputed transactions, update the dispute reason, change the dispute category, and fill out a transaction-level questionnaire in cases with multiple transactions. You can also modify the dispute answers and submit the case for investigation.

## Procedure

1.  Navigate to **All** &gt; **Financial Services Operations** &gt; **Workspace**.

2.  Select the lists icon \(\[Omitted image "inline-data-vis-96px-list.png"\] Alt text: lists icon\).

3.  In the **Lists** tab under **Card disputes service cases**, open the case list.

    -   For your assigned cases, select **Assigned to me**.
    -   For all dispute cases, select **All**.
4.  In the list, select which case you want to work on.

    If you want to work on a case that isn't assigned to you yet, you can assign it to yourself by selecting **Assign to me**.

5.  Select the **Playbook** tab.

    The case playbook guides fulfillers through the steps that are involved in resolving a case.

6.  Under the **Review** playbook stage, review the submitted information and make any necessary adjustments.

<table id="choicetable_fwv_5cd_1cc"><thead><tr><th align="left" id="d86146e157">

Activity

</th><th align="left" id="d86146e160">

Description

</th></tr></thead><tbody><tr><td id="d86146e166">

**Review intake**

</td><td>

Review the disputed transactions and the reason for dispute.

 To modify the disputed transactions, select **Modify transactions**. Select or deselect the transactions and select **Modify** to save your changes. Transactions that you remove are marked with a Dispute Invalidated outcome.

 At least one transaction must be selected to continue. Multiple transactions can only be selected for Fraud dispute cases.

 To modify the dispute category and reason, select **Modify dispute reason**. Answer the questions presented, then select **Modify**.

 If a change would combine transactions from different dispute categories in the same case, the system blocks the change and displays an error.

 **Note:** If the transaction is part of another dispute case, it will be flagged with a link to the case and information on the case outcome.

</td></tr><tr><td id="d86146e209">

**Additional questions**

</td><td>

Answer the agent-level questions that weren't shown to the customer or contributor during intake. You must answer these questions before you can continue. You can also update the answers that the customer or contributor provided.

 If you changed the dispute category or reason in the Review intake activity, the earlier questionnaire answers are cleared and a new questionnaire for the new selection appears, which you must complete.

 Select **Continue** when you have finished the questionnaire.

</td></tr><tr><td id="d86146e230">

**Customer signature required**

</td><td>

This activity displays only for ACH disputes where a document verification task was created during intake.

 For compliance purposes, inform the customer to sign a written statement for the unauthorized ACH debit and submit the document emailed to them.

 According to Nacha guidelines, customer must send a signed acknowledgment to the bank acknowledging they are disputing an unauthorized ACH debit transaction under certain reason codes.

 A pre-written email template is sent to the customer. This email can be e-signed and can be amended by your organization as needed.

 After the customer completes this, the signed statement is added as an attached document on the Document verification task created for the case.

 Before you can submit the case, the Document verification task must be in the Verified state. To continue while verification is still pending, acknowledge the pending verification in the confirmation pop-up.

 **Note:** In order for users to view the Written Statement of Unauthorized Debit \(WSUD\) document, the Document Templates \[sn\_doc\] plugin must be activated.

</td></tr><tr><td id="d86146e264">

**Submit for investigation**

</td><td>

Review the dispute amount and add any comments or descriptions for the dispute transactions, then select **Submit**.

</td></tr></tbody>
</table>
## Result

The system validates the case, and each disputed transaction starts the processing flow for its card network.

-   **[Review a customer interaction with Disputes intake via Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/review-interaction-with-dispute-intake-virtual-agent.md)**  
Retrieve a chat interaction between a customer and Disputes intake via Virtual Agent to review a transcript of the conversation and confirm responses.

**Parent Topic:**[ACH case processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/ach-case-processing.md)

