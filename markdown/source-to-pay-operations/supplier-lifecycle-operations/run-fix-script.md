---
title: Run the fix script to enable M2M mapping
description: Run the fix script to enable M2M mapping between supplier contact and suppliers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/run-fix-script.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Enable M2M mapping between supplier contact and suppliers, Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Run the fix script to enable M2M mapping

Run the fix script to enable M2M mapping between supplier contact and suppliers.

## Before you begin

Verify that the application scope is set to Supplier Common Architecture. For more information, see [Application picker](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/c_ApplicationPicker.md).

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Fix Scripts**.

    Verify that the application scope is set to Supplier Common Architecture.

2.  Select **New**.

3.  Fill in the following fields to create the fix script:

<table id="table_fxl_tx4_mdc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Unique, descriptive name for the fix script.

</td></tr><tr><td>

Description

</td><td>

Include the disclaimer: **This script is intended for a one-time execution in an instance and must remain unaltered**.

</td></tr><tr><td>

Script

</td><td>

Enter the following code for the fix script:```
var m2mEnableUtil = new sn_slm.M2MSupplierSupportUtil();
gs.info("Current status of M2M Supplier support: " + m2mEnableUtil.isM2MSupplierSupported());
gs.info("Enabled M2M supplier support: " + m2mEnableUtil.enableM2MSupplierSupport());
```

</td></tr></tbody>
</table>    \[Omitted image "run-fix-script.png"\] Alt text: Fix script details page

4.  Save and select **Run Fix Script**.

    A version record is created after the script is executed.


## What to do next

Verify if the version record is created for `M2MSupplierSupportUtil script include`.

**Parent Topic:**[Enable M2M mapping between supplier contact and suppliers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/enable-m2m-supplier-contacts.md)

**Related topics**  


[Verify version record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/verify-version-record.md)

[Remove the unique constraint from Email Domain](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/remove-unique-constraint.md)

