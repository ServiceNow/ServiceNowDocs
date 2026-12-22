---
title: Mastercard dispute processing
description: Learn how the Mastercard applications work together to categorize disputes, check chargeback eligibility against the Mastercard Chargeback Guide, and work each dispute with Mastercard from first chargeback through arbitration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/managing-mastercard-disputes.html
release: brazil
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 6
keywords: [Mastercard dispute process, Mastercard reason codes, Mastercard chargeback eligibility, Mastercard second presentment, Mastercard merchant collaboration]
breadcrumb: [Dispute Management, Explore, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Mastercard dispute processing

Learn how the Mastercard applications work together to categorize disputes, check chargeback eligibility against the Mastercard Chargeback Guide, and work each dispute with Mastercard from first chargeback through arbitration.

When your cardholders dispute Mastercard transactions, Dispute Management applies Mastercard dispute rules during intake and exchanges dispute data with Mastercom. Agents can then file and progress disputes with Mastercard from the dispute case instead of rekeying them in Mastercom.

## How the Mastercard applications work together

Three applications support Mastercard disputes. For installation and setup, see [Mastercard dispute configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-mastercard-disputes.md).

|Application|What it contributes to a Mastercard dispute|
|-----------|-------------------------------------------|
|[Dispute Rules Content Pack for Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-mastercard.md)|Maps intake questionnaire responses to a Mastercard dispute category and reason code. Checks chargeback eligibility against the Mastercard Chargeback Guide.|
|[Financial Services Operations Integration with Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-financial-services-operations-integration-with-mastercard.md)|Provides the subflows that create the Mastercom claim, file chargebacks, handle pre-arbitration and arbitration, and report fraud.|
|[Mastercard Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/mastercard-spoke.md)|Calls the Mastercom APIs that those subflows use.|

You can also use optional integrations. [Pre-dispute resolution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/pre-dispute-resolution.md) integrations let merchants refund a transaction before a dispute is filed. [Exploring Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-card-data-security.md) tokenizes card numbers in dispute data.

## How a Mastercard dispute moves through Dispute Management

Mastercard disputes follow the collaboration workflow only. A dispute moves through the following stages:

1.  A cardholder, contributor, or dispute agent creates a card dispute case and answers the intake questionnaire. When the integration is enabled, the system looks up each disputed transaction in Mastercom and creates a claim for it.
2.  The content pack derives the Mastercard dispute category and reason code.
3.  The agent investigates each disputed transaction. The system evaluates chargeback eligibility, and the agent decides whether to pursue a chargeback. If the transaction is ineligible and the agent chooses to proceed anyway, the request goes to a dispute manager for approval before the chargeback stage continues. If the agent doesn't pursue a chargeback, the system closes the Mastercom claim.
4.  The agent submits the first chargeback to Mastercard through Mastercom.
5.  Optional: The merchant responds through merchant collaboration.
6.  The acquirer responds to the chargeback with a second presentment.
7.  Optional: The dispute continues to pre-arbitration.
8.  The dispute goes to arbitration, where Mastercard issues a final ruling.
9.  The transaction moves to [financial adjustment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/financial-adjustments.md), where provisional credit is converted to final credit or reversed, depending on the outcome and your financial institution's policy.
10. After every transaction is resolved, the agent closes the case.

Steps 1 and 10 are case-level work, covered in [Mastercard case processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/mastercard-case-processing.md). Steps 3 through 9 happen for each transaction, covered in [Managing disputes integrated with Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-on-disputes-integrated-with-mc.md).

For fraud disputes, the system submits a fraud report to Mastercard during investigation. If the related Mastercom claim was previously closed, the system reopens it first.

Depending on your financial institution's policy, the system can also apply immediate provisional credit and immediate final credit during the investigation stage.

## Supporting document requirements

Before the system creates or updates a chargeback or case filing with Mastercard, it validates the supporting documents against Mastercard requirements. Documents that don't meet the requirements are blocked from upload. For the accepted file types, size limits, and naming rules, see [Mastercard document requirements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/mastercard-image-and-document-requirements.md).

The system automatically compresses the compliant files into a zip file before submission. The chargeback or case filing can't be sent until all documents are uploaded successfully. If an upload fails, the transaction moves to the Document Upload Pending state and the agent must retry the failed documents.

## Merchant collaboration

When the dispute reaches the investigation stage, the system can alert participating merchants before the chargeback is filed. If the Verifi integration is enabled and the merchant is eligible, the system handles this automatically. Otherwise, the agent records the merchant's outcome and the customer's response manually. If the merchant accepts the dispute, the system closes the Mastercom claim.

After the agent initiates the chargeback, the task and the transaction move to the Awaiting External Info state, and the system monitors Mastercom for a response for 72 hours. If the merchant doesn't respond or declines the dispute within 72 hours, the system records that no collaboration took place and that the merchant has represented the transaction. The system then creates a task for the agent to review the chargeback response and decide whether to proceed to pre-arbitration or arbitration.

If the merchant responds with a collaboration offer, the next steps depend on the type of offer.

|Merchant offer|Response window|What happens|
|--------------|---------------|------------|
|Voucher \(reject reason 5001\)|4 days to accept|If the cardholder accepts, the system closes the chargeback. If the cardholder denies or takes no action, the system waits up to 45 days for the second presentment.|
|Refund \(reject reason 5000\)|The agent can't accept or deny the refund during the first 20 days after the merchant's refund response.|After 20 days, if the cardholder confirms receipt of the refund, the system closes the chargeback. If the cardholder denies receiving it or doesn't confirm receipt, the agent enters the second first chargeback amount and the system creates a second first chargeback.|
|First Party Trust \(reject reason 5002\)|Not applicable|If the cardholder accepts, the system closes the claim. If the cardholder persists with the dispute, the system creates a second first chargeback and acknowledges the First Party Trust evidence.|

When a merchant collaboration offer is accepted, the system reverses any immediate provisional credit. It doesn't reverse immediate final credit.

## Second presentment, pre-arbitration, and arbitration

The acquirer has 45 days from the first chargeback to file a second presentment. If none is received, the system records that the response deadline has passed and routes the transaction to financial adjustment.

When the acquirer files a second presentment, the agent can do one of the following:

-   Accept the second presentment.
-   Reject the second presentment without escalating.
-   Escalate the dispute by creating a pre-arbitration or an arbitration case filing.

When the acquirer responds to a pre-arbitration filing, the agent can accept the response, reject it without escalating, or escalate the dispute to arbitration. The agent must escalate before the clearing due date or within 75 days of the second presentment. After 75 days, the escalation option is locked. The agent can also withdraw an arbitration case before Mastercard rules on it.

The arbitration ruling is final. The agent marks the dispute as Resolved if the ruling favors the issuer, or Unresolved if it favors the acquirer, and the system closes the Mastercom claim and routes the transaction to financial adjustment.

**Related topics**  


[Mastercard dispute configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-mastercard-disputes.md)

