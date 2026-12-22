---
title: Enable HTML Sanitization
description: Use the glide.html.sanitize\_all\_fields property to control sanitization of HTML fields at a global level from a backend Java context.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-html-sanitizer.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 2
breadcrumb: [Validation, sanitization, and encoding, Hardening settings, Platform Security]
---

# Enable HTML Sanitization

Use the **glide.html.sanitize\_all\_fields** property to control sanitization of HTML fields at a global level from a backend Java context.

If the **glide.html.sanitize\_all\_fields** property is not set to the recommended value of **true**, the instance is open to cross-site scripting \(XSS\) attacks in HTML fields.

To configure this property:

1.  Navigate to `/sys_properties_list.do` on the instance.
2.  Set the **glide.html.sanitize\_all\_fields** property to **true**.

**Warning:** This property's value can't be altered after it's changed. It is non-revertible.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Property name

</td><td>

**glide.html.sanitize\_all\_fields**

</td></tr><tr><td>

Configuration type

</td><td>

System Properties \(/sys\_properties\_list.do\)

</td></tr><tr><td>

Category

</td><td>

[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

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

Functional impact

</td><td>

When the **glide.html.sanitize\_all\_fields** property is set to **true**, HTML is sanitized when content is saved in every HTML-type field that doesn't have its **html\_sanitize** dictionary attribute set to **false**. A field that defines an **html\_sanitize\_config** dictionary attribute is sanitized with that configuration, regardless of the property's value. Translated HTML fields, such as the text field of knowledge articles, are governed by the **glide.translated\_html.sanitize\_all\_fields** property instead.

 Markup outside the sanitizer policy, such as iframe elements, inline event handlers, and script elements, is removed from newly saved content. Previously stored content isn't changed.

 The property can be saved only with the value **true**, and its record can't be deleted, so the change can't be reversed. Before you change the property in production, test rich text editing and saving on HTML-type fields in a non-production instance. Also test any integration that writes HTML into those fields.

 To exempt an individual field afterward, set its **html\_sanitize** dictionary attribute to **false**.

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 5.4
-   CVSS rating: Medium
-   Security risk details: An XSS vulnerability can make it easy for an attacker to escalate privileges to higher roles, such as admin.

</td></tr><tr><td>

Workaround

</td><td>

This property sanitizes all HTML fields in the system. If you must enable HTML sanitization on individual fields, see [Enable sanitization on individual fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/t_EnSanitizIndFlds.md).

 You can also configure the inclusion list or exclusion list to sanitize HTML tags and attributes as per your organizations policy.

</td></tr><tr><td>

References

</td><td>

[Enabling HTML sanitizer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/t_ActivateHTMLSanitizer.md)

 [HTML sanitizer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/c_HTMLSanitizer.md)

</td></tr></tbody>
</table>To learn more about adding or creating a system property, see [Add a system property](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AddAPropertyUsingSysPropsList.md).

**Parent Topic:**[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

