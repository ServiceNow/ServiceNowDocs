---
title: Run the fix script to enable access to Supplier Collaboration Portal
description: Run the Add Supplier Roles fix script when supplier users can't access the Supplier Collaboration Portal, can't see their tasks, or find that some widgets don't load after you install or upgrade the portal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/run-fix-script-supp-central.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-11-30"
reading_time_minutes: 1
keywords: [ServiceNow Store, Fix Scripts, Supplier Collaboration Portal, Import XML, Add Supplier Roles, Run Fix Script]
breadcrumb: [Enable access to Supplier Collaboration Portal, Post-upgrade tasks, Install Supplier Collaboration Portal, Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Run the fix script to enable access to Supplier Collaboration Portal

Run the `Add Supplier Roles` fix script when supplier users can't access the Supplier Collaboration Portal, can't see their tasks, or find that some widgets don't load after you install or upgrade the portal.

## Before you begin

Role required: admin

## About this task

The fix script adds the Supplier Collaboration Portal roles \(sn\_slm.contact and sn\_slm.admin\) to the Employee Center and HR pages and widgets that the portal uses. These roles are added automatically when you install or upgrade the Supplier Collaboration Portal. However, when the Employee Center or HR applications are upgraded, the supplier roles on these pages and widgets may be reset. After an upgrade, check whether supplier users can access the portal. If they can, you don't need to run the fix script. If they can't, run the fix script to restore access.

## Procedure

1.  Download the `SCP_Contact_User_Access.xml` file from the ServiceNow Store.

2.  Navigate to **System Definition** &gt; **Fix Scripts**.

3.  Verify that the application scope is set to **Global**.

4.  Select and hold \(or right-click\) the Name column and select **Import XML**.

5.  Select **Choose file** and select the XML file that you downloaded.

6.  Select **Upload**.

7.  Search for and select the `Add Supplier Roles` script record to open it.

8.  Select **Run Fix Script**.


## Result

After the fix script runs successfully, supplier users with the sn\_slm.contact or sn\_slm.admin role can access the Supplier Collaboration Portal.

**Note:**

-   The fix script only adds roles that are missing and doesn't remove or change existing roles, so it's safe to run more than once.
-   The fix script skips pages and widgets that are set to public.

**Parent Topic:**[Enable access to Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/enable-access-supp-central.md)

**Related topics**  


[Enable access to Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/enable-access-supp-central.md)

