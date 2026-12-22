---
title: Enable Jelly JS interpolation protection for nested expressions
description: Manage the interpolation protection on your instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-enable-jelly-js-interpolation-protection-for-nested-expressions.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 2
breadcrumb: [Validation, sanitization, and encoding, Hardening settings, Platform Security]
---

# Enable Jelly JS interpolation protection for nested expressions

Manage the interpolation protection on your instance.

The **glide.ui.jelly.js\_interpolation.protect\_nested\_expressions** property controls whether a Jelly expression that is nested inside another Jelly expression is escaped before it is interpolated into server-side JavaScript on a Jelly page. When the property is set to `true`, nested expressions are escaped. When the property is set to `false`, nested expressions are interpolated without being escaped.

1.  Navigate to `/sys_properties_list.do` on the instance.
2.  Ensure that the **glide.ui.jelly.js\_interpolation.protect\_nested\_expressions** property doesn't exist in the sys\_properties table or is set to `true`.

**Warning:** This property's value can't be altered after it's changed. It is non-revertible.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.ui.jelly.js\_interpolation.protect\_nested\_expressions**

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

true

</td></tr><tr><td>

Fallback value

</td><td>

false

</td></tr><tr><td>

Category

</td><td>

[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 9
-   CVSS rating: Critical
-   Security risk details: If the **glide.ui.jelly.js\_interpolation.protect\_nested\_expressions** property isn't set to `true`, a malicious actor might send a crafted GET parameter to a Jelly page. The contents of that parameter are then evaluated as server-side JavaScript with admin privileges.

</td></tr><tr><td>

Functional impact

</td><td>

At the default value of `true`, the **glide.ui.jelly.js\_interpolation.protect\_nested\_expressions** property is transparent to normal use. Nested `${...}` expressions in UI pages, UI macros, and Jelly templates are escaped and render as expected.

 The impact falls on existing customizations. Any Jelly customization that relies on a nested expression being expanded at render time might render incorrectly with the default value. Setting the property to `false` restores the legacy expansion path. Nested expressions are escaped only when the **glide.ui.jelly.js\_interpolation.protect** property is also set to `true`.

 No instance restart is needed. The value is applied when a Jelly expression is parsed, so pages that were already parsed and cached might not reflect a change until the instance cache is cleared.

 To test the property:

 1.  Confirm that the **glide.ui.jelly.js\_interpolation.protect** property is set to `true`.
2.  Find the custom UI pages, UI macros, and Jelly templates that place one `${...}` expression inside another within JavaScript.
3.  Test each one with the nested expression both inside and outside a quoted string, using values that contain quotes and other special characters.
4.  Confirm that the page renders, that its JavaScript runs without errors in the browser console, and that the nested expressions produce the values the page expects.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

The **glide.ui.jelly.js\_interpolation.protect\_nested\_expressions** property has an effect only when the **glide.ui.jelly.js\_interpolation.protect** property is set to `true`. When **glide.ui.jelly.js\_interpolation.protect** isn't set to `true`, nested Jelly expressions aren't escaped, regardless of the value of **glide.ui.jelly.js\_interpolation.protect\_nested\_expressions**.

</td></tr></tbody>
</table>**Parent Topic:**[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

