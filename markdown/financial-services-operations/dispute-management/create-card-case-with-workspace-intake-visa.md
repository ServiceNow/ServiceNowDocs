---
title: Create a Visa card case with workspace intake
description: Create a dispute case in Financial Services Operations Workspace when a cardholder disputes one or more Visa card transactions, so the transactions can be investigated and processed under Visa dispute rules.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/create-card-case-with-workspace-intake-visa.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: task
last_updated: "2026-11-24"
reading_time_minutes: 5
breadcrumb: [Visa case processing, Visa disputes, Card disputes, Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a Visa card case with workspace intake

Create a dispute case in Financial Services Operations Workspace when a cardholder disputes one or more Visa card transactions, so the transactions can be investigated and processed under Visa dispute rules.

## Before you begin

Role required: sn\_bom\_credit\_card.dispute\_agent or sn\_bom\_credit\_card.dispute\_agent\_connector

**Important:** For the agent connector role to work, it must be combined with one of the CSM industry data model roles. For more information, see [Roles and Personas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-combine-csm-industry-roles.md).

## About this task

You can dispute one or more transactions that are associated with an account by creating a dispute case.

## Procedure

1.  Navigate to **All** &gt; **Financial Services Operations** &gt; **Workspace**.

2.  Select the lists icon \(\[Omitted image "inline-data-vis-96px-list.png"\] Alt text: lists icon\).

3.  Create a case from the dispute service case list or an interaction record.

<table id="choicetable_z4t_j3h_gmb"><thead><tr><th align="left" id="d143887e126">

Option

</th><th align="left" id="d143887e129">

Steps

</th></tr></thead><tbody><tr><td id="d143887e135">

**Dispute case from the dispute case list**

</td><td>

1.  In the **Lists** tab, under **Card disputes service cases**, select **All**.
2.  Select **New**.


</td></tr><tr><td id="d143887e165">

**Dispute case from an interaction record**

</td><td>

1.  In the **Lists** tab, under **Interactions**, select **My Interactions**.
2.  Open the required interaction record for the customer.
3.  Select **Create Case**.
 For information on how to create an interaction, see [Create an interaction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/create-interactions.md).

</td></tr></tbody>
</table>4.  In the **Create new case** dialog box, select **Card disputes services** from the category list.

5.  From the **Services** list, select **Dispute card transactions**.

6.  Select **Create case**.

    A dispute service case is created in the New state, and the **Initiate** playbook stage displays.

7.  Under the **Initiate** playbook stage, fill in the required fields and any other related information.

<table id="choicetable_dyp_bm4_3lc"><thead><tr><th align="left" id="d143887e259">

Activity

</th><th align="left" id="d143887e262">

Description

</th></tr></thead><tbody><tr><td id="d143887e268">

**Select transaction**

</td><td>

Identify the following:

-   The account, consumer, or contact
-   The financial account that was used for the disputed transaction
-   The transaction being disputed
 Use the transaction table filters to narrow down transactions by name, transaction category, and start and end dates.

 Select the transaction description to view more detailed information on the transaction.

 If one or more disputes cases exist that include the current transaction, they’ll display under **Duplicate transactions**.

 **Note:** If the transaction is part of another dispute case, it is flagged with a link to the case and information on the case outcome.

</td></tr><tr><td id="d143887e311">

**Select dispute reason**

</td><td>

Select the dispute category and the dispute reason that describe the cardholder's issue. The dispute reasons that display depend on the selected category and the card network of the transaction.

 Depending on your selections, additional questions display. Answer the questions, and then select **Continue**. The system uses your selections and answers to determine the reason code for the transaction.

</td></tr><tr><td id="d143887e336">

**Add more transactions**

</td><td>

If the dispute category is **Fraud**, this activity displays. You may select additional transactions in the transactions list if there’s more than one transaction being disputed. If there are no other disputed transactions, select **Continue**.

If one or more disputes cases exists that include the current transaction, they’ll display under **Duplicate transactions**.

Only transactions valid to the dispute will display in this view \(for instance, based on the underlying reason code or transaction state.\)

**Note:** If the transaction is part of another dispute case, it will be flagged with a link to the case and information on the case outcome.

As transactions are added, they are updated in the **State of transactions** widget.

The **Fill additional transaction questions** activity is displayed if you add additional transactions.

**Note:** If an API integration error displays, see the **Activity stream** for more information on the cause of the error. After resolving it, select **Continue** to proceed to the next activity.

</td></tr><tr><td id="d143887e380">

**Select associated transactions**

</td><td>

In the **Select associated transactions** activity, select the associated transactions to link to the dispute case, and then select **Continue**.This activity displays after the **Add more transactions** activity, only when the Visa integration is enabled and a dispute agent opened the case. It lists the transactions that Visa returns as associated with the disputed transaction.

**Note:** If an API integration error displays, see the **Activity stream** for more information on the cause of the error. After resolving it, select **Retrigger** to reload the activity.

</td></tr><tr><td id="d143887e416">

**Fill dispute questionnaire**

</td><td>

Answer the questions to determine the dispute category and reason code.

 For the reason codes that can be assigned to Visa disputes, see .

 **Note:** If an API integration error displays, see the **Activity stream** for more information on the cause of the error. After resolving it, select **Retrigger** to reload the activity.

</td></tr><tr><td id="d143887e448">

**Resume dispute case**

</td><td>

This activity displays if the case was created using Dispute intake via Virtual Agent.When a customer initiates a conversation with the Virtual Agent chatbot, the conversation may end before the case is submitted. An agent can resume the intake and review or select the dispute's account and transaction details in this activity.

</td></tr><tr><td id="d143887e466">

**Fill additional transaction questions**

</td><td>

This activity displays if multiple transactions were selected in the **Add more transactions** activity. Answer the questions to determine the dispute category and reason code.

</td></tr><tr><td id="d143887e478">

**Document upload**

</td><td>

Upload any supporting documentation at this step, such as order details, invoices, and conversations between parties.

</td></tr><tr><td id="d143887e487">

**Submit dispute**

</td><td>

Confirm the dispute amount and add any other comments regarding the disputed transaction.If you are using the Dispute Content Pack for US Regulations pack, an option may appear to indicate whether this is a new financial account. This impacts the applicability of the Service Level Agreement \(SLA\).

Select the checkbox to acknowledge that you have read and understood the disclaimer.

</td></tr></tbody>
</table>8.  Select one of the following actions for the dispute case.

    |Action|Dispute Activity|
    |------|----------------|
    |**__Save changes__**|Save changes to the dispute case.|
    |**__Submit__**|When you select **Submit** for card disputes, the system executes the chargeback eligibility rules in the background. These rules determine if the transaction is eligible for a chargeback, which is based on the answers that were provided in the questionnaire and the reason code. The chargeback eligibility information is recorded in the disputes transaction. For more information, see .|


## Result

The case moves into the Processing stage. The case is set to high priority when the dispute category is Fraud.

**Parent Topic:**[Visa case processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-case-processing.md)

