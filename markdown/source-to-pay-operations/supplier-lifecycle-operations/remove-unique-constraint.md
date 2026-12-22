---
title: Remove the unique constraint from Email Domain
description: Multiple supplier records can have the same email domain after removing the unique constraint from the Email Domain column of the Supplier Email Domain \[sn\_slm\_email\_domain\] table.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/remove-unique-constraint.html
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

# Remove the unique constraint from Email Domain

Multiple supplier records can have the same email domain after removing the **unique** constraint from the `Email Domain` column of the Supplier Email Domain \[sn\_slm\_email\_domain\] table.

## Before you begin

Role required: admin

**Important:** This procedure is required only for the upgrade scenarios \(for all earlier versions upgrading to the Xanadu December 2024 release\).

## Procedure

1.  In the navigation filter, enter **sn\_slm\_email\_domain\_list.do**.

2.  Hover over the header, and then select and hold \(or right-click\).

3.  Select **Configure****Table**.

4.  Select **Email Domain** from the **Columns tab** to open the Dictionary Entry of `sn_slm_email_domain` table.

5.  Select the form context menu icon \(\[Omitted image "context-menu.png"\]\) and select **Configure** &gt; **Form Layout**.

6.  From the **Available** list of fields, select the **Unique** field and move it to the **Selected** column.

7.  Select **Save**.

    The **Unique** field is now available in the Dictionary of the `sn_slm_email_domain` table.

8.  Navigate to the Dictionary of `sn_slm_email_domain` table, clear the **Unique** check box and save the form.

    **Note:** If you are still unable to invite a supplier contact with duplicate domain, or if the onboarding playbook is stuck while waiting to send out an email to the supplier contact, follow the troubleshooting steps in the KB article [KB1709872](https://support.servicenow.com/kb?sys_kb_id=43cccf6483ca9a10cdbbc430feaad3d4&id=kb_article_view).


**Parent Topic:**[Enable M2M mapping between supplier contact and suppliers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/enable-m2m-supplier-contacts.md)

**Related topics**  


[Run the fix script to enable M2M mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/run-fix-script.md)

[Verify version record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/verify-version-record.md)

