---
title: Rules based engine
description: The rule based engine maps the invoice line with purchase order line using fields such as unit price, delivered unit price, exact description, exact amount and amount round off.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/rules-based-engine.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-12-01"
reading_time_minutes: 2
breadcrumb: [Using Accounts Payable Invoice Processing, Use, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Rules based engine

The rule based engine maps the invoice line with purchase order line using fields such as unit price, delivered unit price, exact description, exact amount and amount round off.

The rules-based engine maps the invoice fields, such as unit price, derived unit price, exact description, exact amount, and amount round off, with the purchase order lines.

In the enhanced invoice processing flow, the engine runs as part of the determination rules while the invoice is in the Accepted state. If an invoice line can't be mapped, or the mapping needs a review, the Review purchase order line mapping exception is raised.

When the enhanced flow isn't activated, the invoice first moves to the Suspected duplicate state if it might be a duplicate, and the AP specialist confirms whether it is. If the invoice fields don't match any purchase order line, the invoice moves to the Mapping error state.

\[Omitted image "rules-based-engine.png"\] Alt text: Rules based engine

**Parent Topic:**[Using Accounts Payable Invoice Processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/use-ap-invoice-processing.md)

**Related topics**  


[Invoice ingestion using the AP Invoice API]()

[Work with invoices]()

[Invoice processing cases]()

[Invoice exceptions]()

[Tolerance Rules and Variances for invoices]()

[Invoice approvals]()

[View invoice documents in the Source-to-Pay Workspace]()

