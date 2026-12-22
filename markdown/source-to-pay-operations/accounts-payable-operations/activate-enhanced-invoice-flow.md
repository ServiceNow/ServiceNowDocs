---
title: Activate the enhanced invoice processing flow
description: Move your instance from the legacy invoice states to the enhanced invoice processing flow, where determination rules and exceptions handle duplicate checks and purchase order line mapping.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/activate-enhanced-invoice-flow.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 3
keywords: [enhanced invoice flow, legacy invoice states, migration]
breadcrumb: [Post upgrade tasks for APO, Upgrade Accounts Payable Operations, Components installed with Accounts Payable Invoice Processing, Install Accounts Payable Invoice Processing, Configure, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Activate the enhanced invoice processing flow

Move your instance from the legacy invoice states to the enhanced invoice processing flow, where determination rules and exceptions handle duplicate checks and purchase order line mapping.

## Before you begin

Role required: admin

Review your customizations before you activate the enhanced flow. The legacy state values stay in the system for backward compatibility, but invoices no longer move to them after activation.

## About this task

New instances use the enhanced invoice processing flow. If you upgrade from an earlier release, your instance keeps the legacy invoice states until you activate the enhanced flow. In the enhanced flow, invoices don't move to the following states:

-   Suspected duplicate
-   Review mapping
-   Mapping error
-   Mapping complete

Instead, determination rules run the duplicate check and purchase order matching, and any issue that needs your review is raised as an invoice exception, such as Duplicate Invoice or Review purchase order line mapping. For more information, see [Determination rules in Accounts Payable Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/determination-rules.md) and [Invoice exceptions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/work-with-invoice-exceptions.md).

When you activate the enhanced flow, the **APM - Activate Enhanced Invoice Flow** scheduled job does the following:

-   Sets the **sn\_ap\_apm.disable\_legacy\_invoice\_states** system property to `true`.
-   Sets the **sn\_ap\_apm.enforce\_invoice\_mandatory\_checks** system property to `false`, so that determination rules and exceptions handle incomplete invoice data.
-   Moves in-flight invoices out of the legacy states to the Received state and restarts the invoice processing playbook for each invoice.

The migration runs in the background in batches. The invoices change as follows.

|Invoice state before activation|Result after activation|
|-------------------------------|-----------------------|
|Confirmed duplicate|No change. The invoice stays in the Confirmed duplicate state.|
|Suspected duplicate|The invoice moves to the Received state. The **Suspected duplicate** flag on the invoice processing details record is cleared. All other invoice data is kept.|
|Mapping error|The invoice moves to the Received state. The purchase order line, suggested purchase order line, and mapping source are cleared on the invoice lines. All other invoice line data is kept. The **Mapping error** flag on the invoice processing details record is cleared.|
|Review mapping|The invoice moves to the Received state. The purchase order is kept. The purchase order line, suggested purchase order line, and mapping source are cleared on the invoice lines. The **Review mapping** flag on the invoice processing details record is cleared.|
|Mapping complete|The invoice moves to the Received state. The purchase order and the purchase order lines are kept. The flags on the invoice processing details record aren't changed.|

The **Mapping error** and **Review mapping** migrations also clear the **Suspected duplicate** flag. The invoice lines of every migrated invoice also move to the Received state.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Scheduled Jobs**.

2.  Open the **APM - Activate Enhanced Invoice Flow** scheduled job.

3.  Select **Execute Now**.

    The **sn\_ap\_apm.disable\_legacy\_invoice\_states** system property is set to `true`, and the migration of in-flight invoices starts in the background.

4.  Optional: To verify the migration, navigate to **All** &gt; **System Logs** &gt; **All** and search for messages that start with `APM Legacy Invoice State Migration`.

    The migration logs the number of invoices processed in each batch and an `All transactions completed` message when it finishes.


## Result

Invoices in your instance follow the enhanced invoice processing flow. Duplicate checks and purchase order line mapping issues appear as exceptions on the invoice processing case.

## What to do next

**Important:** Don't set the property back to `false` after the migration runs.

