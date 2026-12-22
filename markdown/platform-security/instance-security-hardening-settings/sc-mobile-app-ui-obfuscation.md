---
title: Require obfuscation of mobile app UI
description: Use the glide.sg.blur\_ui\_when\_backgrounded property to blur the mobile app UI when the app runs in the background.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-mobile-app-ui-obfuscation.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 1
breadcrumb: [Data protection, Hardening settings, Platform Security]
---

# Require obfuscation of mobile app UI

Use the **glide.sg.blur\_ui\_when\_backgrounded** property to blur the mobile app UI when the app runs in the background.

If the **glide.sg.blur\_ui\_when\_backgrounded** property isn't set to **true**, the mobile app's UI is visible in the app switcher once the app is backgrounded.

To configure this property:

1.  Ensure the current user has the `mobile_admin` role.
2.  Navigate to `/sys_properties_list.do` on the instance.
3.  Ensure the **glide.sg.blur\_ui\_when\_backgrounded** property exists and is set to **true**.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.sg.blur\_ui\_when\_backgrounded**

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

-   Severity score: 2.4
-   CVSS rating: Low
-   Security risk details: Sensitive information might be disclosed. The app's screen content remains visible in the app switcher after a user switches to another application. This can expose confidential business data or personally identifiable information \(PII\).

</td></tr><tr><td>

Functional impact

</td><td>

When the property is set to `true`, the ServiceNow mobile app blurs its screen content when the app moves to the background.

 On iOS devices, the content is blurred in the app switcher.

 On Android devices, the content is blurred in the app switcher. The content is also blocked from screen sharing, screen recording, and screenshots, so shared or recorded screens appear black.

 The property doesn't control Intune-managed ServiceNow mobile apps. The data protection policies in the Intune console govern those apps.

 To revert the behavior for all users, set the property to `false`.

 To revert the behavior for specific users only, create a mobile property record named **exemptedRoles-glide.sg.blur\_ui\_when\_backgrounded**. Enter a comma-separated list of roles in its **Value** field. Users who hold any of those roles receive the opposite of the property value.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr><tr><td>

References

</td><td>

[Require obfuscation of classic mobile app UI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-classic-mobile-app-ui-obfuscation.md)

</td></tr></tbody>
</table>**Parent Topic:**[Data protection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-data-protection.md)

