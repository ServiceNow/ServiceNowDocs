---
title: Mastercard dispute configuration
description: To manage Mastercard disputes, install and configure the required and optional applications that support claim creation, chargeback processing, and dispute lifecycle automation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/configure-mastercard-disputes.html
release: brazil
topic_type: concept
last_updated: "2026-10-19"
reading_time_minutes: 4
breadcrumb: [Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Mastercard dispute configuration

To manage Mastercard disputes, install and configure the required and optional applications that support claim creation, chargeback processing, and dispute lifecycle automation.

|Application|Description|
|-----------|-----------|
|Financial Services Operations Core|Provides the foundational data framework that financial institutions use to organize and manage customer, account, and product data across all FSO applications.|
|Financial Services Card Operations|Manages card operations across the front-to-back office, and enables dispute agents to resolve disputes.|
|Mastercard Spoke|Connects your instance to the Mastercard Mastercom \(MCOM\) and Mastercom Extended \(MCOM Extended\) APIs to manage the full card dispute lifecycle, including searching transactions, creating claims, and processing chargebacks, pre-arbitration, and arbitration case filings.|
|Financial Services Operations Integration with Mastercard|Provides the integration framework for Mastercard dispute resolution use cases, using Mastercard Spoke actions and Mastercom APIs to support dispute lifecycle events, including creating claims, processing chargebacks, handling pre-arbitration and arbitration, and reporting fraud.|
|Dispute Rules Content Pack for Mastercard|Supports dispute intake under Mastercard dispute categories, determines chargeback eligibility based on Mastercard rules, and categorizes disputes using predefined criteria for accurate transaction processing.|

|Application|Description|
|-----------|-----------|
|Verifi Spoke|Integrates with the Verifi APIs to facilitate early connections between issuers and merchants in the dispute lifecycle, simplifying pre-dispute resolutions and minimizing chargebacks.|
|Ethoca spoke|Integrates with your Ethoca account to manage card dispute resolution and prevent fraud, including access to merchant information, digital receipts, and dispute management.|
|Card Data Security|Embeds a tokenization service to handle Payment Card Industry \(PCI\) card data within dispute workflows, so agents can work with sensitive card data without exposing it.|

## Set up steps

Complete the following steps to set up Mastercard dispute management.

1.  [Install Financial Services Card Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/install-fso-card-ops.md)

    First, set up your implementation by installing Financial Services Card Operations, importing financial services data, and reviewing and configuring the application's components. This is a prerequisite for card and non-card dispute processing.

    **Note:**

    Financial Services Operations Core is installed with Financial Services Card Operations.

2.  [Install Financial Services Operations Integration with Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/install-financial-services-operations-integration-with-mastercard.md)

    Install the Mastercard Integration plugin to manage the dispute lifecycle with events like case creation and questionnaire submission, among others. This plugin also captures data model elements used at sub-flows.

    Mastercard Spoke and Dispute Rules Content Pack for Mastercard are also installed as dependent plugins if they aren't already installed.

3.  [Set up Mastercard spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/set-up-mastercard-spoke.md)

    Set up Mastercard Spoke to enable your organization to manage card disputes and automate dispute lifecycle events through Mastercard APIs. This integration supports transaction searches, claim creation, chargeback processing, and merchant collaboration.


## Card data tokenization

If you require PCI DSS tokenization for Visa or Mastercard cardholder data, install Card data security \(see [Card Data Security configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configuring-card-data-security.md)\) after you install the corresponding network integration plugin. Network-specific artifacts install only when that integration plugin is present. This step is optional and doesn't apply to Nacha ACH disputes.

## Common configuration

The following components apply regardless of which card payment network you use. Install them based on your organization's regulatory scope and desired capabilities; none are required for the base dispute management implementation.

-   [Set up Verifi Spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/set-up-verifi-spoke.md)

    Use Verifi Spoke to integrate with the Verifi CDRN API suite and perform early dispute resolution.

-   [Set up Ethoca spoke](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/set-up-ethoca-spoke.md)

    Use the Ethoca spoke to integrate with Ethoca Consumer Clarity APIs for early dispute resolution and fraud prevention.

-   [Install the Dispute Content Pack for US Regulations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/install-the-dispute-content-pack-for-us-regulations.md)

    If you're a US-based issuer subject to Regulation E or Regulation Z, install Dispute Content Pack for US Regulations to automatically track federal SLA deadlines instead of monitoring them manually. It supplies SLA definitions and landing page metrics so dispute agents and managers can identify cases that are at risk of, or have breached, a regulatory deadline. Requires Financial Services Card Operations to already be installed and active.

-   [Configure ServiceNow Otto for Financial Services Operations \(FSO\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-now-assist-for-fso.md)

    Configure ServiceNow Otto for Financial Services Operations \(FSO\) to leverage agentic and generative AI capabilities.


**Related topics**  


[Card Disputes data model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-data-model.md)

