---
title: Map Microsoft Azure email to ServiceNow instance
description: Map a different email field when the user email in your instance doesn't match the email in your Microsoft tenant.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/employee-experience-foundation/map-azure-email-to-sn-instance.html
release: australia
product: Employee Experience Foundation
classification: employee-experience-foundation
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Configure Notify connector, Microsoft Teams integration for Agent Experience, Configure, ServiceNow for Microsoft Teams and Microsoft 365, Employee Center \(Pro\), Employee Service Management]
---

# Map Microsoft Azure email to ServiceNow instance

Map a different email field when the user email in your instance doesn't match the email in your Microsoft tenant.

## Before you begin

Role required: admin

## About this task

If your email field on the sys\_user table in your ServiceNow® instance does not match email on the Microsoft Azure tenant for the user, then mapping is required. The default mapping is to the email field and stored in the system property field **sn\_now\_azure.user\_email\_field**. Use this procedure to change the email field value as needed.

## Procedure

1.  Copy the **user\_email\_field** value.

    1.  Open your ServiceNow instance.

    2.  Navigate to **All** &gt; **System Security** &gt; **Users and Groups** &gt; **Users**.

    3.  Select a user.

    4.  Select and hold \(or right-click\) the form header and select **Configure** &gt; **Form Layout**.

    5.  In the Create new field section, fill in the fields.

<table id="table_cx1_dmv_gsb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the field as it appears on forms and lists.

 Example: User Principal Name.

</td></tr><tr><td>

Type

</td><td>

Field type set to **String**.

</td></tr><tr><td>

Field length

</td><td>

Length of the field. This field is visible only for certain field types.

</td></tr></tbody>
</table>    6.  Select **Add**.

        \[Omitted image "create-new-field.png"\] Alt text: Create new field

    7.  In the Selected list, move the field to the desired location on the form.

    8.  Select **Save**.

        The field appears on the form in the designated location.

        \[Omitted image "upn-field.png"\] Alt text: New field added to form

        The admin must enter the email used for Microsoft Teams in this field.

        You need to configure the newly created field value as the default field for initiating chats with the employee in Microsoft Teams.

    9.  Select and hold \(or right-click\) the field and select **Show &lt;value of the field name&gt;**.

        \[Omitted image "show-field-name.png"\] Alt text: Show field name

        The dictionary info of the field name can be viewed.

        \[Omitted image "field-name2.png"\] Alt text: Field name

    10. Select and hold \(or right-click\) the **Field** and copy the value.

2.  Change the email field value.

    1.  Navigate to **Notify** &gt; **Microsoft Teams** &gt; **Properties**.

    2.  Paste the copied email field value in the field **Specify a valid teams email field value. This field value will be used when a new Microsoft Teams Conference Call is initiated** of the Microsoft Teams Properties form.

        The default value is `email`.

    3.  Select **Save**.

        **Note:** Ensure that the email address for all the users for the newly created field is updated with the email associated with Microsoft Teams app.


**Parent Topic:**[Notify connector for Microsoft Teams configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/employee-experience-foundation/config-notify-ms-teams.md)

