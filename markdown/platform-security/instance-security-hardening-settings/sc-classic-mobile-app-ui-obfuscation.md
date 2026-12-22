---
title: Require obfuscation of classic mobile app UI
description: Use the glide.sg.blur\_ui\_when\_backgrounded property to blur the mobile app's UI when the app is moved to the background.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-classic-mobile-app-ui-obfuscation.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Data protection, Hardening settings, Platform Security]
---

# Require obfuscation of classic mobile app UI

Use the **glide.sg.blur\_ui\_when\_backgrounded** property to blur the mobile app's UI when the app is moved to the background.

When the **glide.sg.blur\_ui\_when\_backgrounded** property is not set to `true`, the mobile app's UI remains visible in the app switcher after the app is moved to the background.

To remediate:

1.  Confirm that the current user has the `mobile_admin` role.
2.  Navigate to `/sys_properties_list.do` on the instance.
3.  Confirm that the **glide.sg.blur\_ui\_when\_backgrounded** property exists and is set to `true`.

## More information

<table id="table_jnn_lk2_pvb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Property/Plugin Name

</td><td>

**glide.ui.m.blur\_ui\_when\_backgrounded**

</td></tr><tr><td>

Configuration type

</td><td>

System Properties \(/sys\_properties\_list.do\)

</td></tr><tr><td>

Category

</td><td>

[Authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-authentication.md)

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

Security risk

</td><td>

-   Severity score: 2.4
-   CVSS rating: Low
-   Security risk details: Screen content remains visible in the app switcher when a user switches to another app, which can expose confidential business data or personally identifiable information \(PII\).

</td></tr><tr><td>

Functional impact

</td><td>

When the **glide.sg.blur\_ui\_when\_backgrounded** property is set to `true`, the ServiceNow mobile application blurs its screen content when the app is moved to the background.

 -   On iOS devices, the content is blurred in the app switcher.
-   On Android devices, the content is blurred in the app switcher. Screen sharing, screen recording, and screenshots are also blocked, so shared or recorded screens appear black.

 This property doesn't control Intune-managed ServiceNow mobile apps, which are governed by the data protection policies in the Intune console.

 To revert the behavior for all users, set the property to `false`. To revert it for specific users only, create a mobile property record named `exemptedRoles-glide.sg.blur_ui_when_backgrounded` and enter a comma-separated list of roles in its **Value** field. Users who hold any of those roles receive the opposite of the property's value.

</td></tr></tbody>
</table>To learn more about adding or creating a system property, see [Add a system property](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AddAPropertyUsingSysPropsList.md).

**Parent Topic:**[Data protection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-data-protection.md)

