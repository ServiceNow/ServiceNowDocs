---
title: Run glide fix script to migrate existing data
description: After upgrading the instance from Washington DC to Brazil release, manually run the glide fix script. This updates the invoice and invoice line tables to their respective base tables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/accounts-payable-operations/run-fix-script-to-migrate-existing-data.html
release: brazil
product: Accounts Payable Operations
classification: accounts-payable-operations
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 2
keywords: [re-parenting invoice tables]
breadcrumb: [Post upgrade tasks for APO, Upgrade Accounts Payable Operations, Components installed with Accounts Payable Invoice Processing, Install Accounts Payable Invoice Processing, Configure, Accounts Payable Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Run glide fix script to migrate existing data

After upgrading the instance from Washington DC to Brazil release, manually run the glide fix script. This updates the invoice and invoice line tables to their respective base tables.

## Before you begin

**Note:** Run this fix script only if you upgraded from the Washington DC release or earlier. If your instance was provisioned on Xanadu or later, the invoice and invoice line tables already extend their base tables and no action is required. The script detects this and exits without making changes, writing `No reparenting required` to the system log. This result is expected and does not indicate a failure.

Role required: admin

## About this task

The base invoice and base invoice line tables were introduced in Xanadu. This one-time migration brings invoice data created before the upgrade into line with the current table structure. For more information, see [Restructured Invoice table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/restructured-apo-invoice-table.md).

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Fix Scripts**.

2.  Select **New**.

    A new Fix script record opens.

3.  Open the fix script record.

4.  Enter **Name** as re-parent invoice table.

5.  Deselect the **Record for rollback** check box.

6.  In the **Script** field, add the following code for the invoice line:

    ```
    (function() {
                const invoiceLinetableToReparent = "sn_shop_invoice_line";
                const invoiceLineNewExtends = "sn_fin_base_invoice_line";
                const oldExtends = "";
    var invoiceLineGr = new GlideRecord("sys_db_object");
            invoiceLineGr.get("name", invoiceLinetableToReparent);
            if(invoiceLineGr.super_class.name == invoiceLineNewExtends) {
                gs.info("{0} table already reparented to {1}. No reparenting required.", invoiceLinetableToReparent, invoiceLineNewExtends);
                return;
            }
    try {
                
                var invoiceLinetpc = new GlideTableParentChange(invoiceLinetableToReparent);
                var reparentInvoiceLineResult = invoiceLinetpc.change(oldExtends, invoiceLineNewExtends);
    
            } catch (e) {
                gs.warn("Table parent change for sn_shop_invoice_line did not complete. Error: {0}", e);
            } 
    })();
    
    ```

7.  In the **Script** field, add the following code for invoice:

    ```
     (function() {
            const invoiceTableToReparent = "sn_shop_invoice";
            const oldExtends = "";
            const invoiceNewExtends = "sn_fin_base_invoice";
    var invoiceGr = new GlideRecord("sys_db_object");
            invoiceGr.get("name", invoiceTableToReparent);
            if(invoiceGr.super_class.name == invoiceNewExtends){
                gs.info("{0} table already reparented to {1}. No reparenting required.", invoiceTableToReparent, invoiceNewExtends);
                return;
            }
     try {
                var tpc = new GlideTableParentChange(invoiceTableToReparent);
                var reparentResult = tpc.change(oldExtends, invoiceNewExtends);
            } catch (e) {
                gs.warn("Table parent change for sn_shop_invoice did not complete. Error: {0}", e);
            } 
     })();
    
    ```

8.  Select**Save**.

9.  Select **Submit**.

    The Fix script is created.

10. Select **Run Fix Script**.

11. Navigate to **All** &gt; **System Definition** &gt; **Tables** and verify that the re-parenting succeeded.

    1.  Open `sn_shop_invoice` table and confirm that **Extends table** shows `sn_fin_base_invoice`.

    2.  Repeat for `sn_shop_invoice_line`, which must extend `sn_fin_base_invoice_line`.

    If either table still shows no parent table, check the system log for warnings from this fix script. For guidance on unmigrated invoice data, see [Restructured Invoice table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/restructured-apo-invoice-table.md).


## Result

The parent invoice and invoice line tables are changed to respective base tables.

**Related topics**  


[Run the fix script for Accounts Payable Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/accounts-payable-operations/run-fix-script-for-apo.md)

