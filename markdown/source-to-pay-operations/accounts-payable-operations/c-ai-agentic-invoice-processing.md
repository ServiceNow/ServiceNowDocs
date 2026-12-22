---
title: AI agents for invoice processing
description: AI agents classify, split, extract, stage, and normalize invoice documents attached to an invoice case. AP teams work from structured data instead of entering values manually.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/c-ai-agentic-invoice-processing.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-11-27"
reading_time_minutes: 6
keywords: [AI agents, invoice triage, invoice extraction, invoice normalization]
breadcrumb: [Accounts Payable Invoicing AI Specialist, Explore, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# AI agents for invoice processing

AI agents classify, split, extract, stage, and normalize invoice documents attached to an invoice case. AP teams work from structured data instead of entering values manually.

Each AI agent takes an invoice case number as input, finds the attachments on the matching invoice case, and passes its result to the next stage. The AI Invoice worker agent runs the specialized invoice agents in sequence. It enforces the dependencies between stages, stops when a blocking condition occurs, and returns the outcome of each stage.

## Agents and tool in the capture stages

|Name|Type|What it does|
|----|----|------------|
|Invoice Document Triage|AI agent|Reads each attachment on the invoice case and decides whether it holds one document or several. It identifies the document boundaries and classifies each document as an invoice, a credit memo, or a supporting document. It then creates an invoice stage record in `sn_ap_ic_invoice_stage` with the classification result.|
|Invoice Document Split and Process Split documents|Tool|Splits the invoice documents and processes the split documents. It creates invoice stage records with the classification result, creates an AP case for each invoice, and copies the supporting documents to the AP cases that it creates.|
|Invoice Extraction and Staging Agent|AI agent|Reads the invoice document and extracts the header fields and line-item fields, each with a confidence score. It saves the extraction as a file and then creates records in `sn_ap_ic_invoice_stage` and `sn_ap_ic_invoice_line_stage`.|
|Invoice Normalization Agent|AI agent|Normalizes the extracted values by using only the saved extraction file. It does not read the invoice document again. It updates the invoice stage and invoice line stage records with the normalized values.|

## How the Invoice Normalization Agent normalizes values

The Invoice Normalization Agent derives one locale profile for the document from the formatting that appears in the extracted values. If the formatting does not identify the locale, the agent uses the supplier jurisdiction and the buyer jurisdiction. The agent applies the same profile to every value in the document:

-   The currency code is set to an ISO 4217 code.
-   Dates is set to the `yyyy-mm-dd` format.
-   Amounts, decimals, quantities, and tax rates is set to plain numeric values.

The agent never re-extracts or retypes a value. It returns the normalized header values, the locale profile, any fields that it could not resolve, and the result of saving the values. The tool that saves the values matches each line in the normalized file to an invoice line stage record by position.

This locale-based approach is the basis for the currency and amount behavior in [AI-based currency and amount determination](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/c-ai-currency-and-amount-determination.md).

## Review of document classification and boundaries

The triage result for a case records each attachment and the documents that the Invoice Document Triage agent found in it. For each document, the result holds the page range, the classification, a classification confidence score, and the evidence for the classification. For every document after the first in a file, the result also holds a boundary confidence score and its evidence. Each document is in the `review_required` state until a person confirms it, and then it moves to `confirmed`.

Classification and document splitting are steps within the Extraction stage of the invoice pipeline, not stages of their own. The pipeline stages are Extraction, Determination, Exceptions, Approval, and Payment. When you review the triage result, you can confirm each document or revert to the original AI result. After classification is confirmed, the AI Invoice worker agent runs extraction. After extraction is confirmed, it creates the invoice.

When a document needs review, the case opens on the **AI Overview** tab. The Extraction stage in the progress bar shows **Classification review**. A summary explains what needs your attention. For example, a summary can state that the case arrived with one attachment split into one document. It can also state that the AI predicted the document as an invoice with 72% confidence.

The review page lists the attachments on the left, with the number of documents and pages in each. On the right, a card for each document shows its page range, a preview of the page, and a drop down list with the document type. The page has two buttons:

-   **Revert to original** restores the result that the AI produced.
-   **Confirm boundaries and classifications** confirms your changes and starts extraction.

The document type can be **Invoice**, **Credit memo**, or **Supporting document**.

## Example: one PDF with three documents

A supplier emails one PDF that has three pages. The Invoice Document Triage agent finds three documents in the file, and a person confirms each one.\[Omitted image "multiple-classification-apo.png"\] Alt text: Split and Classification

|Document|Page|Classification|Classification confidence|Boundary confidence|
|--------|----|--------------|-------------------------|-------------------|
|Invoice 6068619784-4|1|Invoice|98%|Not applicable. It is the first document in the file.|
|Credit memo IN788509721449|2|Credit memo|99%|99%|
|Warranty certificate|3|Supporting document|93%|97%|

For each document, the agent also records the evidence for its decision. For the second document, the evidence is that page 2 starts with a **CREDIT MEMO** header and a new document number, and that the amounts are negative.

After the documents are confirmed, the split tool creates one record for each invoice or credit memo. In this example, the credit memo stays on case INVC0001648 and produces invoice INV0001399 for -990.00 USD. The invoice moves to a new case, INVC0001649, which has INVC0001648 as its parent, and produces invoice INV0001400 for 20,000.00 USD.

The Invoice Extraction and Staging Agent then reads each document and records a confidence score and a reason for every field. For the credit memo, the scores include the following values:

|Field|Extracted value|Confidence|
|-----|---------------|----------|
|Supplier invoice number|IN788509721449|99%|
|Invoice date|11/14/2026|99%|
|Invoice amount|-990.00|99%|
|Invoice currency|USD|78%|
|Bill-to state or province|Not extracted|55%|

The currency score is lower than the others because the document shows only the dollar symbol. The agent records that reason with the score. The bill-to state score is low because the address line is duplicated in the document text.

Finally, the Invoice Normalization Agent starts from the saved extraction file. It finds the file, loads it, runs the normalization script, saves the normalized file, and updates the invoice stage records from that file. The agent run for the case completes without errors.

On the case, the **AI Overview** tab shows the progress bar with the stages Received, Extraction, Determination, Exceptions, Approval, and Payment. When extraction is confirmed, the Extraction stage shows **Complete** and the page shows **Extraction confirmed**.

On the **Home** page, the **My workload** widget counts the items that need your review in the categories **Split and classification**, **Extraction**, **Exceptions**, **Approval**, **Rejection**, and **ERP**.

## Low confidence and human review

When the extraction file reports gaps, or a mandatory field has a confidence score below the threshold, the staging step creates a human review task. The invoice case then waits for a person to review it. The result of the staging step shows that review is required and lists the reasons.

