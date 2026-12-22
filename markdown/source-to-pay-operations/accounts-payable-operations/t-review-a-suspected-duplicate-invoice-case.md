---
title: Review a duplicate invoice case
description: Compare an invoice case that the duplicate check flagged with the existing invoice case so that you can decide whether it is a duplicate.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/t-review-a-suspected-duplicate-invoice-case.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 3
keywords: [suspected duplicate, invoice case, duplicate invoice]
breadcrumb: [Use, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Review a duplicate invoice case

Compare an invoice case that the duplicate check flagged with the existing invoice case so that you can decide whether it is a duplicate.

## Before you begin

Role required: AP specialist.

## About this task

The duplicate check runs in the Determination stage and stores its result on the invoice. If the result indicates a suspected duplicate, the invoice is flagged for your review in the Exceptions stage, where the case lists the exception `Confirm whether this is a duplicate`.

## Procedure

1.  In the LUX Workspace for Accounts Payable Operations workspace, navigate to **Records** &gt; **Invoice cases**.

    To search for the case or filter the list, see [Find and open an invoice case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/t-find-and-open-an-invoice-case.md).

2.  Select the case number of the invoice case that the duplicate check flagged.

    The case opens on the **AI Overview** tab. If a preview opens first, select **Open record**.

3.  On the **AI Overview** tab, in the **Exceptions** list, select **Confirm whether this is a duplicate**.

    The item is in the list only while the duplicate exception is open and the Exceptions stage is in progress. The review opens on the right of the list.

4.  Compare the current invoice with each potential duplicate.

    The **Summary** states how likely the duplicate is. The **Current invoice** panel shows the invoice number, supplier, invoice date, amount, PO reference, and number of lines. Each card under **Potential duplicates** shows the same values for one candidate, and a match percentage from the duplicate check. The candidate that the Accounts Payable Invoicing AI Specialist considers the most likely duplicate is labeled `Suggested: likely duplicate`. A value that differs from the current invoice is flagged `Differs`.

    \[Omitted image "duplicate-review-panel.png"\] Alt text: Duplicate review panel for case INVC0001575 showing the Not a duplicate and Confirm duplicate buttons, the summary, the current invoice, and two potential duplicates with 100 percent match.

5.  To list every invoice that has the same supplier and supplier invoice number, select the **Full record** tab, and then in Related lists select **Potential duplicate invoices**.

    The number in brackets is the number of potential duplicates. The list leaves out the current invoice and any invoice with the status Confirmed duplicate, Canceled, or Rejected. To see all conditions, select **Show more**.

    \[Omitted image "potential-duplicate-invoices-list.png"\] Alt text: Potential duplicate invoices tab listing invoice INV0001042 with the same supplier invoice number, and the locked conditions that define the list

6.  To involve someone else, correct the invoice, or reject the invoice instead of deciding, use the actions at the top of the exception form.\[Omitted image "duplicate-more-options.png"\] Alt text: The More options for invoice with exceptions

    The exception form opens when you select an exception in the **Exceptions** list. The **Save** and **Create new task** buttons are in the form header. To show the other actions, select **More Actions**.

    -   **Save** saves the changes that you made on the exception form.
    -   **Create new task** creates an invoice exception task for the case and opens the task, so that the work to resolve the exception is tracked. The task is listed on the **Exception tasks** tab of the exception. The button is available while the exception is open or needs review.
    -   **Reject invoice** opens a dialog that asks for a reason: `For auditing purposes, please provide a reason for rejecting this invoice.` Enter the reason, and then select **Reject invoice** in the dialog. The closure code is preset and you can't change it. The action is available only while the exception is open and when the exception rule lets a person reject the invoice.
    -   **Change invoice type** opens a dialog that states `Changing the invoice type will restart processing and change the invoice status to Draft. To continue, select a new invoice type.` The dialog shows the current invoice type. Select the new invoice type, optionally enter the reason for the change, and then select **Update type**.
7.  Select **Confirm duplicate** if the invoice is a duplicate, or **Not a duplicate** if it is not.

    If you select **Confirm duplicate**, the system closes the AP case and holds the invoice, which stops a second payment. If you select **Not a duplicate**, the system dismisses the duplicate exception and processing resumes.


## Result

You decide whether the invoice is a duplicate. When you override an AI duplicate flag, the system records the original AI score, your decision, and a timestamp.

**Related topics**  


[Determination rule fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/determination-rule-fields.md)

