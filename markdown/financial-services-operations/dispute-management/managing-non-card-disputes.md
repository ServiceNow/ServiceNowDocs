---
title: Non-card disputes
description: Resolve disputes on non-card transactions, such as ACH \(automated clearing house\) debits, by applying the payment system's return rules instead of card network chargeback rules.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/managing-non-card-disputes.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: concept
last_updated: "2026-11-05"
reading_time_minutes: 1
keywords: [non-card disputes, ACH disputes, ACH return, Nacha]
breadcrumb: [Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Non-card disputes

Resolve disputes on non-card transactions, such as ACH \(automated clearing house\) debits, by applying the payment system's return rules instead of card network chargeback rules.

Non-card disputes use the same dispute case, intake, and case closure as card disputes. They differ in how each disputed transaction is resolved:

-   Return rules come from the payment system, not a card network. For ACH, the Dispute Rules Content Pack for Nacha determines the return reason code and dispute category, and agents check eligibility against Nacha operating guidelines.
-   There's no direct network connection. Instead of pre-arbitration and arbitration, the agent files the return outside the platform and tracks it in Dispute Management.
-   Some dispute categories require a signed customer statement. For ACH Fraud and Authorization disputes that the customer starts, the customer must sign a Written Statement of Unauthorized Debit \(WSUD\) before the dispute can continue.
-   A case can include non-card or card transactions, but not both.

ACH is currently the only supported non-card payment type. To get started, see [ACH disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/ach-disputes.md).

-   **[ACH disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/ach-disputes.md)**  
ACH disputes are claims filed against automated clearing house \(ACH\) debits. Return reason codes and eligibility checks based on Nacha operating guidelines determine how each dispute is handled.

**Parent Topic:**[Process card and non-card disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/dispute-management.md)

