---
title: Visa dispute processing
description: Visa dispute applications work together to categorize disputes, check chargeback eligibility against Visa rules, and work each dispute with Visa from filing through arbitration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/managing-visa-disputes.html
release: brazil
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 5
keywords: [Visa dispute process, Visa reason codes, Visa chargeback eligibility, Visa pre-arbitration]
breadcrumb: [Dispute Management, Explore, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Visa dispute processing

Visa dispute applications work together to categorize disputes, check chargeback eligibility against Visa rules, and work each dispute with Visa from filing through arbitration.

When your cardholders dispute Visa transactions, Dispute Management applies Visa dispute rules during intake and exchanges dispute data with Visa Resolve Online \(VROL\) \(VROL\). Agents can then file and progress disputes with Visa from the dispute case instead of rekeying them in VROL.

## How the Visa applications work together

Three applications support Visa disputes. Installing Financial Services Operations Integration with Visa also installs the other two.

|Application|What it contributes to a Visa dispute|
|-----------|-------------------------------------|
|[Dispute Rules Content Pack for Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-the-dispute-rules-content-pack-for-visa.md)|Maps intake questionnaire responses to a Visa dispute category and reason code. Checks chargeback eligibility against Visa Core Rules and Visa Product and Service Rules.|
|[Financial Services Operations Integration with Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-financial-services-operations-integration-with-visa.md)|Provides the subflows that create the Visa case, initiate the dispute, submit the Visa questionnaire, and report fraud.|
|[Visa Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/visa-spoke.md)|Calls the VROL APIs that those subflows use, including transaction search and merchant collaboration.|

You can also use optional integrations. [Pre-dispute resolution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/pre-dispute-resolution.md) integrations let merchants refund a transaction before a dispute is filed. [Exploring Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/exploring-card-data-security.md) tokenizes card numbers in dispute data.

## How a Visa dispute moves through Dispute Management

-   A cardholder, contributor, or dispute agent creates a card dispute case and answers the intake questionnaire.
-   The content pack derives the Visa dispute category and reason code.
-   For fraud disputes on card-not-present transactions, the system checks for friendly fraud. If it detects friendly fraud, the agent decides how to proceed before the investigation continues. See [Friendly fraud](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown).
-   The agent investigates each disputed transaction. This can include issuing provisional or final credit according to your financial institution's policy, reporting fraud to Visa, and alerting the merchant. The system evaluates chargeback eligibility, and the agent decides whether to pursue a chargeback. If the transaction is ineligible and the agent chooses to proceed anyway, the request goes to a dispute manager for approval.
-   The agent initiates the chargeback, which submits the dispute to Visa through VROL.
-   If the merchant's acquirer responds to or challenges the dispute, the dispute continues through pre-arbitration, arbitration, and appeal with Visa, depending on the workflow.
-   The transaction moves to financial adjustment, where provisional credit is converted to final credit or reversed, depending on the outcome and your financial institution's policy.
-   After every transaction is resolved, the agent closes the case.

Steps 1 and 8 are case-level work, covered in [Visa case processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-case-processing.md). Steps 3 through 7 happen for each transaction, covered in [Visa transaction processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-on-a-dispute-case-integrated-with-visa.md).

Responses from Visa, such as pre-arbitration filings and updated response deadlines, reach Dispute Management through batch queues that run on a schedule you set. For more information, see [Visa batch queue processing and scheduling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/visa-batch-queue-processing-and-scheduling.md).

## Collaboration and allocation workflows

After a dispute is filed, it follows one of two Visa workflows, depending on its dispute category:

-   **Collaboration**

    Applies to processing error and consumer disputes. After the chargeback, the acquirer sends a dispute response. The issuer can then create a pre-arbitration and, if needed, a case filing for arbitration.

-   **Allocation**

    Applies to fraud and authorization disputes. After the chargeback, the acquirer can file a pre-arbitration. The issuer responds, and the acquirer can escalate the dispute to a case filing for arbitration.


In both workflows, if the acquirer doesn't respond to the chargeback within 31 days, the dispute is resolved in the issuer's favor.

If an arbitration ruling goes against the issuer and the disputed amount is more than $5,000, the agent can appeal the ruling. The acquirer can also appeal. For more information, see [Pre-arbitration and arbitration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/pre-arbitration-and-arbitration-overview.md).

## Friendly fraud

Friendly fraud is when a cardholder disputes a transaction they actually made or authorized. For fraud disputes on card-not-present Visa transactions, the system applies Visa Compelling Evidence 3.0 rules. It compares the disputed transaction with earlier undisputed transactions at the same merchant from the past 365 days, excluding the most recent 120 days. If at least two earlier transactions each match on two of three signals \(device, IP address, and shipping address\), the system creates a Detect Friendly Fraud task for the dispute agent. This capability is available only for Visa disputes.

On the task, the agent declines the dispute, issues credit and writes it off, or proceeds with the dispute. If the agent declines the dispute, the system creates a task to communicate the decision to the cardholder.

The optional [Help resolve friendly fraud disputes agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/friendly-fraud-agentic-ai-workflow.md) recommends a course of action and drafts the response to the cardholder. It's inactive by default.

**Related topics**  


[Visa dispute configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-visa-disputes.md)

[Detect friendly fraud](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/resolve-friendly-fraud.md)

