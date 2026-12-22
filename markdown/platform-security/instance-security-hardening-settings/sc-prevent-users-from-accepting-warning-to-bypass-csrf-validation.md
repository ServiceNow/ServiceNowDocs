---
title: Prevent users from accepting warning to bypass CSRF validation
description: Reduce the risk of Cross-Site Request Forgery \(CSRF\) by preventing users from accepting warning to bypass CSRF validation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-prevent-users-from-accepting-warning-to-bypass-csrf-validation.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 2
breadcrumb: [Access control, Hardening settings, Platform Security]
---

# Prevent users from accepting warning to bypass CSRF validation

Reduce the risk of Cross-Site Request Forgery \(CSRF\) by preventing users from accepting warning to bypass CSRF validation.

The **glide.security.csrf.strict.validation.mode** property prevents users from accepting a warning that allows a potentially malicious request to be sent to the instance. This warning appears when a POST request fails because it has a mis-matched anti-cross-site request forgery \(anti-CSRF\) token belonging to one of the victim's other active sessions.

If the **glide.security.csrf.strict.validation.mode** property isn't set to the recommended value of `true`, an attacker can craft a CSRF attack. The attack uses a leaked anti-CSRF token that belongs to one of the victim's other active sessions.

A POST request to an instance contains an anti-CSRF token within `sysparm_ck` or `X-UserToken` that matches the user's current session. When this property is set to `false` and the anti-CSRF token is tied to one of the user's other active sessions, the POST request returns a 302 redirection to security\_interceptor.do. That page displays a **Continue** button.

Selecting this button re-submits the request to the instance with a valid anti-CSRF token. When this property is set to `true`, the 302 redirection to the security\_interceptor.do page doesn't display a **Continue** button and the user can't resubmit the request.

Ensure that the **glide.security.csrf.strict.validation.mode** property does not exist or is set to `true`:

1.  Navigate to `/sys_properties_list.do` on the instance.
2.  Ensure that the **glide.security.csrf.strict.validation.mode** property does not exist in the sys\_properties table or is set to `true`.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.security.csrf.strict.validation.mode**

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

 

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 3.7
-   CVSS rating: Low
-   Security risk details:

Cross site request forgery is a significant security risk that violates the integrity of the instance data. An attacker can launch the CSRF attack on any instance user by abusing the trust of the instance user. With the help of social engineering attacks, a user can submit a malformed request to the instance on behalf of the attacker

.


</td></tr><tr><td>

Functional impact

</td><td>

With the secure default value of `true`, users who submit a request with a stale or session-mismatched anti-CSRF token see a rejection page and must reload the page to retry. The request isn't resubmitted automatically.

 Setting the property to `false` offers a one-click **Continue** option to resubmit with a corrected token. This is useful for multi-tab sessions or long-lived Asynchronous JavaScript and XML \(AJAX\) polling. It also enables the `X-AutoResubmit` header for transparent client-side retry through GlideAjax.

 This property requires no plugin activation beyond the standard High Security Settings plugin, and has no measurable performance impact.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr><tr><td>

Plugin applicability

</td><td>

`com.glide.high_security`

</td></tr></tbody>
</table>**Parent Topic:**[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

