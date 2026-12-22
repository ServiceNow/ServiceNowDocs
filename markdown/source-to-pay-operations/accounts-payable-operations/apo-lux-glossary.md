---
title: LUX Workspace for Accounts Payable Operations glossary
description: LUX Workspace for Accounts Payable Operations and the Accounts Payable Invoicing AI Specialist use these terms for invoice cases, stages, tasks, and statuses.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/apo-lux-glossary.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: reference
last_updated: "2026-11-30"
reading_time_minutes: 3
keywords: [glossary, Lux Workspace, AP Invoicing AI Specialist]
breadcrumb: [Reference, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# LUX Workspace for Accounts Payable Operations glossary

LUX Workspace for Accounts Payable Operations and the Accounts Payable Invoicing AI Specialist use these terms for invoice cases, stages, tasks, and statuses.

## Terms

-   **AI Invoice worker**

    The AI agent that runs the specialized invoice agents in sequence for each invoice case. It enforces the dependencies between stages, stops when a blocking condition occurs, and returns the outcome of each stage.

-   **AI Overview**

    The view that an invoice case opens on. It shows the progress bar with the stage that the case is in, and the decisions that are waiting for you.

-   **Accounts Payable Invoicing AI Specialist**

    The AI user that processes supplier invoices from receipt to posting in the ERP system. An invoice case stays assigned to the Accounts Payable Invoicing AI Specialist while it processes the invoice, and the Accounts Payable Invoicing AI Specialist assigns a task to a person only when a decision requires one.

-   **Auto retry**

    The ERP Error Interpreter category for a temporary posting failure, such as a connection timeout. The Accounts Payable Invoicing AI Specialist retries the posting automatically when every failed record has this category.

-   **Classification review**

    The Extraction stage status that appears when the Accounts Payable Invoicing AI Specialist isn't confident about how it split or classified the documents on a case. Extraction starts after you confirm the document boundaries and classifications.

-   **Confidence threshold**

    A value that your organization sets. When the Accounts Payable Invoicing AI Specialist meets the threshold at a step, the invoice moves on without manual work. When it doesn't, the Accounts Payable Invoicing AI Specialist assigns a task to a person.

-   **Correctable field**

    An invoice, invoice line, cost allocation, or tax line field that the ERP Error Interpreter can ask you to correct to resolve a posting error.

-   **Determination rule**

    A rule that derives an invoice attribute, such as the ERP source, supplier, or purchase order, before validation and posting. For more information, see [Determination rules in Accounts Payable Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/determination-rules.md).

-   **Document type**

    The classification that the Accounts Payable Invoicing AI Specialist assigns to each document in an attachment: invoice, credit memo, or supporting document.

-   **Duplicate check**

    A check that runs in the Determination stage and finds suspected duplicate invoices, including near-matches. The check flags each suspected duplicate for your review in the Exceptions stage.

-   **ERP Error Interpreter**

    A ServiceNow Otto skill that explains a rejected ERP posting in plain language, classifies each error, and recommends the steps and fields to correct.

-   **ERP integration status**

    Invoice posting status in the ERP system:

    -   **In progress**: The Accounts Payable Invoicing AI Specialist is waiting for the ERP response.
    -   **Success**: The ERP posted the invoice.
    -   **Failed**: The ERP rejected the invoice.
-   **Exception**

    A problem that the exception rules find on an invoice, such as a missing purchase order or an invalid currency. You review the exceptions that are assigned to you in the Exceptions stage.

-   **Integration error task**

    A task that the Accounts Payable Invoicing AI Specialist creates when the ERP rejects an invoice and the posting can't be retried. It explains each error, lists the recommended steps, and names the fields to correct.

-   **Invoice case**

    The record that tracks one supplier invoice from receipt to payment. The Accounts Payable Invoicing AI Specialist creates an invoice case when it receives an invoice by email.

-   **Invoices processed**

    The home page card that shows how many invoices the Accounts Payable Invoicing AI Specialist processed over a period that you choose, and how many it completed without help.

-   **My workload**

    The home page area that shows how many invoices require your review, grouped by processing step or by deadline.

-   **Outbound staging tables**

    The tables that hold the invoice header, invoice lines, cost allocations, and tax lines that the Accounts Payable Invoicing AI Specialist sends to the ERP system.

-   **Posting blocked**

    The status of an invoice card in Top priorities when an integration error task is open for the invoice. The card is labeled Fix posting error.

-   **Purchase order line mapping**

    The match between each invoice line and a purchase order line. When the Accounts Payable Invoicing AI Specialist can't match every line, the case has a Review purchase order line mapping exception.

-   **Stage**

    A step in the progress bar of an invoice case: Received, Extraction, Determination, Exceptions, Approval, and Payment.

-   **Top priorities**

    The home page list of the invoices and tasks that require your action. You choose the order, for example by due date or by amount.


