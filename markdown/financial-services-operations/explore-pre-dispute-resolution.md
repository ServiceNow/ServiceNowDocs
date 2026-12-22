---
title: Pre-dispute resolution services and workflow
description: Pre-dispute resolution gives enrolled merchants a chance to settle card disputes before a chargeback is filed. Two services support this workflow: Verifi Cardholder Dispute Resolution Network and Ethoca Alerts. Each differs in how it reaches the merchant and how much of the workflow ServiceNow provides.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/explore-pre-dispute-resolution.html
release: brazil
topic_type: concept
last_updated: "2026-11-13"
reading_time_minutes: 5
keywords: [explore, pre-dispute resolution, Verifi CDRN, Ethoca Alerts, chargeback deflection]
breadcrumb: [Dispute Management, Explore, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Pre-dispute resolution services and workflow

Pre-dispute resolution gives enrolled merchants a chance to settle card disputes before a chargeback is filed. Two services support this workflow: Verifi Cardholder Dispute Resolution Network and Ethoca Alerts. Each differs in how it reaches the merchant and how much of the workflow ServiceNow provides.

## Pre-dispute resolution overview

Pre-dispute resolution gives an enrolled merchant the chance to resolve a cardholder's card dispute, typically by issuing a credit, before the issuer files a formal chargeback. Instead of sending every eligible dispute straight to a chargeback, the issuer shares the dispute with the merchant through a pre-dispute resolution service. If the merchant resolves the dispute, no chargeback is filed. If the merchant can't resolve it, the dispute continues through investigation, where the agent evaluates whether to pursue a chargeback.

## Pre-dispute resolution services

Financial Services Card Operations supports two pre-dispute resolution services. The services differ in who operates them, how they reach the merchant, and how much of the workflow ServiceNow provides.

|Consideration|Verifi Cardholder Dispute Resolution Network \(CDRN\)|Ethoca Alerts|
|-------------|-----------------------------------------------------|-------------|
|Operated by|Verifi, a Visa company|Ethoca, a Mastercard company|
|Card networks|Visa and Mastercard. For Mastercard disputes, the integration derives a Verifi-compatible reason code from the dispute's chargeback reason code.||
|How the merchant is reached|The issuer creates a case in CDRN, which routes it to the merchant. The merchant responds with a resolution, such as a full or partial refund.|The issuer submits transactions to Ethoca in batches, which can include confirmed-fraud transactions as well as customer disputes. Ethoca alerts each merchant, and the merchant refunds the transaction or stops fulfillment. The issuer then checks the batch status and retrieves the alert outcomes.|
|Merchant requirement|The merchant must be enrolled in CDRN. The integration checks enrollment before it creates a case. If the merchant isn't enrolled, the agent records the merchant collaboration outcome manually.|The merchant must be enrolled on the Ethoca platform. Alerts to merchants that aren't enrolled aren't delivered.|
|Merchant response window|72 hours|72 hours to respond. After accepting the dispute, the merchant has up to 10 days to issue the refund.|
|What ServiceNow provides|Financial Services Operations Integration with Verifi and Verifi Spoke. Together they add the pre-dispute case to the dispute workflow: checking merchant eligibility, creating the case, tracking its status, and closing it when the merchant responds. The integration is off by default. Until you turn it on, agents record merchant collaboration manually.|The standard dispute workflow has no automated integration. The agent works with Ethoca directly and records the merchant collaboration outcome and the cardholder's response on the dispute task. To automate the exchange, you can build flows on the Ethoca spoke, which provides Integration Hub actions but no flows or user interface.|
|Additional capabilities|Optional routing of Verifi calls through Card data security to protect card data.|Ethoca Consumer Clarity lookups, which return enriched merchant and transaction information to help investigate a disputed transaction.|
|Learn more|[Explore Financial Services Operations Integration with Verifi](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/explore-fso-integration-with-verifi-cdrn.md)|[Ethoca Alerts and Ethoca Consumer Clarity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/ethoca-alerts-ethoca-consumer-clarity.md)|

## Pre-dispute resolution users

|User|Description|
|----|-----------|
|Administrator|Turns on and sets up the connection to each pre-dispute resolution service, and maintains the schedule for checking case status.|
|Dispute agent|Works pre-dispute cases from the dispute case and records the cardholder's decision on the merchant's offer.|
|Integration developer|Builds flows on the Ethoca spoke actions, and extends or troubleshoots the Verifi CDRN integration.|

## Pre-dispute resolution workflow

Pre-dispute resolution takes place during the investigation stage of a card dispute, after dispute intake and before the agent evaluates chargeback eligibility:

1.  The cardholder or an agent reports the dispute through dispute intake, which captures the details needed to identify the reason code and assess chargeback eligibility.
2.  The system creates an Alert Merchant task on the dispute case. With Verifi CDRN turned on, the integration automatically checks merchant eligibility and creates the case when the task is created.
3.  If the merchant is enrolled, the service delivers the dispute to the merchant. If the merchant isn't enrolled, or if no integration is in use, the agent records the merchant collaboration outcome and the cardholder's response manually on the task.
4.  The merchant responds within the response window, typically with a full or partial refund.
5.  The issuer reviews the merchant's response with the cardholder. If the cardholder accepts the offer, the dispute is resolved without a chargeback. If the merchant declines or doesn't respond, or if the cardholder rejects the offer, the dispute continues to investigation, where the agent evaluates chargeback eligibility.

Dispute intake and pre-dispute resolution have different goals. Intake determines what the dispute is. Pre-dispute resolution determines whether the issuer can settle the dispute with the merchant before the dispute escalates to a chargeback.

## Pre-dispute resolution benefits

|Benefit|Feature|Users|
|-------|-------|-----|
|Settle eligible disputes with the merchant instead of filing a chargeback.|[Merchant resolution through Verifi CDRN](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/explore-fso-integration-with-verifi-cdrn.md)|Dispute agent|
|Check merchant eligibility and open the pre-dispute case automatically.|Automated merchant eligibility check and case creation|Dispute agent|
|Follow merchant responses from the dispute case without contacting the service directly.|Scheduled case status checks|Dispute agent, administrator|
|Add pre-dispute alerting to your own dispute automation.|[Ethoca spoke actions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/ethoca-spoke.md)|Integration developer|
|Get enriched merchant and transaction details while investigating a dispute.|[Ethoca Consumer Clarity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/ethoca-alerts-ethoca-consumer-clarity.md)|Dispute agent, integration developer|

## Related topics

To learn more about configuring and using pre-dispute resolution, see:

-   [Pre-dispute resolution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-pre-dispute-resolution.md)
-   [Using Financial Services Operations Integration with Verifi](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/use-financial-services-operations-integration-with-verifi-cdrn.md)
-   [Pre-dispute resolution reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/pre-dispute-resolution-reference.md)

