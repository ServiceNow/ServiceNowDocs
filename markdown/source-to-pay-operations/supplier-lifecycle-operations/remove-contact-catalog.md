---
title: Remove a supplier contact using the supplier catalog
description: Submit a request in the Supplier Collaboration Portal to remove a supplier contact that you no longer require and reassign their tasks.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/remove-contact-catalog.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Raising requests, Using Supplier Collaboration Portal, Use, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Remove a supplier contact using the supplier catalog

Submit a request in the Supplier Collaboration Portal to remove a supplier contact that you no longer require and reassign their tasks.

## Before you begin

Role required: sn\_slm.contact or sn\_slm.admin

## About this task

The **Deactivate user account** catalog item is available only to the primary contact of the supplier and the supplier administrator.

## Procedure

1.  Navigate to the Supplier Collaboration Portal home page by accessing your instance URL and adding a /supplier suffix.

    For example, `https://example.com/supplier`.

2.  Select the supplier from the **My Company** drop-down list of suppliers associated with your profile.

    **Note:** The list of suppliers under **My Company** is available from the Xanadu December 2024 release onwards, only if **M2M mapping between supplier contact and suppliers** is enabled.

3.  In the portal header, select **Raise a request**.

4.  Under the General category, select the **Deactivate user account** catalog item.

    The **Supplier** field is auto-populated with the supplier you have currently selected. This field is available from the Xanadu December 2024 release onwards.

5.  In the **Contact** field, search for and select the contact you want to remove.

6.  In the **Delegate tasks to** field, search for and select a contact to whom you want to reassign the tasks that are currently assigned to the contact being removed.

7.  In the **Reason for offboarding** field, enter the reason for removing the contact.

8.  Select **Submit**.


## Result

The application creates a case of type Offboard supplier contact and assigns it to the supplier manager to take the appropriate action.

When the offboarding case is closed, the contact is removed.

The contact is no longer linked to this supplier, and the open tasks of the contact are reassigned to the contact that you selected. If M2M mapping between supplier contact and suppliers is enabled, the contact stays active for the other suppliers. You can add the contact again later by inviting the contact. The contact is then reactivated and linked to the new supplier.

**Parent Topic:**[Raising requests from the Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/supp-catalog-req.md)

**Related topics**  


[Add or remove a supplier location using the supplier catalog]()

[Add a supplier contact using the supplier catalog]()

[Ask a question using the supplier catalog]()

[Submit an idea using the supplier catalog]()

[Submit an issue using the supplier catalog]()

[Update banking details using the supplier catalog]()

[Update company profile using the supplier catalog]()

[Request elevated access]()

[Update default supplier]()

[Update tax information using the supplier catalog]()

[Request something else using the supplier catalog]()

[Raising requests from the Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/supp-catalog-req.md)

