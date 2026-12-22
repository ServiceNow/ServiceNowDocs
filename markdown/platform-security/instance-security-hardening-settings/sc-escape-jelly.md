---
title: Escape Jelly script
description: Use the glide.ui.escape\_all\_script property to force escape of all scripts injected into Jelly.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-escape-jelly.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-12-01"
reading_time_minutes: 2
breadcrumb: [Validation, sanitization, and encoding, Hardening settings, Platform Security]
---

# Escape Jelly script

Use the **glide.ui.escape\_all\_script** property to force escape of all scripts injected into Jelly.

This property escapes all the JS and HTML strings included in &lt;j:jelly&gt; ... &lt;/j:jelly&gt; before they are written to the output stream. This prevents several XSS issues.

If **glide.ui.escape\_all\_script** isn't set to the recommended value of `true`, then escaping of scripts injected into Jelly is disabled.

To configure this property:

1.  Ensure the current user has the `security_admin` role or has elevated to that role.
2.  Navigate to `/sys_properties_list.do` on the instance.
3.  Ensure the **glide.ui.escape\_all\_script** property is set to `true`.

**Note:** This property's value can't be altered after it's changed. It is non-revertible.

**Warning:** Be careful when using these tags. If user input is displayed here it can open a security vulnerability.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.ui.escape\_all\_script**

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

true

</td></tr><tr><td>

Category

</td><td>

[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 7.3
-   CVSS rating: High
-   Security risk details: Without this mitigation, the platform becomes widely open to a variety of script injection attacks. An attacker could execute arbitrary Rhino scripts on the instance.

</td></tr><tr><td>

Functional impact

</td><td>

This remediation enforces Jelly escaping at the parser level. It can have a functionality impact on user interaction with the resulting data.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr><tr><td>

Purpose

</td><td>

If the property is not set to **true**, developers have to perform several steps on each custom Jelly script to prevent XSS issues. These steps include locating the Jelly variables being sent to output stream to render on web pages, and performing escaping on each of the following tags:

 `${JS:expression}`

 `${HTML:expression}`

 OR

 `${JS,HTML:expression}`

</td></tr><tr><td>

Workaround

</td><td>

The UI may be affected because some of the scripts and HTML tags designed for rendering on a web page may appear broken. This remediation sends the output encoded page to the browser to render.

 For example, instead of `'my string here'`, it might display '`<u>my string here</u>` as the `<u>` tag was properly escaped. In this case, to prevent escaping, add the NOESC prefix to Jelly expression to prevent JS escaping. For example:

-   Before: \($\[jvar\_context\_menus\]\);
-   After: `($[NOESC:jvar_context_menus]);`
-   Before: $\[jvar\_ui\_policy\_scripts\]
-   After: `$[NOESC:jvar_ui_policy_scripts]`

 **Warning:** Be careful when using these tags. If user input is displayed here it can open a security vulnerability.

</td></tr><tr><td>

References

</td><td>

[High Security Settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/c_HighSecuritySettings.md)

 [Jelly tags](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/scripts/r_JellyTags.md)

</td></tr></tbody>
</table>To learn more about adding or creating a system property, see [Add a system property](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AddAPropertyUsingSysPropsList.md).

**Parent Topic:**[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

