---
title: Configure system property to send registration emails to external users
description: Configure the sn\_supplier.external\_registration\_profile\_id system property so that registration emails are sent to external users for accessing the Supplier Collaboration Portal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/supplier-lifecycle-operations/sys-prop-reg-email.html
release: brazil
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure self-registration for external users, Install Supplier Collaboration Portal, Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Configure system property to send registration emails to external users

Configure the sn\_supplier.external\_registration\_profile\_id system property so that registration emails are sent to external users for accessing the Supplier Collaboration Portal.

## Before you begin

Registration for external users must be configured. For instructions, see [Configure self-registration for external users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/config-reg-for-external-users-slm.md).

Role required: sn\_slm.admin

## Procedure

1.  Navigate to **External User Self-Registration** &gt; **User Registration Configurations**.

2.  Open the record for the user registration configuration.

3.  Select the context menu icon \[Omitted image "context-menu.png"\] Alt text:, and then select **Copy sys\_id**.

4.  In the navigation filter, enter `sys_properties.list`.

    The entire list of properties in the System Properties \[sys\_properties\] table appears.

5.  In the **Name** search field, enter `sn_supplier.external_registration_profile_id`.

6.  Select the **sn\_supplier.external\_registration\_profile\_id** system property.

7.  In the **Value** field, paste the sys\_id of the user registration configuration.

8.  Select **Update**.

    On the Supplier Case Management Properties page, the **Sys Id of the External User Registration Configuration for Onboarding a contact for a supplier** field is auto-populated. The value comes from the sys\_id you specified in the **Value** field of the **sn\_supplier.external\_registration\_profile\_id** system property.


**Parent Topic:**[Configure self-registration for external users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/config-reg-for-external-users-slm.md)

**Related topics**  


[Configure the Vendor Contact table to send invitation emails during self-registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/config-vendor-contact-table.md)

[Enable notifications about self-registration errors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/supplier-lifecycle-operations/enable-supp-admin-emails.md)

