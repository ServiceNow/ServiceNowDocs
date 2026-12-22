---
title: Set minimum PKCE code verifier length
description: Use the glide.oauth.pkce.external.code\_verifier\_size property to set the length of the PKCE code verifier that the platform generates for OAuth flows with external identity providers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-set-minimum-pkce-code-verifier-length.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-12"
reading_time_minutes: 1
breadcrumb: [Authentication, Hardening settings, Platform Security]
---

# Set minimum PKCE code verifier length

Use the **glide.oauth.pkce.external.code\_verifier\_size** property to set the length of the PKCE code verifier that the platform generates for OAuth flows with external identity providers.

The **glide.oauth.pkce.external.code\_verifier\_size** property sets the character length of the Proof Key for Code Exchange \(PKCE\) code verifier. The platform generates this verifier when it initiates an OAuth Authorization Code flow with an external identity provider. If this property isn't set to a value within the recommended range of `43` to `128`, the generated verifier might have reduced length and entropy.

1.  Ensure the current user has the oauth\_admin role or has elevated to that role.
2.  Navigate to /sys\_properties\_list.do on the instance.
3.  Ensure the **glide.oauth.pkce.external.code\_verifier\_size** property doesn't exist in the sys\_properties table or is set to a value between `43` and `128`.

## More information

<table id="table_c8n_ume_t1g"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.oauth.pkce.external.code\_verifier\_size**

</td></tr><tr><td>

Configuration type

</td><td>

System Properties \(/sys\_properties\_list.do\)

</td></tr><tr><td>

Data type

</td><td>

Integer

</td></tr><tr><td>

Recommended value

</td><td>

43 to 128

</td></tr><tr><td>

Default value

</td><td>

43

</td></tr><tr><td>

Fallback value

</td><td>

43

</td></tr><tr><td>

Category

</td><td>

[Authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-authentication.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 4.8
-   CVSS rating: Medium
-   Security risk details: If this value is set too low, the secret that protects the login process has less randomness. This makes it easier for an attacker who can observe network traffic to guess it and potentially hijack the authentication exchange, which can lead to unauthorized access.

</td></tr><tr><td>

Functional impact

</td><td>

Authentication flows that use external identity providers continue to function as long as the configured length remains within the range supported by the external provider's PKCE implementation. After you change the value, test OAuth Authorization Code login flows with each configured external identity provider to confirm that authentication succeeds.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr><tr><td>

Plugin applicability

</td><td>

com.snc.platform.security.oauth

</td></tr></tbody>
</table>**Parent Topic:**[Authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-authentication.md)

