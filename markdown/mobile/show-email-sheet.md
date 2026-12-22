---
title: Show email sheet
description: Set the ShowEmailSheet mobile property to change the default behavior for smart buttons that are configured to send email.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/mobile/show-email-sheet.html
release: brazil
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 1
breadcrumb: [Mobile properties, Before implementation, Configuration detail, Configuring the Mobile Platform, Mobile Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Show email sheet

Set the ShowEmailSheet mobile property to change the default behavior for smart buttons that are configured to send email.

## Before you begin

Role required: admin

**Note:** If the property is not set, the app displays the mail compose sheet in the user's default mail app if it is configured with an email account.

## Procedure

1.  Navigate to **All** &gt; **sys\_sg\_mobile\_properties**.

    The **Mobile Properties** list appears.

2.  In the **Mobile Properties** list, select **New**.

3.  On the form, fill in the fields.

<table><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Name of the mobile property record. Enter `ShowEmailSheet` to change the default behavior for the email smart button.

</td></tr><tr><td>

Application

</td><td>

Application scope where the mobile property is applied. To select a different application scope, select the globe icon on the instance banner. Then select **Application scope**: *application\_scope*. For information about how mobile properties are affected by application scope, see Mobile properties.

</td></tr><tr><td>

Description

</td><td>

Description of the mobile property. For example: `Change default behavior for email smart button.`

</td></tr><tr><td>

Type

</td><td>

Data type of the mobile property record. Select **True/False** for the `ShowEmailSheet` property.

</td></tr><tr><td>

Value

</td><td>

Enter one of the following options. If the property isn't set it will hand the mailto URL to the user's configured default mail app. -   To open the email sheet for user to select an email provider to use, enter `true`.
-   To send users to the default email app set on the mobile device, enter `false`.


</td></tr><tr><td>

Active

</td><td>

Whether the mobile property is activated. If the check box is cleared, the mobile property is not activated for use.

</td></tr><tr><td>

Is Public

</td><td>

Determines whether the `ShowEmailSheet` property is included in the API response. Mobile properties with this check box enabled are excluded from the `/user_client` API response.

</td></tr><tr><td>

Mobile App Config

</td><td>

Mobile app configuration to use the mobile property for. This setting limits the mobile property behavior to users who have access to this mobile app configuration.

</td></tr><tr><td>

Mobile Application

</td><td>

Mobile application to send the mobile property to. This setting limits the mobile property behavior to users who have access to this mobile app.

</td></tr></tbody>
</table>4.  Select **Submit**.


## What to do next

After updating this property, the end user must pull to refresh and get the latest feature configurations.

**Parent Topic:**[Mobile properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/mobile/mobile-properties.md)

