---
title: Create non card case with workspace intake
description: 
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/create-non-card-case-with-workspace-intake.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: task
last_updated: "2026-11-05"
reading_time_minutes: 5
breadcrumb: [ACH case processing, ACH disputes, Non-card disputes, Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create non card case with workspace intake

## Before you begin

Role required: sn\_bom\_credit\_card.dispute\_agent or sn\_bom\_credit\_card.dispute\_agent\_connector

**Important:** For the agent connector role to work, it must be combined with one of the CSM industry data model roles. For more information, see [Roles and Personas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-combine-csm-industry-roles.md).

## About this task

You can dispute one or more transactions that are associated with an account by creating a dispute case.

## Procedure

1.  Navigate to **All** &gt; **Financial Services Operations** &gt; **Workspace**.

2.  Select the lists icon \(\[Omitted image "inline-data-vis-96px-list.png"\] Alt text: lists icon\).

3.  Create a case from the dispute service case list or an interaction record.

<table id="choicetable_z4t_j3h_gmb"><thead><tr><th align="left" id="d140424e117">

Option

</th><th align="left" id="d140424e120">

Steps

</th></tr></thead><tbody><tr><td id="d140424e126">

**Dispute case from the dispute case list**

</td><td>

1.  In the **Lists** tab, under **Card disputes service cases**, select **All**.
2.  Select **New**.


</td></tr><tr><td id="d140424e156">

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

<table id="choicetable_kl5_cxp_cbc"><thead><tr><th align="left" id="d140424e251">

Activity

</th><th align="left" id="d140424e254">

Description

</th></tr></thead><tbody><tr><td id="d140424e260">

**Select transaction**

</td><td>

Identify the following:

-   The account, consumer, or contact
-   The financial account that was used for the disputed transaction
-   The transaction being disputed
 Use the transaction table filters to narrow down transactions by name, transaction category, and start and end dates.

 For ACH disputes, the **Transaction category** allows you to filter transactions by the following:

-   ACH
-   Wire
-   ATM
-   Check
-   Others
 Select the transaction description to view more detailed information on the transaction.

 If one or more disputes cases exist that include the current transaction, they’ll display under **Duplicate transactions**.

 **Note:** If the transaction is part of another dispute case, it is flagged with a link to the case and information on the case outcome.

</td></tr><tr><td id="d140424e327">

**Select dispute reason**

</td><td>

Select the dispute category and the dispute reason that describe the cardholder's issue. The dispute reasons that display depend on the selected category and the card network of the transaction.

 Depending on your selections, additional questions display. Answer the questions, and then select **Continue**. The system uses your selections and answers to determine the reason code for the transaction.

 For the reason codes that can be assigned to ACH disputes, see [Dispute reason codes in Dispute Rules Content Pack for Nacha](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-reason-codes-dispute-rules-content-pack-for-nacha.md).

</td></tr><tr><td id="d140424e362">

**Add more transactions**

</td><td>

If the dispute category is **Fraud**, this activity displays.You may select additional transactions in the transactions list if there’s more than one transaction being disputed. If there are no other disputed transactions, select **Continue**.

For ACH disputes, the **Transaction category** allows you to filter transactions by the following:

-   ACH
-   Wire
-   ATM
-   Check
-   Others
If one or more disputes cases exists that include the current transaction, they’ll display under **Duplicate transactions**.

Only transactions valid to the dispute will display in this view \(for instance, based on the underlying reason code or transaction state.\)

**Note:** If the transaction is part of another dispute case, it will be flagged with a link to the case and information on the case outcome.

As transactions are added, they are updated in the **State of transactions** widget.

The **Fill additional transaction questions** activity is displayed if you add additional transactions.

</td></tr><tr><td id="d140424e422">

**Fill dispute questionnaire**

</td><td>

Answer the questions to determine the dispute category and reason code.

 For the reason codes that can be assigned to ACH disputes, see [Dispute reason codes in Dispute Rules Content Pack for Nacha](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-reason-codes-dispute-rules-content-pack-for-nacha.md).

</td></tr><tr><td id="d140424e448">

**Resume dispute case**

</td><td>

This activity displays if the case was created using Dispute intake via Virtual Agent.When a customer initiates a conversation with the Virtual Agent chatbot, the conversation may end before the case is submitted. An agent can resume the intake and review or select the dispute's account and transaction details in this activity.

</td></tr><tr><td id="d140424e465">

**Fill additional transaction questions**

</td><td>

This activity displays if multiple transactions were selected in the **Add more transactions** activity. Answer the questions to determine the dispute category and reason code.

</td></tr><tr><td id="d140424e478">

**Document upload**

</td><td>

Upload any supporting documentation at this step, such as order details, invoices, and conversations between parties.

</td></tr><tr><td id="d140424e487">

**Customer signature required**

</td><td>

This activity only displays for ACH transactions with specified reason codes.

 For compliance purposes, inform the customer to sign a Written Statement of Unauthorized Debit \(WSUD\) for the unauthorized ACH debit and submit the document emailed to them.

 According to Nacha guidelines, customers must send a signed acknowledgment to the bank acknowledging they are disputing an unauthorized ACH debit transaction.

 A pre-written email template is sent to the customer. This email can be e-signed and can be amended by your organization as needed.

 After the customer completes this, the signed statement is added as an attached document on the case.

 **Note:** In order for users to view the Written Statement of Unauthorized Debit \(WSUD\) document, the Document Templates \[sn\_doc\] plugin must be activated.

</td></tr><tr><td id="d140424e515">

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

**Parent Topic:**[ACH case processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/ach-case-processing.md)

