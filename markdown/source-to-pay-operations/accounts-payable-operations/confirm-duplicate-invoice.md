---
title: Confirm whether an invoice is a duplicate
description: Confirm whether an invoice that is in the Suspected duplicate status is indeed a duplicate to determine if the invoice should be considered for processing.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/confirm-duplicate-invoice.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 2
breadcrumb: [Accounts Payable Specialist manual tasks, Work on an invoice processing case, Invoice processing cases, Using Accounts Payable Invoice Processing, Use, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Confirm whether an invoice is a duplicate

Confirm whether an invoice that is in the Suspected duplicate status is indeed a duplicate to determine if the invoice should be considered for processing.

## Before you begin

Role required: sn\_ap\_apm.accounts\_payable\_specialist or sn\_ap\_apm.admin

**Note:** This procedure applies only when the enhanced invoice processing flow isn't activated. In the enhanced flow, a possible duplicate is raised as the Duplicate Invoice exception, and you select **Confirm duplicate** or **Not a duplicate** from the exception. For more information, see [Activate the enhanced invoice processing flow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/activate-enhanced-invoice-flow.md) and [Review a duplicate invoice case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/t-review-a-suspected-duplicate-invoice-case.md).

## Procedure

1.  Navigate to **All** &gt; **Accounts Payable Operations** &gt; **Accounts Payable Workspace**.

2.  Select the list icon \(\[Omitted image "cases-list-icon.png"\] Alt text: List icon\).

3.  Navigate to **Lists** &gt; **Primary Data** &gt; **Invoices**.

4.  Open an invoice in the Suspected duplicate status.

5.  Select **View invoice processing case**.

    The invoice processing case opens and displays the following notification at the top:

    `Invoice is a potential duplicate. Review invoices in "Potential duplicate invoices" tab to confirm or reject duplicate.`

6.  Do one of the following:

<table><thead><tr><th>

Option

</th><th>

Action

</th></tr></thead><tbody><tr><td>

To mark an invoice as not a duplicate

</td><td>

1.  Select **Not a duplicate**.

A message appears asking you for a confirmation.

2.  Select **Yes**.

The status of the invoice changes to Accepted.

</td></tr><tr><td>

To mark an invoice as a duplicate

</td><td>

1.  Select **Confirm duplicate**.

A message appears asking you for a confirmation.

2.  Select **Yes**.

The status of the invoice changes to Confirmed duplicate and the state of the invoice processing case changes to Closed incomplete.

</td></tr></tbody>
</table>
**Parent Topic:**[Accounts Payable Specialist manual tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/aps-manual-tasks.md)

**Related topics**  


[View the invoice processing case associated with an invoice]()

[Review an invoice in Document Intelligence]()

[Enter the missing required invoice information and submit an invoice]()

[Convert invoice type]()

[Reset an invoice to the Received status]()

[Check for invoice exceptions on a single invoice]()

[Start the processing for an invoice imported via integration with third-party applications]()

