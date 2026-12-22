---
title: ERP posting retry settings and correctable fields
description: The retry settings of the AI Invoice worker control how often the Accounts Payable Invoicing AI Specialist retries a failed posting. Correctable fields are those the ERP Error Interpreter can prompt you to fix.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/r-erp-posting-settings.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: reference
last_updated: "2026-11-30"
reading_time_minutes: 1
keywords: [ERP retry, erp\_retry\_max\_attempts, erp\_retry\_wait\_seconds, correctable fields]
breadcrumb: [Reference, LUX Workspace for Accounts Payable Operations, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# ERP posting retry settings and correctable fields

The retry settings of the AI Invoice worker control how often the Accounts Payable Invoicing AI Specialist retries a failed posting. Correctable fields are those the ERP Error Interpreter can prompt you to fix.

## Retry settings

The retry settings are configuration values of the AI Invoice worker for the Accounts Payable Invoicing AI Specialist. A retry runs only when every failed record of the posting attempt is classified as Auto retry.

|Setting|Default value|Description|
|-------|-------------|-----------|
|ERP integration retry attempts \(`erp_retry_max_attempts`\)|3|Number of times that the Accounts Payable Invoicing AI Specialist retries a failed ERP posting before it creates an integration error task. When no value is set, the Accounts Payable Invoicing AI Specialist doesn't retry, and the failure goes to a person.|
|Wait between ERP retries \(seconds\) \(`erp_retry_wait_seconds`\)|0,60,300|A comma-separated list of wait times in seconds, one for each retry in order. With the default value, the first retry runs immediately, the second after 60 seconds, and the third after 300 seconds. A retry with no wait time in the list runs immediately.|

## Correctable fields

The ERP Error Interpreter names a field to correct only when the field is in the following list. On the Review ERP Posting Error view, you can edit the invoice and invoice line fields.

<table id="r-erp-posting-settings-table-fields"><thead><tr><th>

Record

</th><th>

Fields

</th></tr></thead><tbody><tr><td>

Invoice

</td><td>

-   Supplier invoice number
-   Invoice date
-   Supplier
-   Purchase order
-   Payment terms
-   Tax code
-   Tax jurisdiction code
-   Discounts
-   Shipping
-   Other charges
-   Business owner
-   Legal entity
-   Type
-   Ship-to address fields
-   Ship-from address fields
-   Remit-to address fields

</td></tr><tr><td>

Invoice line

</td><td>

-   Line description
-   Invoiced quantity
-   Line unit price
-   Line amount
-   Unit of measure
-   Supplier part number
-   Order line
-   Cost center
-   Ledger account
-   Tax code
-   Tax jurisdiction code
-   Ship-to address fields

</td></tr><tr><td>

Invoice cost allocation

</td><td>

-   Allocation type
-   Cost center
-   Ledger account
-   Allocate by
-   Allocation amount
-   Allocation percentage
-   Allocation quantity

</td></tr><tr><td>

Invoice tax line

</td><td>

-   Tax type
-   Taxable amount
-   Supplier tax rate
-   Supplier tax
-   Final tax

</td></tr></tbody>
</table>