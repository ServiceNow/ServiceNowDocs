---
title: Enable session timeout for unauthenticated users
description: Use the glide.unauthorized.session\_timeout.enabled property to apply a shorter timeout to sessions that aren't signed in and receive an HTTP 401 response.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-enable-session-timeout-for-unauthenticated-users.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-12"
reading_time_minutes: 2
breadcrumb: [Session management, Hardening settings, Platform Security]
---

# Enable session timeout for unauthenticated users

Use the **glide.unauthorized.session\_timeout.enabled** property to apply a shorter timeout to sessions that aren't signed in and receive an HTTP 401 response.

The **glide.unauthorized.session\_timeout.enabled** property controls whether a session that isn't signed in and receives an HTTP 401 response is limited to the shorter unauthorized-session timeout. If the property isn't set to the recommended value of `true`, those sessions keep the standard session timeout.

1.  Navigate to `/sys_properties_list.do` on the instance.
2.  Ensure that the property **glide.unauthorized.session\_timeout.enabled** doesn't exist in the sys\_properties table or is set to `true`.

## More information

<table id="table_q3m_zio_f8d"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.unauthorized.session\_timeout.enabled**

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

[Session management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-session-management.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 3.3
-   CVSS rating: Low
-   Security risk details: When **glide.unauthorized.session\_timeout.enabled** isn't set to `true`, sessions that aren't signed in and receive an HTTP 401 response aren't limited to a few minutes. Instead, they stay open for the standard session timeout. Longer-lived unauthenticated sessions widen the window for session-based abuse and hold server resources for longer.

</td></tr><tr><td>

Functional impact

</td><td>

When the **glide.unauthorized.session\_timeout.enabled** property is set to `true`, sessions that aren't signed in and receive an HTTP 401 response get a shorter timeout. The timeout is the shorter of these values:

 -   The **glide.unauthorized.session\_timeout** property, which has a default value of 5 minutes
-   The **glide.ui.session\_timeout** property

 After you set the property to `true`, the timeout for these sessions should drop from about 30 minutes to about 5 minutes. Signed-in users shouldn't see any difference.

 To test, make Asynchronous JavaScript and XML \(AJAX\) calls after a session expires. Also test sign-in redirects for unauthenticated users, including through Service Portal and a custom sign-in URL.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr></tbody>
</table>**Parent Topic:**[Session management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-session-management.md)

