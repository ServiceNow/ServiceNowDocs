---
title: Enable the hardened java security manager
description: Use the glide.security.manager property to specify the Java class name of the instance's current Java security manager.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-enable-the-hardened-java-security-manager.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-18"
reading_time_minutes: 1
breadcrumb: [Validation, sanitization, and encoding, Hardening settings, Platform Security]
---

# Enable the hardened java security manager

Use the **glide.security.manager** property to specify the Java class name of the instance's current Java security manager.

ServiceNow has standardized on the Contextual Security Manager. If the **glide.security.manager** property is not set to the recommended value of `com.glide.sys.security.ContextualSecurityManager`, the instance may be using an obsolete Java security manager that lacks expected hardening policies.

To configure this property:

1.  Ensure the current user has the `security_admin` role or has elevated to that role.
2.  Navigate to `/sys_properties_list.do` on the instance.
3.  Ensure the **glide.security.manager** property doesn't exist in the sys\_properties table or is set to `com.glide.sys.security.ContextualSecurityManager`.

For more information, see [Contextual Security Manager](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/access-control/r_ContextualSecurity.md).

**Warning:** This property's value can't be altered after it's changed. It is non-revertible.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.security.manager**

</td></tr><tr><td>

Configuration type

</td><td>

System Properties \(/sys\_properties\_list.do\)

</td></tr><tr><td>

Data type

</td><td>

string

</td></tr><tr><td>

Recommended value

</td><td>

com.glide.sys.security.ContextualSecurityManager

</td></tr><tr><td>

Default value

</td><td>

com.glide.sys.security.ContextualSecurityManager

</td></tr><tr><td>

Fallback value

</td><td>

com.glide.sys.security.ContextualSecurityManager

</td></tr><tr><td>

Category

</td><td>

[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 7.2
-   CVSS rating: High
-   Security risk details: Without the Contextual Security Manager, a malicious actor with script execution access might be able to achieve remote code execution on the instance.

</td></tr><tr><td>

Functional impact

</td><td>

No visible impact.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr></tbody>
</table>**Parent Topic:**[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

