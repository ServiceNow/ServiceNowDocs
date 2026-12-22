---
title: Invoice processing details
description: Accounts Payable Specialists can use the Invoice processing detailed form to view the invoice details. Invoice processing detail is found in the sn\_apm\_invoice\_attributetable.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/invoice-processing-form.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: reference
last_updated: "2026-12-01"
reading_time_minutes: 1
breadcrumb: [Invoice processing case form, Reference, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Invoice processing details

Accounts Payable Specialists can use the Invoice processing detailed form to view the invoice details. Invoice processing detail is found in the `sn_apm_invoice_attribute`table.

|Tab|Description|
|---|-----------|
|Approval date|The date, in DD/MM/YYYY format, on which an invoice was approved for payment, either automatically or manually.|
|Auto approved|Indicates whether the invoice was automatically approved by the system without manual review.|
|Created|The date and time the invoice was created in DD/MM/YYYY and HH:MM:SS format.|
|Created by|Name of the person who created the invoice.|
|Exceptions|Exception engine evaluates the invoice. A boolean value is set to true if the invoice gets stuck with exceptions, or otherwise it is set to false.|
|Extraction failed|Indicates whether the automated invoice data extraction process encountered errors.|
|Invoice|Name of the invoice.|
|Last exception check time|Timestamps of the last exception check performed on the invoice in DD/MM/YYYY and HH:MM:SS format.|
|Manual review in ingestion|Indicates whether the invoice was manually submitted by an Accounts Payable specialist instead of through an automated process.|
|Matching error|Indicates whether the invoice encountered the **Mapping error** state. Used only when the enhanced invoice processing flow isn't activated.|
|Rejected|Indicates that the invoice or line has been rejected and will not be processed for payment.|
|Suspected duplicate|Indicates whether the invoice is suspected to be a duplicate of another invoice in the system. The value is set to true for invoices that run into the **Suspected duplicate** state, otherwise, it is false. Used only when the enhanced invoice processing flow isn't activated.|
|Sys\_id|Unique ID of the invoice processing detail record.|
|Tags|Invoice processing detail-related tags.|
|Tolerance applied|Indicates whether tolerance rules were applied so the invoice can proceed despite variances.|
|Updated|Timestamp of the invoice processing detail updated in DD/MM/YYYY and HH:MM:SS format.|
|Updated by|Name of the person who updates the invoice processing detail record.|
|Updates|Integer value set if any updates are performed on the invoice processing detail record.|

**Parent Topic:**[Invoice processing case form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/invoice-processing-case-form.md)

