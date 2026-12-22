---
title: Accounts Payable Invoicing AI Specialist
description: The Accounts Payable Invoicing AI Specialist is the AI user that processes supplier invoices in the LUX Workspace for Accounts Payable Operations, so that AP team reviews only the cases that require a human decision.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/c-accounts-payable-invoicing-ai-specialist.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-12-02"
reading_time_minutes: 4
keywords: [AI Specialist, AP Invoicing AI Specialist, AI Invoice worker, Accounts Payable Operations]
breadcrumb: [Explore, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Accounts Payable Invoicing AI Specialist

The Accounts Payable Invoicing AI Specialist is the AI user that processes supplier invoices in the LUX Workspace for Accounts Payable Operations, so that AP team reviews only the cases that require a human decision.

In Accounts Payable \(AP\) Operations, the Accounts Payable Invoicing AI Specialist processes supplier invoices for you. When an invoice case arrives, the case is assigned to the Accounts Payable Invoicing AI Specialist, and the case stays assigned to it while it processes the invoice. The home page of LUX Workspace for Accounts Payable Operations shows you the invoice tasks that the Accounts Payable Invoicing AI Specialist creates and that require your decision.

## Business objective

The Accounts Payable Invoicing AI Specialist has two objectives:

-   Process each supplier invoice from receipt to payment, so that your team doesn't key invoice data or run the invoice checks by hand.
-   Involve your team only when a decision requires a person, and record what the Accounts Payable Invoicing AI Specialist did, so that you can verify the result.

The **Invoices processed** card shows the percentage of closed invoice cases that the Accounts Payable Invoicing AI Specialist completed on its own. An invoice case counts as completed on its own when no invoice task or integration error task was ever raised for a person on that case.

## What the Accounts Payable Invoicing AI Specialist does

The AI Invoice worker agent coordinates the work. It calls the specialized invoice agents in sequence, applies the dependencies between the stages, stops when a blocking condition occurs, and returns the outcome of each stage. For a description of the agents, see [AI agents for invoice processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/c-ai-agentic-invoice-processing.md).

The following table describes the work that the Accounts Payable Invoicing AI Specialist does in each stage of an invoice case, and when the work moves to a person.

|Stage|What the Accounts Payable Invoicing AI Specialist does|When a person acts|
|-----|------------------------------------------------------|------------------|
|Extraction|Splits each attachment into documents, classifies each document, extracts the header and line fields with confidence scores, and normalizes the currency, date, and amount values.|You confirm the document boundaries and classifications when the stage shows Classification review.|
|Determination|Runs checks that calculate values for the invoice, such as the duplicate confidence score.|A check result can raise an exception in the next stage.|
|Exceptions|Evaluates the invoice against the exception rules and creates an exception for each problem that it finds.|You review the exceptions that are assigned to you, such as a confirmed duplicate or a missing business owner.|
|Approval|Runs the approval step for the invoice.|Approvers act on the approval.|
|Payment|Posts the invoice to the ERP system.|You review the ERP posting errors that are assigned to you.|

## How the workspace shows the Accounts Payable Invoicing AI Specialist's work

The case page shows the Accounts Payable Invoicing AI Specialist as the assignee. While the Accounts Payable Invoicing AI Specialist processes the case and no decision is waiting for you, the AI Overview view states `Nothing waiting for your review` and `This invoice is currently being processed. You'll be notified if your input is required.`

\[Omitted image "case-ai-overview-exceptions.png"\] Alt text: Invoice case INVC0001185 assigned to the AI Specialist. Extraction and Determination are complete, Exceptions is in progress, and no review is waiting for you.

The Accounts Payable Invoicing AI Specialist records its work as work notes on the case, for example that classification and extraction completed. The notes appear in the Activity intelligence panel on the Full record view.

When the Accounts Payable Invoicing AI Specialist recommends next step, it bases the recommendation on its confidence and on the supplier history. Text that the Accounts Payable Invoicing AI Specialist generates is labeled `Generated by the AI Specialist from invoice history and supplier records. Confirm accuracy.`

## Your decisions and the Accounts Payable Invoicing AI Specialist's recommendations

When a case requires a decision, a task is assigned to you and the case appears in **Top priorities** on the home page. The case page shows the recommended action and the reason for the recommendation, and, where it applies, the confidence score.

The action that you take depends on the decision. For example, you select **Approve and apply** for a correction proposed from an approver's comment, or **Confirm duplicate** or **Not a duplicate** for a suspected duplicate.

## how the Accounts Payable Invoicing AI Specialist processes an invoice case

A supplier emails an invoice as a PDF. The Accounts Payable Invoicing AI Specialist processes the invoice case in the following sequence:

1.  The Accounts Payable Invoicing AI Specialist classifies the attachment and records the work note `Classification completed successfully for invoice case INVC0001185. All attachments have been classified.`
2.  The Accounts Payable Invoicing AI Specialist extracts the invoice data and records the work note `Extraction completed successfully for invoice case INVC0001185. All fields have been captured.`
3.  The system creates the invoice, 73,485.00 USD, and adds the work note `A new invoice has been created, but required information for invoice has one or more errors. Review the required fields and currency to continue processing.`
4.  The invoice status changes to Exceptions found, and the case has the exception Missing or invalid business owner.

**Related topics**  


[Determination rules in Accounts Payable Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/determination-rules.md)

