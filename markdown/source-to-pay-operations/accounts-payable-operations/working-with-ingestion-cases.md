---
title: Invoice processing cases
description: Typically, Accounts Payable Operations integration with Document Intelligence automatically creates the invoice processing case by extracting data from the invoice that you receive as an attachment via email. However, the Accounts Payable Specialist may need to manually create a new invoice or update details of a partially created invoice in situations where the automated invoice creation process encounters issues or is not available.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/working-with-ingestion-cases.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: concept
last_updated: "2026-12-01"
reading_time_minutes: 3
breadcrumb: [Using Accounts Payable Invoice Processing, Use, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Invoice processing cases

Typically, Accounts Payable Operations integration with Document Intelligence automatically creates the invoice processing case by extracting data from the invoice that you receive as an attachment via email. However, the Accounts Payable Specialist may need to manually create a new invoice or update details of a partially created invoice in situations where the automated invoice creation process encounters issues or is not available.

By default, when an inbound email is received in Accounts Payable Operations integration with Document Intelligence, the invoice processing flow is triggered and an invoice case with a category of **Invoice automation** and sub-category of **Invoice processing** is created. For more information, see [Install Accounts Payable Operations integration with Document Intelligence](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/apm-integration-docintel.md).

## Invoice processing case life cycle

The following figure illustrates the various states that the Invoice processing case goes through during its life cycle, from its creation to closure.

\[Omitted image "ingestion-case-lifecycle-apm.png"\] Alt text: Invoice processing case life cycle

|State|Description|
|-----|-----------|
|New|The case is created.|
|Assigned|The case is assigned.|
|Work in progress|The case is being worked on.|
|Closed complete|The case moves to this state after the invoice approval request is approved by the approver or after the invoice is auto-approved by the approval engine.|
|Closed incomplete|The case moves to this state when the Accounts Payable Specialist confirms that the invoice is a duplicate by selecting **Confirm duplicate**. In the enhanced invoice processing flow, this option is on the Duplicate Invoice exception. When the enhanced flow isn't activated, the option is available when the invoice is in the Suspected duplicate state.|
|Canceled|The case is canceled because it was created in error or is no longer required.|

-   **[Work on an invoice processing case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/work-manual-invoice-ingestion-case.md)**  
Perform different manual actions to process an invoice.
-   **[Case exclusion rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/case-exclusion-rules.md)**  
Case exclusion rules let an AP admin define conditions that stop Invoice Case Management from creating a case from an inbound email. Use exclusion rules to filter out emails that don't need agent attention, so that AP agents focus on genuine invoice inquiries.
-   **[Invoice ingestion process when Document Intelligence is unavailable](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/invoice-ingest-docintel-unavailable.md)**  
When Document Intelligence goes down or when Document Intelligence itself is not installed, and if you receive an invoice document via email, an invoice processing case is created but an invoice record is not created.

**Parent Topic:**[Using Accounts Payable Invoice Processing](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/use-ap-invoice-processing.md)

**Related topics**  


[Invoice ingestion using the AP Invoice API]()

[Rules based engine]()

[Work with invoices]()

[Invoice exceptions]()

[Tolerance Rules and Variances for invoices]()

[Invoice approvals]()

[View invoice documents in the Source-to-Pay Workspace]()

