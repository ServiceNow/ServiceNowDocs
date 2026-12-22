---
title: Invite a member to access the Supplier Collaboration Portal
description: Invite supplier contacts to access the Supplier Collaboration Portal so that they can raise requests and start working on their assigned tasks.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/supplier-lifecycle-operations/invite-member-supp-portal.html
release: australia
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
keywords: [Supplier Collaboration PortalContacts widget, supplier contacts, self-registration, Invite contacts dialog box, Contact emails, Send invites]
breadcrumb: [Using Supplier Collaboration Portal, Use, Supplier Lifecycle Operations, Finance and Supply Chain]
---

# Invite a member to access the Supplier Collaboration Portal

Invite supplier contacts to access the Supplier Collaboration Portal so that they can raise requests and start working on their assigned tasks.

## Before you begin

Before performing this task, ensure that you do the following:

-   Self-registration must be configured for external users. For more information, see [Configure self-registration for external users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/config-reg-for-external-users-slm.md).
-   The external user registration configuration must be mapped to the Supplier Collaboration Portal. For more information, see [Map the self-registration configuration to Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/map-ext-user-to-supp-central.md).
-   The **sn\_supplier.external\_registration\_profile\_id** system property must be configured so that registration emails are sent to external users. For more information, see [Configure system property to send registration emails to external users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/sys-prop-reg-email.md).

Role required: sn\_slm.contact

## About this task

The **Invite** option in the Contacts widget is available only to the primary supplier contact and the supplier administrator. Only the primary supplier contact and the supplier administrator can invite new members to access the Supplier Collaboration Portal.

The email address is validated against the following rules before the invitation is sent to supplier contacts. The validation depends on the state of the M2M mapping between supplier contact and suppliers.

-   If M2M mapping turned off, a contact that is active on another supplier can't be added.
-   If M2M mapping is enabled, a contact that is active on another supplier can be added only if that supplier is the parent or a subsidiary of the supplier. The email domain isn't checked.
-   An inactive contact, for example, a contact that was offboarded or rejected earlier, can be added if these checks pass. The contact is reactivated, linked to the supplier, and receives a password-reset email instead of a registration email.
-   An existing user account that has roles other than snc\_external and sn\_slm.contact can't be added as a supplier contact.

## Procedure

1.  Navigate to the Supplier Collaboration Portal home page by accessing your instance URL and adding a /supplier suffix.

    For example, `https://example.com/supplier`.

2.  In the My contacts widget, select **Invite**.

    The Invite contacts dialog box is displayed.

3.  In the **Contact emails** field, enter the email address of the contact that you want to invite.

    You can invite more than one contact by entering multiple email addresses separated by a comma.

4.  Select **Add**.

5.  From the **Role** list next to each email address, select one of the following options:

    -   **Contact**: Manages assigned files
    -   **Primary**: Manages all contacts and files
6.  Select **Send invites**.

    A confirmation message is displayed. New contacts receive an email with the registration link.

    If the contact is already a user but inactive, and the email address passes all validation checks, the contact is reactivated and receives a password-reset email instead of a registration link.

    An email address that can't be added is listed with the reason, for example:

    -   The email address is already associated with an existing account.
    -   The email address is already invited.
    -   The domain of the email address is associated with another supplier. This check applies only if M2M mapping isn't enabled.
    If a contact can't be invited, the invitation case is closed with the following note: `Only valid contacts were invited. Please re-invite the other contacts.`


## What to do next

The invited member receives an email with the registration link to the Supplier Collaboration Portal. For more information, see [Register to the Supplier Collaboration Portal as an invited member](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/register-invited-member-supp-central.md).

**Related topics**  


[Using Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/use-supp-central.md)

[Register to the Supplier Collaboration Portal as an invited member](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/register-invited-member-supp-central.md)

