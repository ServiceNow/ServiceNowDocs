---
title: Determination rules in Accounts Payable Operations
description: Determination rules derive key invoice attributes, such as the name, description, ERP source, supplier, and purchase order, before validation and posting. Invoices are processed with consistent, auditable data.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/determination-rules.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-11-26"
reading_time_minutes: 3
keywords: [determination rules, Accounts Payable Operations]
breadcrumb: [Configure, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Determination rules in Accounts Payable Operations

Determination rules derive key invoice attributes, such as the name, description, ERP source, supplier, and purchase order, before validation and posting. Invoices are processed with consistent, auditable data.

Determination rules are part of the inbound processing flow for Accounts Payable \(AP\) cases. When an invoice arrives, determination rules run before validations and posting. Each rule derives one or more attribute values for the invoice or invoice line, such as the legal entity or the remit-to party. The rule then writes the result to the record.

## How determination rules work

A determination rule is a record in the Determination rule table \(`sn_ap_apm_determination`\). Each rule contains a condition that decides whether the rule applies to an invoice, a script that derives the value, and an order number.

-   Active rules that apply to an invoice run in ascending order. A rule with a lower order number runs before a rule with a higher order number.
-   A rule runs only when the invoice or invoice line meets the rule's trigger conditions. For example, a rule can run only for invoices received through the web, email, or integration channel.
-   Rules are run first for the invoice and then for each invoice line.
-   After determinations run, the invoice moves to the Accepted state, whether or not every rule succeeded.

## When determination rules run

Determination rules run automatically at two points in invoice processing.

-   Case-level determinations run when the invoice is created and has the Draft status.

-   Invoice-level and invoice line-level determinations run when the invoice moves to the Received status.


These triggers don't run when the AP case is assigned to the AP Invoicing AI specialist. The AI Invoice worker runs the determinations for that case instead.

## Rerunning determinations when a field changes

The Determination field rule map records which fields each rule populates and which fields each rule depends on. When a field value changes, this map identifies the rules that depend on that field, and only those rules rerun. Any rule that depends on a field that another rerun rule populates also reruns, so a change flows through to all dependent values. If an invoice, invoice line, cost allocation, or tax line changes while the invoice has the Exceptions found status, the invoice case is flagged. The AI Invoice worker then reruns the affected rules. Changes made by the AI specialist, scheduled jobs, and integrations don't flag the case.

## Audit messages

Every time a rule runs for an invoice or an invoice line, a message is recorded that states whether the rule succeeded or failed. A failure message includes the reason, for example when a value the rule needs is blank. The messages are added to the invoice work notes.

## Access to determination rules

The Determination rule table is available to AP administrators only, in the Admin module of the Accounts Payable Operations application.

-   **[Create a determination rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/create-determination-rule.md)**  
Create a determination rule to derive an invoice attribute that the out-of-the-box rules don't cover.

**Parent Topic:**[Configure Accounts Payable Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/config-acc-pay-mgmt.md)

**Related topics**  


[Install Accounts Payable Invoice Processing]()

[Install Invoice Case Management]()

[Install Accounts Payable Operations integration with Document Intelligence]()

[Domain separation and Accounts Payable Operations]()

