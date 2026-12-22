---
title: Disable resolution of XML system entities
description: Use the glide.stax.allow\_system\_entities property to prevent the Streaming API for XML \(StAX\)-based XML parser from resolving SYSTEM entities during XML processing.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-disable\_resolution-of-xml-system-entities.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-12"
reading_time_minutes: 1
breadcrumb: [Validation, sanitization, and encoding, Hardening settings, Platform Security]
---

# Disable resolution of XML system entities

Use the **glide.stax.allow\_system\_entities** property to prevent the Streaming API for XML \(StAX\)-based XML parser from resolving SYSTEM entities during XML processing.

The **glide.stax.allow\_system\_entities** property controls whether the StAX–based XML parser resolves SYSTEM entities during XML processing.

If the property isn't set to the recommended value of `false`, SYSTEM entity resolution is permitted when entity resolution is enabled and the external entity allowlist is disabled. In that case, the parser can dereference arbitrary SYSTEM entities.

Ensure that the property **glide.stax.allow\_system\_entities** doesn't exist in the sys\_properties table or is set to `false`.

**Warning:** This property's value can't be altered after it's changed. It is non-revertible.

## More information

<table id="table_t6r_bhn_q3j"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.stax.allow\_system\_entities**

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

false

</td></tr><tr><td>

Category

</td><td>

[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 5.9
-   CVSS rating: Medium
-   Security risk details: When an XML parser resolves externally defined SYSTEM entities, an attacker who submits crafted XML can make the parser read local files from the server. For example, the parser can read these files through a file:// location. The result can be disclosure of sensitive data.

</td></tr><tr><td>

Functional impact

</td><td>

Setting the **glide.stax.allow\_system\_entities** property to `false` stops the XML document streaming parser from resolving external entities that use non-HTTP locations, such as file://. This applies when entity resolution is enabled and the entity allowlist is disabled. External entities with an http or https location are still resolved in that mode. The property has no effect while the allowlist is enabled, which is the default, or while entity resolution is disabled.

 To validate the change, submit XML payloads through scripts and integrations that parse XML with the XMLDocument2 API and depend on file-based external entities. Confirm that the parsed values are unchanged.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr></tbody>
</table>**Parent Topic:**[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

