---
title: Clear pasteboard when app backgrounds
description: The glide.sg.clear\_pasteboard\_when\_backgrounded property controls whether text copied from the ServiceNow mobile app is kept in the clipboard and pasteboard after the app moves to the background. If it is not set to the recommended value of true, then sensitive information may be disclosed to the Android or iOS clipboard where it can be exposed to other applications on the device.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-require-clearing-pasteboard-when-backgrounding-mobile-application.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 2
breadcrumb: [Data protection, Hardening settings, Platform Security]
---

# Clear pasteboard when app backgrounds

The **glide.sg.clear\_pasteboard\_when\_backgrounded** property controls whether text copied from the ServiceNow mobile app is kept in the clipboard and pasteboard after the app moves to the background. If it is not set to the recommended value of `true`, then sensitive information may be disclosed to the Android or iOS clipboard where it can be exposed to other applications on the device.

The **glide.sg.clear\_pasteboard\_when\_backgrounded** property controls whether text copied from the ServiceNow mobile app is kept in the clipboard and pasteboard after the app moves to the background.

Ensure that the **glide.sg.clear\_pasteboard\_when\_backgrounded** property is set to `true`:

1.  Ensure that the current user has the `mobile_admin` role or has elevated to that role.
2.  Navigate to `/sys_properties_list.do` on the instance.
3.  Ensure that the **glide.sg.clear\_pasteboard\_when\_backgrounded** property exists in the sys\_properties table and is set to `true`.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.sg.clear\_pasteboard\_when\_backgrounded**

</td></tr><tr><td>

Configuration type

</td><td>

System Properties \(/sys\_properties\_list.do\)

</td></tr><tr><td>

Data type

</td><td>

Boolean

</td></tr><tr><td>

Recommended value

</td><td>

true

</td></tr><tr><td>

Default value

</td><td>

false

</td></tr><tr><td>

Fallback value

</td><td>

false

</td></tr><tr><td>

Category

</td><td>

[Data protection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-data-protection.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 3.5
-   CVSS rating: Low
-   Security risk details: Keeping copied text in the clipboard creates a risk of sensitive information disclosure, because other applications on the device can access clipboard data. This can expose credentials, Personally Identifiable Information \(PII\), or confidential business data. Enforcing this property helps prevent unintended data leakage across apps.

</td></tr><tr><td>

Functional impact

</td><td>

When the property is set to `true`, content that's copied to the device clipboard while using the ServiceNow mobile app is cleared when the app moves to the background. As a result, users can't paste text copied in the app into another application.

 To turn off this behavior for all users, set the property to `false`.

 To change the behavior for specific roles only, create a mobile property record in the Mobile Properties \[sys\_sg\_properties\] table:

 1.  On the instance, navigate to `/sys_sg_properties_list.do` and select **New**.
2.  Select the application scope.
3.  In the **Name** field, enter `exemptedRoles-glide.sg.clear_pasteboard_when_backgrounded`.
4.  In the **Value** field, enter a comma-separated list of role names. These roles are the exempted roles.

 Users with an exempted role get the opposite of the behavior that the property sets. For example, if the **Value** field contains `itil`:

 -   When the property is set to `true`, the clipboard is cleared for all users except those with the `itil` role. Users with the `itil` role keep copied text and can paste it into another application.
-   When the property is set to `false`, the clipboard is kept for all users except those with the `itil` role. For users with the `itil` role, copied text is cleared when the app moves to the background.

 To test the behavior:

 1.  Set the property to `true`.
2.  Create the `exemptedRoles` record with one role in the **Value** field.
3.  Identify two test users: one who has that role and one who doesn't.
4.  Sign in to the mobile app as the user who doesn't have the exempted role. Copy text in the app, move the app to the background, and paste into another application. The text doesn't paste.
5.  Repeat step 4 as the user who has the exempted role. The copied text pastes.
6.  Set the property to `false` and repeat steps 4 and 5. The outcomes swap. The copied text pastes for the user without the exempted role, and no text pastes for the user with it.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr></tbody>
</table>**Parent Topic:**[Data protection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-data-protection.md)

