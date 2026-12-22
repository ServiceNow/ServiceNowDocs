---
title: Disable entity expansion within the XMLDocument2 streaming parser
description: If customizations don't require entity expansion, use the glide.stax.allow\_entity\_resolution property to completely disable external entity expansion. The XML completes parsing but doesn't include any internal or external entities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-disable-entity-expansion.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 2
breadcrumb: [Validation, sanitization, and encoding, Hardening settings, Platform Security]
---

# Disable entity expansion within the XMLDocument2 streaming parser

If customizations don't require entity expansion, use the **glide.stax.allow\_entity\_resolution** property to completely disable external entity expansion. The XML completes parsing but doesn't include any internal or external entities.

If the **glide.stax.allow\_entity\_resolution** property isn't set to the recommended value of `false`, XML entities can be expanded during parsing by the streaming parser \(XMLDocument2\).

To configure this property:

1.  Navigate to `/sys_properties_list.do` on the instance.
2.  Ensure that the **glide.stax.allow\_entity\_resolution** property exists in the sys\_properties table and is set to `false`.

**Warning:** This property's value can't be altered after it's changed. It is non-revertible.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.stax.allow\_entity\_resolution**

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

[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 9.0
-   CVSS rating: Critical
-   Security risk details: XML entity expansion can lead to attacks such as reading system files and denial of service \(DoS\).

</td></tr><tr><td>

Functional impact

</td><td>

Setting the **glide.stax.allow\_entity\_resolution** property to `false` blocks all XML entity resolution in XMLDocument2. This includes entities that the **glide.stax.whitelist\_enabled** allowlist would otherwise permit.

 XML that declares custom entities in a DOCTYPE and references them still parses without an error, but the references are removed. An element that contains only a reference becomes empty. A reference inside text disappears. An attribute value that contains only a reference becomes empty. XML that doesn't use custom entities parses normally, including XML with the predefined entities `&amp;`, `&lt;`, and `&gt;`.

 Because no error is raised, test by comparing results. After setting the property to `false`, replay a representative payload through each script and integration that parses XML with XMLDocument2 and receives payloads with custom entity declarations. Confirm that the parsed values, and any records or actions created from them, match what they were before the change. If a value is empty where a custom entity was referenced, that script or integration depends on entity expansion.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

The **glide.stax.allow\_entity\_resolution** property is the control switch for XML entity handling in XMLDocument2. The **glide.stax.whitelist\_enabled**, **glide.stax.allow\_system\_entities**, and **glide.xml.entity.whitelist** properties take effect only when **glide.stax.allow\_entity\_resolution** is set to `true`. When **glide.stax.allow\_entity\_resolution** is set to `false`, none of those three properties is used.

</td></tr></tbody>
</table>**Parent Topic:**[Validation, sanitization, and encoding](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/validation-sanitization-encoding.md)

