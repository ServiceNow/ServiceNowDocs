---
title: Resolve an ERP posting error on an invoice case
description: Correct the invoice fields that the ERP rejected and resubmit the invoice, so that the Accounts Payable Invoicing AI Specialist can post the invoice to the ERP again.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/t-resolve-erp-posting-error.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 2
keywords: [ERP posting error, integration error task, Fix posting error, Lux Workspace]
breadcrumb: [Use, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Resolve an ERP posting error on an invoice case

Correct the invoice fields that the ERP rejected and resubmit the invoice, so that the Accounts Payable Invoicing AI Specialist can post the invoice to the ERP again.

## Before you begin

An integration error task must exist for the invoice case and must be assigned to you.

Role required:

## About this task

The integration error task explains each ERP error in plain language and recommends the steps to resolve it. Some errors are caused by invoice data that you can correct on the page. Other errors require action outside the page, for example in the ERP system. For how the Accounts Payable Invoicing AI Specialist creates the task, see [ERP posting by the Accounts Payable Invoicing AI Specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/c-ai-specialist-erp-posting.md).

## Procedure

1.  In the LUX Workspace for Accounts Payable Operations, on the **Top priorities** page, select a card labeled **Fix posting error**.

    The status of the card is Posting blocked.

    \[Omitted image "img-top-priorities-fix-posting-error.png"\] Alt text: The Top priorities page with invoice cards labeled Fix posting error. Each card shows the supplier, reference, amount, and the status Posting blocked.

    The invoice case opens on the Review ERP Posting Error view, with the recommended action **Review the ERP posting error details and take action**. The progress bar shows the Payment stage as In progress.

2.  In the Summary section, review the **Error description**.

    The description explains each failed record in plain language. When fields must be corrected, **What to do next** lists each record and field. The summary is AI-generated from the error information that the ERP returned. You can rate it with **Helpful** or **Not helpful**.

3.  If an **Action required** card appears, select **Show** and complete each step that it lists.

    If the data in the ERP system is wrong, for example supplier records, correct it in the ERP system. If the data on the invoice is wrong and you can't edit the field on this page, ask an AP administrator to correct it.

4.  In the Invoice details and Invoice lines sections, correct each highlighted field.

    Invoice lines that have a field the ERP flagged are highlighted and listed first. Only fields on the invoice and invoice lines can be edited on this page.

5.  Select **Save Fields**.

    The message `Your field changes were saved.` appears.

6.  Select **Mark Complete**.

    **Mark Complete** is available after every flagged field is resolved.

7.  In the Mark this posting error complete? dialog box, select **Mark Complete**.

    The message `The invoice was resubmitted for ERP posting.` appears.


## Result

The integration error task is closed, and the invoice moves back to Received. The Accounts Payable Invoicing AI Specialist reruns the checks that your corrections affect and posts the invoice to the ERP again.

