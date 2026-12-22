---
title: ERP Error Interpreter skill
description: The ERP Error Interpreter is a ServiceNow Otto skill that converts raw ERP posting errors into plain-language explanations, classifications, and resolution guidance. Use it to fix rejected invoices without decoding ERP error codes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/c-erp-error-interpreter.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-11-30"
reading_time_minutes: 4
keywords: [ERP Error Interpreter, ERP posting error, integration error task, ServiceNow Otto skill]
breadcrumb: [Use, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# ERP Error Interpreter skill

The ERP Error Interpreter is a ServiceNow Otto skill that converts raw ERP posting errors into plain-language explanations, classifications, and resolution guidance. Use it to fix rejected invoices without decoding ERP error codes.

When the ERP rejects an invoice, the Accounts Payable Invoicing AI Specialist sends all failed records from that posting attempt to the ERP Error Interpreter in one call. Failed records include the invoice header, invoice lines, cost allocations, and tax lines. For each record, the skill returns the following information:

-   **Plain-language explanation**

    What failed and why, without ERP error codes.

-   **Classification**

    The category of the error, with the reason for the classification. The Accounts Payable Invoicing AI Specialist uses the category to decide whether to retry the posting or to create an integration error task.

-   **Resolution guidance**

    Numbered steps to resolve the error. The skill returns steps with every explanation.

-   **Fields to correct**

    The invoice or invoice line fields that you can correct to resolve the error, when the error is caused by invoice data. The skill names only fields from a fixed list of fields that the Accounts Payable Invoicing AI Specialist sends to the ERP. For the list, see [ERP posting retry settings and correctable fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/r-erp-posting-settings.md).


The raw ERP error text stays available on the outbound invoice record, but the integration error task and the review page show the plain-language explanation first.

## Error categories

The skill classifies each error into one of the following categories.

|Category|Typical cause|What happens next|
|--------|-------------|-----------------|
|Auto retry|The ERP connection times out, the ERP service is temporarily unavailable, or the network fails.|The Accounts Payable Invoicing AI Specialist retries the posting when every failed record has this category. When the retries are used up, it creates an integration error task.|
|Invoice Data Validation \(Posting\)|A value on the invoice is missing or wrong, such as a missing line amount, an invalid tax code, or a header total that doesn't match the lines.|The Accounts Payable Invoicing AI Specialist creates an integration error task that names the fields to correct.|
|System Configuration \(Posting\)||The Accounts Payable Invoicing AI Specialist creates an integration error task.|
|Supplier Master Data Issue \(Posting\)|The supplier isn't set up correctly in the ERP, for example a vendor that isn't extended to the company code.|The Accounts Payable Invoicing AI Specialist creates an integration error task.|
|Posting Authorization \(Posting\)||The Accounts Payable Invoicing AI Specialist creates an integration error task.|

The skill classifies errors from an ERP simulation the same way as errors from a real posting attempt.

## Availability and access

The ERP Error Interpreter belongs to the Error Interpreter skill family in the Common Finance &amp; Supply Chain features of AI Admin Hub. The skill is inactive by default. The skill runs for users who have the Accounts Payable specialist role \(sn\_ap\_apm.accounts\_payable\_specialist\) or the finance admin role \(sn\_fin.finance\_admin\).

If the skill is inactive, or if it returns a response that can't be read, the Accounts Payable Invoicing AI Specialist doesn't retry the posting. It creates an integration error task that shows the raw ERP error for each failed record.

To activate the skill, see [Activate the ERP Error Interpreter skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/t-activate-erp-error-interpreter.md).

## Example: how the skill interprets ERP posting errors

The following table shows raw ERP errors and how the skill interprets them.

|Raw ERP error|Plain-language explanation|Category|
|-------------|--------------------------|--------|
|`F5104: Vendor 100234 not defined in company code DE01`|Vendor 100234 isn't configured in company code DE01. The vendor must be extended to DE01 before the invoice can post.|Supplier action|
|`Posting period is not open for the posting date entered.`|The accounting period for the posting date is closed. Either the period must be reopened or the posting date must be moved into an open period.|Finance manager action|
|`Tax code A7 in procedure TAXES is invalid.`|The tax code on the invoice line isn't permitted by the tax procedure for the document. A valid tax code must be selected.|AP user action|
|`Balance not zero: 120,00 debits: 120,00 credits: 240,00.`|The credits on the invoice total twice the debits, so the document doesn't balance. The line amounts must be corrected so that the invoice total equals the sum of its lines.|AP user action|

For the invalid tax code, the skill also names the Tax code field of the invoice line as the field to correct.

