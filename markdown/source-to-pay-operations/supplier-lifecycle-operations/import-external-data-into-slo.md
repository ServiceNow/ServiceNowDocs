---
title: Add supplier inbound data in an Excel file
description: You can import supplier inbound table data in an Excel file.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/import-external-data-into-slo.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [SLO integration framework, Integrate, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Add supplier inbound data in an Excel file

You can import supplier inbound table data in an Excel file.

## Before you begin

Role required: admin

## Procedure

1.  Select **All**.

2.  In the navigation filter, do one of the following:

    -   To see the list of columns in the supplier location inbound table, enter **sn\_fcms\_intg\_supplier\_location\_inbound\_list.do**.
    -   To see the list of columns in the supplier contact inbound table, enter **sn\_fcms\_intg\_supplier\_contact\_inbound\_list.do**.
    -   To see the list of columns in the supplier payment inbound table, enter **sn\_fcms\_intg\_supplier\_payment\_inbound\_stage\_list.do**.
    -   To see the list of columns in the supplier payment inbound table, enter **sn\_fcms\_intg\_supplier\_legal\_entity\_list.do**.
3.  Select and hold \(or right-click\) any column heading and select **Export** &gt; **.xlsx**.

4.  Select **Download** to save the spreadsheet on your local system.


## Result

Depending on the supplier inbound table you selected, an Excel template is created with the mandatory columns for supplier location, supplier contacts, or supplier payment information. Use this Excel spreadsheet to enter the supplier data that you want to import and store into the SLO inbound staging tables.

## What to do next

Load the supplier data from the excel template into the supplier inbound​ staging tables. For more information, see [Load supplier data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/load-supplier-data.md).

**Parent Topic:**[Supplier Lifecycle Operations integration framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/slo-int-framework.md)

**Related topics**  


[Load supplier data](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/load-supplier-data.md)

