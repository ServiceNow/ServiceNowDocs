---
title: Properties for Supplier Case Management
description: Use these properties to configure settings for the Supplier Case Management application from the Properties page.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/supplier-lifecycle-operations/config-prop-supp-mgmt.html
release: australia
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Install Supplier Case Management, Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
---

# Properties for Supplier Case Management

Use these properties to configure settings for the Supplier Case Management application from the Properties page.

Navigate to **All** &gt; **Supplier Case Management** &gt; **Properties**.

**Note:** The Properties page displays the properties for the Craft integration only if you have installed the [Craft.io integration for Supplier Lifecycle Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/slo-glossary.md) \(com.snc.sn\_supplier\_craft\) plugin. Select the question mark icon \[Omitted image "question-mark-icon.png"\] Alt text: beside each property field to see the property name corresponding to that field.

<table id="table_xkn_zwh_dtb"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Sys Id of the External User Registration Configuration for Onboarding a contact for a supplier.**sn\_supplier.external\_registration\_profile\_id**

</td><td>

Auto-populated with the sys ID of the user registration configuration you specified in the **Value** field of the **sn\_supplier.external\_registration\_profile\_id** system property.**Note:** Sys ID \(sys\_id\) is a 32-character globally unique identifier \(GUID\) that uniquely identifies each record in an instance.

 For information about configuring this property to send registration emails to external users, see [Configure system property to send registration emails to external users](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/sys-prop-reg-email.md).

</td></tr><tr><td>

Automatic creation of cases from email

 **sn\_supplier.slm\_email**

</td><td>

Automatically creates a supplier case if the incoming email address matches with the email address specified in this property.For information about turning on automatic case creation from incoming emails, see [Enable automatic creation of supplier cases from incoming emails](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/config-email-properties.md).

</td></tr><tr><td>

Enable acceptance flow for supplier cases.**sn\_slm.isAcceptanceFlowEnabled**

</td><td>

If enabled, supplier cases can be closed only if the supplier contact accepts the case resolution. While waiting for the supplier contact's response, the case state changes to **Awaiting acceptance** and an email with the resolution details is sent to the supplier contact.

 If not enabled, supplier cases can be closed without requiring acceptance from the supplier contact.

 For information about completing a supplier case, see [Complete a supplier case from the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/complete-supplier-case.md).

</td></tr></tbody>
</table><table id="table_cft_ax1_a11y"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

API key for craft.**sn\_supplier\_craft.craft.api.key**

</td><td>

Enter the API key that you received with your enterprise account from Craft.

</td></tr></tbody>
</table><table id="table_scp_ax2_a11y"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Allow "Activity Configurations" and "Filters" to be picked from all application scopes.**sn\_supplier\_sp.allow\_all\_apps\_configuration**

</td><td>

Type: Yes \| NoSelect the check box to enable this property.

For information about setting this property for activity configurations, see [Set the property to configure activity configurations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/set-sys-prop-activity-config.md).

</td></tr></tbody>
</table>-   **[Enable automatic creation of supplier cases from incoming emails](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/config-email-properties.md)**  
The supplier administrator can set this property to create a supplier case automatically from an incoming email.
-   **[Email format for contacts linked with multiple suppliers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/email-format-for-contacts-linked-with-multiple-suppliers.md)**  
Contacts linked with multiple suppliers have to include the supplier's legal name while sending emails for automatic creation of cases.

**Parent Topic:**[Install Supplier Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/install-supp-mgmt.md)

**Related topics**  


[Components installed with Supplier Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/installed-with-supp-mgmt.md)

[Explicit Roles in Supplier Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/slo-explicit-roles-plugin.md)

[Application plugin installation sequence in Supplier Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/slm-plugin-list.md)

