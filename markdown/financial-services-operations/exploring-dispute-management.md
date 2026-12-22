---
title: Dispute Management capabilities
description: Dispute Management guides agents and customers through reporting, investigating, and resolving disputes on card and ACH transactions.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/exploring-dispute-management.html
release: brazil
topic_type: concept
last_updated: "2026-10-16"
reading_time_minutes: 6
keywords: [dispute management, card disputes, ACH disputes, chargeback]
breadcrumb: [Explore, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Dispute Management capabilities

Dispute Management guides agents and customers through reporting, investigating, and resolving disputes on card and ACH transactions.

Card disputes and non-card disputes both take a bank through the same basic journey: a cardholder or account holder questions a transaction, the bank investigates, and the transaction is either returned to the account or upheld. Dispute Management gives dispute agents, contributors, and customers a single, guided path through that journey for credit card, debit card, and ACH transactions. The **Dispute Workspace** walks users through each case and disputed transaction, and the system applies decision and eligibility rules, generates tasks such as blocking or reissuing a card, and applies provisional or final credit along the way. For a stage-by-stage walkthrough, see [Overview of the Dispute Management workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management-workflows.md).

## Dispute categories and supported networks

Every card dispute is classified into a category that determines the intake questions and the eligibility and chargeback rules the system applies:

-   **Fraud**

    The cardholder didn't participate in or authorize the transaction.

-   **Authorization**

    Authorization was required for the transaction but wasn't obtained.

-   **Processing error**

    The transaction was posted inaccurately, such as an incorrect amount, currency, or duplicate charge.

-   **Consumer dispute**

    The cardholder has a dispute with a merchant over the quality, receipt, or description of goods or services.


Dispute Rules Content Packs map questionnaire responses to network reason codes and evaluate chargeback eligibility against current network rules. Content packs are available for [Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-visa.md), [Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-mastercard.md), and, for ACH disputes, [Nacha](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-dispute-rules-content-pack-for-nacha.md).

## Dispute intake channels

A dispute can be reported through several channels depending on who's reporting it:

-   Dispute agents and contributors can create a case directly from the **Dispute Workspace** on behalf of a customer.
-   Customers can report a dispute themselves through the customer service portal.
-   Customers can report a dispute through Disputes intake via Virtual Agent, a conversational chat experience that fills out the dispute form from the customer's responses.

Whichever channel is used, the intake questionnaire captures the information needed to identify the reason code and assess chargeback eligibility. For more information, see [Dispute intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-intake-overview.md).

## Additional capabilities

-   Card network integrations and compliance: prebuilt Visa Resolve Online \(VROL\) and Mastercard integrations, U.S. regulatory rules, and card data security. For more information, see [Exploring Financial Services Operations Integration with Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-financial-services-operations-integration-with-visa.md), [Exploring Financial Services Operations Integration with Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-financial-services-operations-integration-with-mastercard.md), [Exploring the Dispute Content Pack for US Regulations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-dispute-content-pack-for-us-regulation.md), and [Exploring Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-card-data-security.md).
-   [Pre-dispute resolution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/pre-dispute-resolution.md): optional integrations that let issuers and merchants resolve some card disputes before they become chargebacks.
-   [AI in Dispute Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/ai-in-dispute-management.md): case summarization, Disputes intake via Virtual Agent, and agentic workflows for friendly fraud and ACH disputes.
-   Roles: dispute agents, dispute managers, contributors, and customers. See [Roles and Personas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/fso-combine-csm-industry-roles.md).

|Goal|See|
|----|---|
|Install and configure the applications your network requires|[Dispute Management setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/setting-up-disputes-management.md)|
|Process Visa disputes through the Visa integration|[Visa disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-disputes.md)|
|Process Mastercard disputes through the Mastercard integration|[Mastercard disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/mastercard-disputes.md)|
|Process card disputes when no network integration is installed|[Card disputes without network integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-dispute-case.md)|
|Process non-card ACH disputes|[ACH disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/ach-disputes.md)|
|Resolve card disputes before they become chargebacks|[Pre-dispute resolution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/pre-dispute-resolution.md)|
|Look up information on installed components, domain separation, and unsupported features|[Dispute Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management-reference.md)|

**Related topics**  


[Overview of the Dispute Management workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management-workflows.md)

[Card Disputes data model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-data-model.md)

[Dispute Management setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/setting-up-disputes-management.md)

[Managing card disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/managing-card-disputes.md)

[Dispute intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-intake-overview.md)

[Dispute decision tables](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-decision-tables.md)

