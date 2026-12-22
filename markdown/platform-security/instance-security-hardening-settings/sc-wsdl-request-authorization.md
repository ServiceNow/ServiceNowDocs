---
title: Require authorization for WSDL request
description: Use the glide.basicauth.required.wsdl property to designate if incoming WSDL \(Web Services Description Language\) requests should require basic authentication.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-wsdl-request-authorization.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [API and web service, Hardening settings, Platform Security]
---

# Require authorization for WSDL request

Use the **glide.basicauth.required.wsdl** property to designate if incoming WSDL \(Web Services Description Language\) requests should require basic authentication.

If **glide.basicauth.required.wsdl** system property is not set to the recommended value of **true**, then Basic Authentication for WSDL requests are turned off. WSDL is a protocol that is used to describe web services such as instance table schema, and is not a mechanism for sharing the data within tables. Setting this property to **true** allows for disclosure of table schema to unauthenticated users.

Ensure the property **glide.basicauth.required.wsdl** exists in the System Properties \[sys\_properties\] table and is set to **true**.

**Note:** If you choose not to require basic authentication for incoming WSDL requests, you must modify Access Control \(ACL\) rules to enable guest users to access the WSDL content.

## More information

**Warning:** This property's value can't be altered after it's changed. It is non-revertible.

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.basicauth.required.wsdl**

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

-   Severity score: 5.3
-   CVSS rating: Medium
-   Security risk details: Unauthenticated access to WSDL Requests, when combined with misconfigured guest user role, poses a risk of unauthorized table schema exposure.

</td></tr><tr><td>

Functional impact

</td><td>

With the secure default value of **true**, WSDL requests require valid basic auth credentials before the document is generated. This is the standard for typical Simple Object Access Protocol \(SOAP\) workflows, and no configuration is needed. Setting this property to **false** removes the auth prompt for tooling that can't supply basic-auth headers, but you must update the corresponding access control list \(ACL\) rule to maintain proper access scoping. This property has no performance impact.

 When the **glide.basicauth.required.wsdl** property doesn't exist, WSDL requests require authentication unless the **glide.security.httpauthprocessor.block.guest.user** property is set to **false**.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

When the **glide.basicauth.required.wsdl** property doesn't exist, WSDL requests require authentication unless the **glide.security.httpauthprocessor.block.guest.user** property is set to **false**.

</td></tr></tbody>
</table>**Parent Topic:**[API and web service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-api-web-service.md)

