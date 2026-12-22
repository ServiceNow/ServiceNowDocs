---
title: Restrict access to GlideSystemUserSession scriptable API
description: The client callable GlideSystemUserSessionSandbox scriptable API exposes GlideSystemUserSession's addErrorMessageNoSanitization and addInfoMessageNoSanitization methods to the JavaScript sandbox. This allows all users to call this method via script.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-access-glidesystemusersession-scriptable-api.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 1
breadcrumb: [Validation, sanitization, and encoding, Hardening settings, Platform Security]
---

# Restrict access to GlideSystemUserSession scriptable API

The client callable GlideSystemUserSessionSandbox scriptable API exposes GlideSystemUserSession's addErrorMessageNoSanitization and addInfoMessageNoSanitization methods to the JavaScript sandbox. This allows all users to call this method via script.

If the **glide.sandbox.usersession.allow\_unsanitized\_messages** property isn't set to the recommended value of `false`, scripts running in the sandbox can call the session's unsanitized info and error message functions. These functions display a message to the user without sanitizing it. The sandbox is a low-privileged scripting environment that's available to unauthenticated users and users with no roles.

Ensure that the **glide.sandbox.usersession.allow\_unsanitized\_messages** property is set to `false`:

1.  Navigate to `/sys_properties_list.do` on the instance.
2.  Ensure that the **glide.sandbox.usersession.allow\_unsanitized\_messages** property exists in the sys\_properties table and is set to `false`.

**Warning:** This property's value can't be altered after it's changed. It is non-revertible.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.sandbox.usersession.allow\_unsanitized\_messages**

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

false

</td></tr><tr><td>

Default value

</td><td>

false

</td></tr><tr><td>

Fallback value

</td><td>

true

</td></tr><tr><td>

Category

</td><td>

[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 8.1
-   CVSS rating: High
-   Security risk details: Displaying unsanitized input to users is risky because the input might contain malicious code that runs in the user's browser. Attackers can use this for traditional reflected cross-site scripting \(XSS\) attacks, which can be used in multiple scenarios, including session hijacking.

</td></tr><tr><td>

Functional impact

</td><td>

When the property is set to `false`, calls from scoped scripts to the two unsanitized message functions fail silently. No message is displayed, and no exception is thrown.

 When the property is set to `true`, legacy scoped app behavior is restored for messages that contain raw HTML or JavaScript. Each call generates an internal tracking log entry.

 This property has no performance impact in either state and has no license or plugin dependencies.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr></tbody>
</table>**Parent Topic:**[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

