---
title: Review a Visa dispute from cardholder intake
description: Review and adjust disputed transactions submitted through cardholder intake before a Visa dispute case moves to transaction processing.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/review-a-dispute-from-cardholder-intake-visa.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 3
breadcrumb: [Visa case processing, Visa disputes, Card disputes, Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Review a Visa dispute from cardholder intake

Review and adjust disputed transactions submitted through cardholder intake before a Visa dispute case moves to transaction processing.

## Before you begin

Role required: sn\_bom\_credit\_card.dispute\_agent or sn\_bom\_credit\_card.dispute\_agent\_connector

## About this task

The Review playbook stage appears only for cases that a customer or contributor opened. When a dispute agent opens a case and submits the intake, the case skips this stage and goes directly to transaction processing.

You can verify disputed and associated transactions, update the dispute reason, change the dispute category, and fill out a transaction-level questionnaire in cases with multiple transactions. You can also modify the dispute answers and submit the case for investigation.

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

<table id="choicetable_fwv_5cd_1cc"><thead><tr><th align="left" id="d63621e163">

Activity

</th><th align="left" id="d63621e166">

Description

</th></tr></thead><tbody><tr><td id="d63621e172">

**Review intake**

</td><td>

Review the disputed transactions and the reason for dispute.

 To modify the disputed transactions, select **Modify transactions**. Select or deselect the transactions and select **Modify** to save your changes. Transactions that you remove are marked with a Dispute Invalidated outcome.

 At least one transaction must be selected to continue. Multiple transactions can only be selected for Fraud dispute cases.

 To modify the dispute category and reason, select **Modify dispute reason**. Answer the questions presented, then select **Modify**.

 If a change would combine transactions from different dispute categories in the same case, the system blocks the change and displays an error.

 **Note:** If the transaction is part of another dispute case, it will be flagged with a link to the case and information on the case outcome.

</td></tr><tr><td id="d63621e215">

**Select associated transactions**

</td><td>

This activity displays for Visa disputes when the Visa integration is enabled.

 For each disputed transaction, select **View associated transactions** to see the transactions that Visa returns as related to it. Select the associated transactions to link to the dispute, and then select **Continue**.

</td></tr><tr><td id="d63621e245">

**Additional questions**

</td><td>

Answer the agent-level questions that weren't shown to the customer or contributor during intake. You must answer these questions before you can continue. You can also update the answers that the customer or contributor provided.

 If you changed the dispute category or reason in the Review intake activity, the earlier questionnaire answers are cleared and a new questionnaire for the new selection appears, which you must complete.

 Select **Continue** when you have finished the questionnaire.

 **Note:** If a Visa API integration error displays, see the **Activity stream** for the cause of the error. After resolving it, select **Retrigger** to reload the activity.

</td></tr><tr><td id="d63621e281">

**Submit for investigation**

</td><td>

Review the dispute amount and add any comments or descriptions for the dispute transactions, then select **Submit**.

</td></tr></tbody>
</table>
## Result

The system validates the case, and each disputed transaction starts the processing flow for its card network.

-   **[Review a customer interaction with Disputes intake via Virtual Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/review-interaction-with-dispute-intake-virtual-agent.md)**  
Retrieve a chat interaction between a customer and Disputes intake via Virtual Agent to review a transcript of the conversation and confirm responses.

**Parent Topic:**[Visa case processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-case-processing.md)

