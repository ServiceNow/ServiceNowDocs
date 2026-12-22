---
title: Review and confirm document classification
description: Check how the Accounts Payable Invoicing AI Specialist split an attachment into documents and classified each document, correct anything that is wrong, and then start data extraction.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/t-review-and-confirm-document-classification.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-11-27"
reading_time_minutes: 2
keywords: [classification review, document boundaries, split and classify]
breadcrumb: [Use, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Review and confirm document classification

Check how the Accounts Payable Invoicing AI Specialist split an attachment into documents and classified each document, correct anything that is wrong, and then start data extraction.

## Before you begin

Role required: AP specialist.

## About this task

An email or upload can contain several files, and one file can contain several documents. The Accounts Payable Invoicing AI Specialist splits each file into documents and classifies each document as an invoice, a credit memo, or a supporting document. When it is not confident, the Extraction stage shows Classification review, and extraction starts only after you confirm the result.

## Procedure

1.  Open the invoice case that needs classification review.

    For example, select **Split and classification** in My workload on the home page, or find the case in the Invoice cases list. For the steps to find a case, see [Find and open an invoice case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/t-find-and-open-an-invoice-case.md). You can also select **Review classification** under Related links on the **Full record** view.

2.  On the **AI Overview** view, read the **Summary**.

    The summary states how many attachments and documents the case has and which documents need a decision. For example: `Document 1 was predicted as an invoice with 72% confidence. Review its type, then select Confirm boundaries and classifications to start extraction.`

    \[Omitted image "multiple-classification-apo.png"\] Alt text: Classification review page showing the summary, the attachment list, the Revert to original and Confirm boundaries and classifications buttons, and Document 1 with its type

3.  In the list of attachments, select an attachment.

    Each attachment shows the number of documents and pages that the Accounts Payable Invoicing AI Specialist found. Selecting an attachment displays its documents, and each document shows its page thumbnails.

4.  For each document, check the thumbnails and the document type.

    A warning icon next to the type marks a document that needs your attention.

5.  If the **Document type** is wrong, select the type and then select **Invoice**, **Credit memo**, or **Supporting document**.

6.  If the pages are grouped into the wrong documents, change the grouping.

    You can merge two documents into one, or split a document into a new document after a page. When you change a boundary that the Accounts Payable Invoicing AI Specialist proposed, you're prompted with a message: `You have unsaved changes. Click Confirm boundaries and classifications to save them, or Revert to original to discard them.`\[Omitted image "apo-split-group.png"\] Alt text: Split group, confirm boundaries and classification

7.  Select **Confirm boundaries and classifications**.

    You're prompted with a message: `This action will classify all documents and complete classification. Extraction will start automatically and cannot be reversed. Do you want to proceed?`

8.  Select **OK**.

    To discard your changes and return to the result from the Accounts Payable Invoicing AI Specialist, select **Revert to original** instead.


## Result

The Accounts Payable Invoicing AI Specialist starts extracting data from the documents that you confirmed. If the attachment contained more than one invoice, the system creates a separate invoice case for each additional invoice.

