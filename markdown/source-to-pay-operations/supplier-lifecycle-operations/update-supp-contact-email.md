---
title: Update the supplier contact email from the Supplier Collaboration Portal
description: Update the email address of the contacts so that they don't miss any email notifications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/supplier-lifecycle-operations/update-supp-contact-email.html
release: australia
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Managing supplier contacts, Using Supplier Collaboration Portal, Use, Supplier Lifecycle Operations, Finance and Supply Chain]
---

# Update the supplier contact email from the Supplier Collaboration Portal

Update the email address of the contacts so that they don't miss any email notifications.

## Before you begin

Role required: sn\_slm.contact

## About this task

The **Update email** option is available only to the primary supplier contact and the supplier administrator.

**Note:**

-   If M2M mapping between supplier contact and suppliers isn't enabled, the email domain must be registered to your supplier in the Supplier Email Domain \[sn\_slm\_email\_domain\] table.
-   If M2M mapping is enabled, the email domain isn't checked.
-   In both cases, you can't use an email address that another active contact already uses.

## Procedure

1.  Navigate to the Supplier Collaboration Portal home page by accessing your instance URL and adding a /supplier suffix.

    For example, `https://example.com/supplier`.

2.  In the Contacts widget, select a contact to open the contact's profile page.

3.  Select **Update email**.

4.  In the **Email** field, enter or update the email address of the contact.

5.  Select **Submit**.


## Result

The email address of the supplier contact is updated.

**Parent Topic:**[Managing supplier contacts from the Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/managing-contacts-scp.md)

**Related topics**  


[Managing supplier contacts from the Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/managing-contacts-scp.md)

[Elevate a contact to the primary contact role from the Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/elevate-contact-portal.md)

[Restrict the primary contact role for a contact from the Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/restrict-contact-portal.md)

[Reassign tasks to a different contact from the Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/reassign-task-contact.md)

[Remove a supplier contact from the Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/remove-supplier-contact.md)

