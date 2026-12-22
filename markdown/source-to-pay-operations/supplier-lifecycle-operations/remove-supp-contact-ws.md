---
title: Remove a supplier contact from the Source-to-Pay Workspace
description: Remove non-essential supplier contacts for a supplier from the Source-to-Pay Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/remove-supp-contact-ws.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manage supplier contacts, Using Source-to-Pay Workspace, Use, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Remove a supplier contact from the Source-to-Pay Workspace

Remove non-essential supplier contacts for a supplier from the Source-to-Pay Workspace.

## Before you begin

Role required: sn\_slm.owner, sn\_slm.manager, sn\_slm.admin

**Note:** Users with the sn\_slm.owner role can remove contacts only for the suppliers that they manage. Users with sn\_slm.manager and sn\_slm.admin roles can remove supplier contact for any supplier.

## Procedure

1.  Navigate to **All** &gt; **Supplier Lifecycle Operations** &gt; **Source-to-Pay Workspace**.

2.  Under Quick actions, select **Manage my suppliers**.

    The My suppliers page is displayed.

3.  Select the legal name of the supplier.

4.  Navigate to the **Stakeholders** tab and then select **Supplier contacts**.

5.  Select the supplier.

6.  Select **Remove Contact**.

    **Note:** A contact can be removed only when at least two contacts exist in the supplier contact list.

7.  From the **Reassign tasks to** drop-down list, select a contact to whom you want to reassign the tasks.\[Omitted image "remove-supplier-contact.png"\] Alt text: Remove supplier contacts dialog box for reassigning tasks.

8.  From the **Reassignment reason** drop-down list, select the reason for reassignment.

9.  Select **Remove**.


## Result

The contact is no longer linked to this supplier, and the open tasks of the contact are reassigned to the contact that you selected. If M2M mapping between supplier contact and suppliers is enabled, the contact stays active for the other suppliers. You can add the contact again later by inviting the contact. The contact is then reactivated and linked to the new supplier.

**Parent Topic:**[Manage supplier contacts from the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/managing-contacts-smw.md)

**Related topics**  


[Add a supplier contact from the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/add-supplier-contact.md)

[Elevate a contact to the primary contact role from the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/elevate-contact-ws.md)

[Restrict the primary contact role for a contact from the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/restrict-contact-ws.md)

