---
title: Review purchase order line mapping
description: Confirm or correct how invoice lines map to purchase order lines, so that the invoice can continue through processing.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/t-review-purchase-order-line-mapping.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 1
keywords: [purchase order line mapping, invoice exceptions, Confirm match]
breadcrumb: [Use, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Review purchase order line mapping

Confirm or correct how invoice lines map to purchase order lines, so that the invoice can continue through processing.

## Before you begin

-   An invoice case has an open Review purchase order line mapping exception.
-   The invoice references a purchase order that has purchase order lines.

Role required:

## Procedure

1.  In the Exceptions panel of the invoice case, select **Review purchase order line mapping**.

2.  Read the Accounts Payable Invoicing AI Specialist message.

    The message states how many invoice lines the Accounts Payable Invoicing AI Specialist matched to purchase order lines and how many still need your review.

    \[Omitted image "img-po-line-mapping-review.png"\] Alt text: The Review purchase order line mapping exception.

3.  On the **Needs mapping** tab, review each invoice line and its mapped purchase order line.

    To compare an invoice line with its mapped purchase order line, select **Compare fields**. The comparison shows the description, supplier part number, unit, quantity, unit price, and amount.

    If the Accounts Payable Invoicing AI Specialist didn't find a match, the line shows **No AI candidate**, and no purchase order line is selected.

4.  If a line has no purchase order line or the wrong one, select the correct purchase order line for that invoice line.

5.  Confirm the mappings.

    -   To confirm one line, select **Confirm match** on that line.
    -   To confirm all the lines at once, select **Confirm all**, and then confirm your choice in the dialog box. **Confirm all** is available only when every line on the **Needs mapping** tab has a selected or AI-suggested purchase order line.

## Result

Each confirmed line moves to the **Complete** tab. When no lines remain on the **Needs mapping** tab, the panel shows that all lines are mapped, and the exception moves to the Review complete status.

The system checks the invoice for exceptions again after each confirmation. If you select a purchase order line with a different quantity or price, a new exception, such as a variance, can be raised.

