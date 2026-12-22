---
title: Add a supplier contact from the Source-to-Pay Workspace
description: Add supplier contacts so that they can access the Supplier Collaboration Portal and start working on the most important tasks.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/supplier-lifecycle-operations/add-supplier-contact.html
release: australia
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-11-10"
reading_time_minutes: 3
breadcrumb: [Manage supplier contacts, Using Source-to-Pay Workspace, Use, Supplier Lifecycle Operations, Finance and Supply Chain]
---

# Add a supplier contact from the Source-to-Pay Workspace

Add supplier contacts so that they can access the Supplier Collaboration Portal and start working on the most important tasks.

## Before you begin

-   Self-registration must be configured for external users. For more information, see [Configure self-registration for external users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/config-reg-for-external-users-slm.md).
-   Map the external user registration configuration to the Supplier Collaboration Portal. For more information, see [Map the self-registration configuration to Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/map-ext-user-to-supp-central.md).
-   The **sn\_supplier.external\_registration\_profile\_id** system property must be configured so that registration emails are sent to external users. For more information, see [Configure system property to send registration emails to external users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/sys-prop-reg-email.md).

Role required: sn\_slm.owner, sn\_slm.manager, sn\_slm.admin

**Note:** Users with the sn\_slm.owner role can add contacts only for the suppliers that they manage. Users with sn\_slm.manager and sn\_slm.admin roles can add supplier contacts for any supplier.

## About this task

The email address is validated against the following rules before the invitation is sent to supplier contacts. The validation depends on the state of the M2M mapping between supplier contact and suppliers.

-   If M2M mapping turned off, a contact that is active on another supplier can't be added.
-   If M2M mapping is enabled, a contact that is active on another supplier can be added only if that supplier is the parent or a subsidiary of the supplier. The email domain isn't checked.
-   An inactive contact, for example, a contact that was offboarded or rejected earlier, can be added if these checks pass. The contact is reactivated, linked to the supplier, and receives a password-reset email instead of a registration email.
-   An existing user account that has roles other than snc\_external and sn\_slm.contact can't be added as a supplier contact.

## Procedure

1.  Navigate to **All** &gt; **Supplier Lifecycle Operations** &gt; **Source-to-Pay Workspace**.

2.  Under **Quick Actions**, select **Manage my suppliers**.

3.  Select the legal name of the supplier for which you want to add a supplier contact.

    The supplier details page is displayed.

4.  Navigate to the **Stakeholders** tab, and then select **Supplier contacts**.

5.  Select **Add**.

    **Note:** The **Add** button is visible only after the external user configuration is completed. If the button is not displayed, ensure that you have completed all the prerequisites.

6.  In the **Contact emails** field, enter the email address of the contact that you want to invite.

    You can invite more than one contact by entering multiple email addresses separated by a comma.

7.  Select **Add**.

8.  From the **Role** drop-down list, select one of the following options:

    -   **Contact**: Supplier contact role is assigned to the selected user.
    -   **Primary**: Primary contact role is assigned to the selected user.
9.  Select **Send invites**.

    \[Omitted image "add-supplier-contact.png"\] Alt text: Add Supplier contacts dialog box.

    A confirmation message is displayed. New contacts receive an email with the registration link.

    If the contact is already a user but inactive, and the email address passes all validation checks, the contact is reactivated and receives a password-reset email instead of a registration link.

    An email address that can't be added is listed with the reason, for example:

    -   The email address is already associated with an existing account.
    -   The email address is already invited.
    -   The domain of the email address is associated with another supplier. This check applies only if M2M mapping isn't enabled.
    If a contact can't be invited, the invitation case is closed with the following note: `Only valid contacts were invited. Please re-invite the other contacts.`


## What to do next

For information about how invited supplier contacts complete their registration, see [Register to the Supplier Collaboration Portal as an invited member](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/register-invited-member-supp-central.md).

**Parent Topic:**[Manage supplier contacts from the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/managing-contacts-smw.md)

**Related topics**  


[Remove a supplier contact from the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/remove-supp-contact-ws.md)

[Elevate a contact to the primary contact role from the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/elevate-contact-ws.md)

[Restrict the primary contact role for a contact from the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/restrict-contact-ws.md)

