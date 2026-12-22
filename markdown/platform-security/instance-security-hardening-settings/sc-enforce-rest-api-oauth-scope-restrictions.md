---
title: Enforce REST API OAuth scope restrictions
description: Use the com.glide.rest.api.auth.scope.check.enable property to check REST API requests that use an OAuth access token against the token's auth scopes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-enforce-rest-api-oauth-scope-restrictions.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-12"
reading_time_minutes: 2
breadcrumb: [API and web service, Hardening settings, Platform Security]
---

# Enforce REST API OAuth scope restrictions

Use the **com.glide.rest.api.auth.scope.check.enable** property to check REST API requests that use an OAuth access token against the token's auth scopes.

The **com.glide.rest.api.auth.scope.check.enable** property controls whether REST API requests that use an OAuth access token are checked against the REST APIs that the token's auth scopes allow. If the property isn't set to the recommended value of `true`, this check is skipped for every REST request.

To configure this property:

1.  Navigate to `/sys_properties_list.do` on the instance.
2.  Ensure that the property **com.glide.rest.api.auth.scope.check.enable** doesn't exist in the `sys_properties` table or is set to `true`.

## More information

<table id="table_g2n_vqe_k6z"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**com.glide.rest.api.auth.scope.check.enable**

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

[API and web service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-api-web-service.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 8.1
-   CVSS rating: High
-   Security risk details: An OAuth credential might be issued for a narrow, limited purpose. When **com.glide.rest.api.auth.scope.check.enable** is set to `false`, that credential is not restricted to the REST APIs linked to its auth scopes. The client holding the credential can call any REST API that the credential's user is allowed to call. This unrestricted access could expose data or functions beyond what was originally granted to the client.

</td></tr><tr><td>

Functional impact

</td><td>

When the **com.glide.rest.api.auth.scope.check.enable** property is set to `true`, REST API requests are checked against the OAuth client's auth scopes. This check applies to requests authenticated with an OAuth access token or OpenID Connect \(OIDC\) token. A client that doesn't hold the useraccount auth scope can call only the REST APIs linked to one of its auth scopes. A call to a REST API with no linked auth scope is rejected, unless the client is configured for unrestricted access.

 Requests from interactive user sessions, basic authentication, and certificate authentication aren't checked.

 After you set the property to `true`, test each REST integration that uses OAuth tokens and confirm that it still reaches its intended endpoints. A call that lacks a required auth scope returns the error "Missing required api access scope", followed by the scope name. A call to a REST API with no linked auth scope returns the error "Access to unscoped api is not allowed".

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

The **com.glide.rest.api.auth.scope.check.enable** property requires the REST API Auth Scope plugin \(com.glide.rest.auth.scope\) to be active. When the plugin is inactive, OAuth scope enforcement doesn't run and the property has no effect.

</td></tr></tbody>
</table>**Parent Topic:**[API and web service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-api-web-service.md)

