---
title: Working with outbound invoice
description: ERP integrator validates the invoice with ERP number, processes the integration, and the moves the invoice for payment extraction.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/working-with-outbound-invoice.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Accounts Payable Operations integration framework, Integrate, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Working with outbound invoice

ERP integrator validates the invoice with ERP number, processes the integration, and the moves the invoice for payment extraction.

## Before you begin

Role required: sn\_spend\_intg\_admin or sn\_spend\_intg\_procurement\_integrator

## Procedure

1.  Open `sn_spend_intg_outbound_invoice_list.do` staging table.

    The **Invoice record** is verified with ERP number.

2.  Set the **Integration status** to **Processed**.

    The invoice **Status** is automatically set to **Pending payment**. The invoice is extracted for payment, and the invoice status is set to **Paid**.


