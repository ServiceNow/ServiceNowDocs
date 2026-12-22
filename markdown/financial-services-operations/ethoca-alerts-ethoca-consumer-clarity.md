---
title: Ethoca Alerts and Ethoca Consumer Clarity
description: Ethoca Alerts notify merchants about cardholder-confirmed fraud and disputes so the merchant can refund or stop fulfillment before a chargeback is filed. Ethoca Consumer Clarity provides enriched merchant and transaction information to help investigate a disputed transaction.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/ethoca-alerts-ethoca-consumer-clarity.html
release: brazil
topic_type: concept
last_updated: "2026-11-04"
reading_time_minutes: 2
keywords: [Ethoca Alerts, Ethoca Consumer Clarity, Ethoca spoke, pre-dispute resolution]
breadcrumb: [Pre-dispute resolution services and workflow, Dispute Management, Explore, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Ethoca Alerts and Ethoca Consumer Clarity

Ethoca Alerts notify merchants about cardholder-confirmed fraud and disputes so the merchant can refund or stop fulfillment before a chargeback is filed. Ethoca Consumer Clarity provides enriched merchant and transaction information to help investigate a disputed transaction.

## About Ethoca

Ethoca is a Mastercard service that connects card issuers and merchants so they can resolve fraud and dispute cases before they become formal chargebacks. Ethoca offers two capabilities that issuers can use when handling card disputes: Ethoca Alerts and Ethoca Consumer Clarity.

## Ethoca Alerts

With Ethoca Alerts, the issuer notifies Ethoca about a transaction that the cardholder has confirmed as fraud or disputed. Ethoca alerts the merchant, the merchant refunds the transaction or stops fulfillment, and Ethoca returns the outcome to the issuer.

The Ethoca Alerts process works as follows:

1.  The issuer submits a batch of confirmed fraud or customer dispute transactions to Ethoca. Ethoca acknowledges the batch with a batch ID.
2.  Ethoca processes the batch and delivers an alert for each transaction to the merchant involved.
3.  The issuer checks the processing status of the batch, the outcome of each alert in the batch, and whether an individual alert was delivered to the merchant.

Ethoca can deliver an alert only to a merchant that is enrolled on the Ethoca platform. If the merchant isn't enrolled, the alert isn't delivered and pre-dispute settlement through Ethoca isn't available for that transaction.

After an alert is delivered, the merchant has up to 72 hours to respond. If the merchant accepts the dispute, the merchant has up to 10 days from its response to issue the refund.

## Ethoca Consumer Clarity

Ethoca Consumer Clarity returns enriched merchant and transaction information that matches a set of merchant and transaction search criteria, such as the card acceptor name. Agents typically use this information while investigating a dispute, for example to help a cardholder recognize a transaction they don't remember.

Consumer Clarity is separate from Ethoca Alerts. A Consumer Clarity lookup doesn't require a transaction to be submitted to Ethoca first.

## Ethoca spoke

The Ethoca spoke provides Integration Hub actions that connect your flows to Ethoca. The spoke doesn't include flows or a user interface. You build your own flows and subflows that use these actions in your dispute case-management automation.

-   **Create Transaction Alert**

    Submits a batch of confirmed fraud or customer dispute transactions to Ethoca. Each batch can contain up to 500 transactions.

-   **Look up Transaction Alert Status by Batch**

    Returns the overall processing status of a submitted batch.

-   **Look up Alert Outcome by Batch Stream**

    Returns the alerts and their outcomes for a batch, up to 1,000 alerts per batch in pages of up to 50 alerts.

-   **Look up Alert Status**

    Returns the type and merchant delivery status of an individual alert.

-   **Look up Consumer Clarity**

    Returns enriched merchant and transaction information for the search criteria and locale that you provide.


Ethoca requires certificate-based request signing. Before you use the actions, a user with the credential\_admin role must provision the signing certificate and key alias through Ethoca's onboarding process and configure the Ethoca credential. The spoke uses two connection and credential aliases, Ethoca and Ethoca Alerts, which point to different Ethoca API environments. Credentials for both aliases use the Instance access mode because the actions run directly from the instance without a MID Server.

The spoke doesn't store transaction or alert data. Data passes between Ethoca and your flow only while the action runs.

**Related topics**  


[Ethoca spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/ethoca-spoke.md)

