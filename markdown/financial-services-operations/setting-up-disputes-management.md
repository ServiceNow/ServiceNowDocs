---
title: Dispute Management setup
description: Set up the foundation that all dispute types share, then configure each network your organization supports and add the optional capabilities you need.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/setting-up-disputes-management.html
release: brazil
topic_type: concept
last_updated: "2026-11-12"
reading_time_minutes: 3
breadcrumb: [Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Dispute Management setup

Set up the foundation that all dispute types share, then configure each network your organization supports and add the optional capabilities you need.

## Set up the foundation

Every Dispute Management implementation starts with Financial Services Card Operations, regardless of which networks you support. Install Financial Services Card Operations, import your financial services data, and review the application's components before you configure any network. For installation steps, see [Install Financial Services Card Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/install-fso-card-ops.md).

**Note:** Financial Services Operations Core is installed with Financial Services Card Operations.

## Configure the networks you support

Each network has its own integration and rules content. Configure only the networks that your organization processes disputes for.

|If you process|Go to|
|--------------|-----|
|Visa card disputes|[Visa dispute configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-visa-disputes.md)|
|Mastercard card disputes|[Mastercard dispute configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-mastercard-disputes.md)|
|ACH \(Automated Clearing House\) disputes \(Nacha\)|[ACH dispute configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-ach-disputes.md)|

If you must tokenize Visa or Mastercard cardholder data for PCI DSS \(Payment Card Industry Data Security Standard\), set up Card data security after you configure the network. See [Card Data Security configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configuring-card-data-security.md).

## Add capabilities that work across networks

These capabilities are optional. They apply to disputes on any network you've configured. Add them based on your regulatory scope and how you want to take in and resolve disputes.

-   [Configure additional questions for dispute intake](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configuring-additional-questions-for-dispute-intake.md)

    Collect the extra details your agents need when a dispute is first reported.

-   [Configure Disputes intake via Virtual Agent in ServiceNow Otto for Financial Services Operations \(FSO\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configuring-disputes-intake-via-virtual-agent.md)

    Let customers report disputes on their own through a conversational Virtual Agent experience.

-   [Install the Dispute Content Pack for US Regulations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/install-the-dispute-content-pack-for-us-regulations.md)

    If you're a US-based issuer subject to Regulation E or Regulation Z, track federal SLA deadlines automatically so that agents and managers can identify cases at risk of a breach.

-   [Pre-dispute resolution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-pre-dispute-resolution.md)

    Resolve card disputes before they become chargebacks by using Verifi and Ethoca alerts.

-   [Configure ServiceNow Otto for Financial Services Operations \(FSO\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-now-assist-for-fso.md)

    Use generative and agentic AI to summarize cases and speed up dispute work.


**Related topics**  


[Card Disputes data model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-data-model.md)

