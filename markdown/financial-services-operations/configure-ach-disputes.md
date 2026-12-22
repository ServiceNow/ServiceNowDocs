---
title: ACH dispute configuration
description: ACH dispute management requires three applications that support Nacha operating guidelines, chargeback eligibility, and reason code categorization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/configure-ach-disputes.html
release: brazil
topic_type: concept
last_updated: "2026-11-02"
reading_time_minutes: 2
breadcrumb: [Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# ACH dispute configuration

ACH dispute management requires three applications that support Nacha operating guidelines, chargeback eligibility, and reason code categorization.

|Application|Description|
|-----------|-----------|
|Financial Services Operations Core|Provides the foundational data framework that financial institutions use to organize and manage customer, account, and product data across all FSO applications.|
|Financial Services Card Operations|Streamlines and automates dispute operations from the front to back office, and enables dispute agents to expedite dispute resolutions.|
|Dispute Rules Content Pack for Nacha|Supports dispute intake under Nacha operating guidelines, determines chargeback eligibility based on Nacha rules, and categorizes ACH disputes using predefined reason codes to support transaction processing.|

## Set up steps

Complete the following steps to set up ACH dispute management.

1.  [Install Financial Services Card Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/install-fso-card-ops.md)

    First, set up your implementation by installing Financial Services Card Operations, importing financial services data, and reviewing and configuring the application's components. This is a prerequisite for card and non-card dispute processing.

    **Note:**

    Financial Services Operations Core is installed with Financial Services Card Operations.

2.  [Install the Dispute Rules Content Pack for Nacha](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-rules-content-pack-nacha-install.md) to support disputes involving automated clearing house \(ACH\) transactions.

## Common configuration

The following components apply regardless of which ACH provider you use. Install them based on your organization's regulatory scope and desired capabilities; none are required for the base dispute management implementation.

-   [Install the Dispute Content Pack for US Regulations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/install-the-dispute-content-pack-for-us-regulations.md)

    If you're a US-based issuer subject to Regulation E, install Dispute Content Pack for US Regulations to automatically track federal SLA deadlines instead of monitoring them manually. It supplies SLA definitions and landing page metrics so dispute agents and managers can identify cases that are at risk of, or have breached, a regulatory deadline. Requires Financial Services Card Operations to already be installed and active.

-   [Configure ServiceNow Otto for Financial Services Operations \(FSO\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-now-assist-for-fso.md)

    Configure ServiceNow Otto for Financial Services Operations \(FSO\) to leverage agentic and generative AI capabilities.


**Related topics**  


[Card Disputes data model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-data-model.md)

