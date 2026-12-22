---
title: Review exceptions on an invoice case
description: Review exceptions raised on an invoice case and take action on each one to move the invoice past the Exceptions stage.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/t-review-invoice-exceptions.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 4
keywords: [invoice exceptions, invoice case, Lux workspace]
breadcrumb: [Use, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Review exceptions on an invoice case

Review exceptions raised on an invoice case and take action on each one to move the invoice past the Exceptions stage.

## Before you begin

An invoice case has open exceptions.

Role required:

## About this task

Each invoice case lists the exceptions that the system raised while it processed the invoice. The example in this topic uses a case that has seven open exceptions. The card numbers in this topic are the positions of the exceptions in the Exceptions panel of that case. On another case, the exceptions and their order can differ.

## Procedure

1.  In the LUX Workspace for Accounts Payable Operations, navigate to **Records** &gt; **Invoice cases**.

2.  Select a case that has the status Exceptions found.

    \[Omitted image "img-invoice-case-exceptions.png"\] Alt text: The progress bar shows the Exceptions stage in progress. The Exceptions panel lists each exception with its number, and the details of the first exception are open.

    The invoice case opens. The Exceptions panel lists every open exception, and the progress bar shows the Exceptions stage as In progress. Each exception shows the status Open.

3.  Review the exceptions in the order that the Exceptions panel lists them.

    For each exception, select its card in the panel. The details of the exception open next to the list. On the **Details** tab, the **Description** states why the system created the exception.

    1.  Select card 1, **Invalid or blocked supplier**.

        The system raises this exception on the invoice header. It applies to PO invoices, non-PO invoices, and credit memos, and you can't bypass it. Check the following conditions:

        -   Supplier information is missing on the invoice record.
        -   Supplier information on the invoice does not match the purchase order.
        -   Supplier information on a credit memo does not match the original invoice.
        -   The supplier is not extended to the legal entity. Use the **Supplier Legal Entity Mapping** tab to review the mapping.
        -   The supplier has a payment hold or posting hold.
        On the example case, the Supplier field of the case is Not set.

        \[Omitted image "img-invalid-or-blocked-supplier.png"\] Alt text: The Exceptions panel with card 1, Invalid or blocked supplier, selected.

    2.  Select card 2, **Review purchase order line mapping**.

        This exception works at invoice line level and has its own review layout. The Accounts Payable Invoicing AI Specialist message states how many invoice lines are matched to purchase order lines. On the example case, none of the 8 lines is matched. For the steps, see [Review purchase order line mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/t-review-purchase-order-line-mapping.md).

        Review this exception before the Insufficient funds \(Quantity variance\) and Line unit price variance exceptions, because both depend on it.

        \[Omitted image "img-po-line-mapping-review.png"\] Alt text: The Review purchase order line mapping exception.

    3.  Select card 3, **Insufficient funds \(Quantity variance\)**.

        The system raises this exception when one or more invoice lines don't have enough purchase order line quantity. Select the **Invoice lines affected** tab to see the lines. On the example case, 8 lines are affected. The description says to work with the business owner of the purchase order.

        \[Omitted image "img-insufficient-funds-quantity-variance.png"\] Alt text: The Exceptions panel with card 3, Insufficient funds \(Quantity variance\), selected.

    4.  Select card 4, **Resolve invoice exception**.

        This card shows the general invoice exception form with the **Details** and **Exception tasks** tabs. On the example case, the description is empty.

        \[Omitted image "img-resolve-invoice-exception.png"\] Alt text: The Exceptions panel with card 4, Resolve invoice exception, selected. The exception is open, and its description is empty. The form has the Details and Exception tasks tabs.

    5.  Select card 5, **Valid coding required**.

        The system raises this exception when a line has no ledger account or no cost center. Check each line for both values.

        \[Omitted image "img-valid-coding-required.png"\] Alt text: The Exceptions panel with card 5, Valid coding required, selected.

    6.  Select card 6, **Line unit price variance**.

        This exception is raised when the unit price of a line differs from the unit price of the matched purchase order line, outside the tolerance. It is also raised when the line has no matched purchase order line.

        \[Omitted image "img-line-unit-price-variance.png"\] Alt text: The Exceptions panel with card 6, Line unit price variance, selected.

    7.  Select card 7, **Missing tax code details**.

        The system raises this exception when an invoice line has no tax code. Check each line for a tax code.

        \[Omitted image "img-missing-tax-code-details.png"\] Alt text: The Exceptions panel with card 7, Missing tax code details, selected. The exception is open, and its description says that the tax code is missing from one or more invoice lines.

4.  To create follow-up work for an exception, select **Create new task**.

    The **Exception tasks** tab lists the tasks that exist for the exception. The system can also create a task for an exception, for example, the task that it created for the Invalid or blocked supplier exception on the example case.

5.  If you changed an exception, select **Save**.

6.  Check the progress count at the bottom of the Exceptions panel.

    The count shows how many exceptions are resolved, for example, 0 / 7 on the example case.


## What to do next

For how the exceptions behave, see [Invoice exceptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/work-with-invoice-exceptions.md).

