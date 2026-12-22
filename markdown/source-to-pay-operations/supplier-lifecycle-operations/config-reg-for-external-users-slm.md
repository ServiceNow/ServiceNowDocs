---
title: Configure self-registration for external users
description: Configure self-registration so that supplier contacts can register as external users and access the Supplier Collaboration Portal.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/supplier-lifecycle-operations/config-reg-for-external-users-slm.html
release: australia
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-11-10"
reading_time_minutes: 5
breadcrumb: [Install Supplier Collaboration Portal, Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
---

# Configure self-registration for external users

Configure self-registration so that supplier contacts can register as external users and access the Supplier Collaboration Portal.

## Before you begin

**Note:** The Supplier Collaboration Portal must be installed.

Role required: admin

## About this task

Ensure that you have activated the External User Self-Registration plugin \(com.snc.external\_user\_self\_registration\). For more information, see [Activate External User Self-Registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/external-user-registration-plugin.md).

## Procedure

1.  Navigate to **External User Self-Registration** &gt; **User Registration Configurations** and select **New**.

2.  On the User Registration Configuration form, fill in the fields.

    For more information about the form fields and descriptions, see [Create a user registration configuration for external users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/external-user-configuration.md).

3.  From the form context menu, select **Save**.

    The configuration tabs are displayed.

4.  Select the **Registration** tab, and do the following:

    1.  Add the **Supplier Name** field to the Registration Form Fields list.

        -   **Label**: Supplier Name
        -   **Name**: u\_supplier\_name
        -   **Display in Registration Form**: true
        -   **Mandatory**: true
        **Note:**

        -   The **Supplier name** field has been added in the Xanadu December 2024 upgrade. To enable and register this field, customize the registration form by adding the new supplier field with field label: Supplier name and column name: u\_supplier\_name. For more information, see [Configure a user registration configuration for external users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-security/external-user-configuration.md).
        -   If you need to add a supplier contact whose email domain differs from the email domain of the supplier, you must also enable M2M mapping between supplier contacts and suppliers. For more information, see [Enable M2M mapping between supplier contact and suppliers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/enable-m2m-supplier-contacts.md).
    2.  Add the **Relationship Contact Email** field to the Registration Form Fields list.

        -   **Label**: Relationship Contact Email
        -   **Name**: u\_relationship\_contact\_email
        -   **Display in Registration Form**: true
        -   **Mandatory**: false
    3.  In the Mandatory column for the **First name** and **Last name** fields, double-click \(or use the keyboard shortcut\) and select **true** to make these fields required.

    4.  Select the green check mark icon \[Omitted image "green-check-mark.png"\] Alt text: to save your changes.

5.  Select the **Verification** tab and configure it to verify the identity of the registered users.

    When the user verification flow triggers, an activation link is sent to the user's registered email address.

6.  Select the **Transformation** tab, and do the following:

    1.  Select and open the **u\_reg\_xmap\_\[number\]** transformation map that maps the registered users from the User Acti Req \[number\] source table to the User \[sys\_user\] target table.

    2.  In the **Target table** field, search and select **Vendor Contact \[vm\_vdr\_contact\].**

    3.  From the form header, select and hold \(or right-click\) the header bar and select **Save**.

    4.  Scroll down and select the **Field Maps** tab, and then select **New**.

    5.  Select the **Use source script** check box.

        The Source script box is displayed.

    6.  In the return string, enter `supplier_registration` in lowercase letters exactly as shown.

        ```
        answer = (function transformEntry(source) {
        
        	// Add your code here
        	return "supplier_registration"; // return the value to be put into the target field
        
        })(source);
        ```

    7.  From the **Target field** list, select **Source**.

    8.  Select **Submit**.

7.  Select the **Onboarding** tab and in the **User onboarding flow** field, search for and select **Supplier Contact Onboarding**.

8.  Select the **Advanced** tab, and in the **Registration form field configuration** field, open the record producer record.

    Do the following:

    1.  In the **Variables** related list, ensure that the **Supplier Name** and **Relationship Contact Email** variables are displayed.

        The variables are mapped automatically from the registration form fields. If the variables aren't displayed, return to the **Registration** tab and add or correct the fields.

        **Note:** Don't add the variables directly in the **Variables** related list.

    2.  In the **Catalog Client Scripts** related list, select **New**.

    3.  In the **Name** field, enter a name, for example, `Set Variable`.

    4.  From the **Type** list, select **onLoad**.

    5.  From the **UI Type** list, select **All**, and then select the **Applies on a Catalog Item** check box.

    6.  In the **Script** box, copy and paste the code.

        ```
        function onLoad() {
            function getParameterValue(name) {
                var url = top.location.href;
                var value = new URLSearchParams(url).get(name);
                if (value) {
                    return value;
                }
                return false;
            }
        
            if (this && this.location && this.location.pathname) {
                if (getParameterValue("email")) {
                    g_form.setValue("email", getParameterValue("email"));
                    g_form.setReadOnly("email", true);
                }
                if (getParameterValue("supplier_name") && (getParameterValue("supplier_name") != "null")) {
                    g_form.setValue("u_supplier_name", getParameterValue("supplier_name"));
                    g_form.setReadOnly("u_supplier_name", true);
                }
                if (getParameterValue("relationship_contact_email") && (getParameterValue("relationship_contact_email") != "null")) {
                    g_form.setValue("u_relationship_contact_email", getParameterValue("relationship_contact_email"));
                    g_form.setReadOnly("u_relationship_contact_email", true);
                }
            }
        }
        ```

    7.  Select **Save**.


## What to do next

-   Map the external user registration configuration that you just created to the Supplier Collaboration Portal. For more information, see [Map the self-registration configuration to Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/map-ext-user-to-supp-central.md).
-   Configure the sn\_supplier.external\_registration\_profile\_id system property to ensure that registration emails are sent to external users. For more information, see [Configure system property to send registration emails to external users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/sys-prop-reg-email.md).
-   Configure the Vendor Contact table to send emails to contacts during self-registration. For more information, see [Configure the Vendor Contact table to send invitation emails during self-registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/config-vendor-contact-table.md).

-   **[Configure the flow to create approval records for all supplier contact invite requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/invite-contact-approval.md)**  
Typically, an approval record is created only when a supplier contact self-registers to get access to the Supplier Collaboration Portal. However, a supplier admin can configure the Supplier Contact Onboarding flow to create approval records even when a supplier manager adds or invites a new supplier contact.
-   **[Map the self-registration configuration to Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/map-ext-user-to-supp-central.md)**  
Map the external user self-registration configuration to the Supplier Collaboration Portal.
-   **[Configure system property to send registration emails to external users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/sys-prop-reg-email.md)**  
Configure the sn\_supplier.external\_registration\_profile\_id system property so that registration emails are sent to external users for accessing the Supplier Collaboration Portal.
-   **[Configure the Vendor Contact table to send invitation emails during self-registration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/config-vendor-contact-table.md)**  
Configure the Vendor Contact \[vm\_vdr\_contact\] table to send invitation emails to supplier contacts during the self-registration process.
-   **[Enable notifications about self-registration errors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/enable-supp-admin-emails.md)**  
Add the sn\_slm.admin role to the groups to enable supplier admins to receive an email if a supplier contact encounters an error during self-registration.

**Parent Topic:**[Install Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/install-supp-central.md)

**Related topics**  


[Configure the flow to create approval records for all supplier contact invite requests](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/invite-contact-approval.md)

[Enable notifications about self-registration errors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/enable-supp-admin-emails.md)

[Map the self-registration configuration to Supplier Collaboration Portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/map-ext-user-to-supp-central.md)

[Configure system property to send registration emails to external users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/sys-prop-reg-email.md)

