---
title: Restrict downloadable MIME types
description: Use the glide.ui.attachment.force\_download\_all\_mime\_types property to download all Multipurpose Internet Mail Extensions \(MIME\) types to the client instead of rendering them inline in the browser.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-downloadable-mime-type-denylist.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-12-03"
reading_time_minutes: 1
breadcrumb: [Validation, sanitization, and encoding, Hardening settings, Platform Security]
---

# Restrict downloadable MIME types

Use the **glide.ui.attachment.force\_download\_all\_mime\_types** property to download all Multipurpose Internet Mail Extensions \(MIME\) types to the client instead of rendering them inline in the browser.

If the **glide.ui.attachment.force\_download\_all\_mime\_types** property is set to `true`, it overrides the **glide.ui.attachment.download\_mime\_types** property. All MIME types are then downloaded rather than rendered by the browser.

For example, downloading text/html forces a HTML file to download to the client as a file rather than display inline in the browser. This prevents a cross-site scripting \(XSS\) attack.

Ensure that the property **glide.ui.attachment.force\_download\_all\_mime\_types** is set to `true`. If the property doesn't exist in the `sys_properties` table, the default value is `false`.

**Note:** The security\_admin role is required to edit the property.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.ui.attachment.force\_download\_all\_mime\_types**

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

-   Severity score: 6.4 \(Common Vulnerability Scoring System, CVSS\)
-   CVSS rating: Medium
-   Security risk details: XSS can lead to easily attained privilege escalation to higher roles such as admin where more lateral movement can be taken.

</td></tr><tr><td>

Functional impact

</td><td>

This remediation enforces performance of validation checks before performing an action when you click an attachment in an application. There is no potential impact, but the user experience is altered.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr></tbody>
</table>**Parent Topic:**[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

