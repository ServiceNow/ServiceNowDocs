---
title: Reduce the scope of the IP allow List for an instance
description: Use the glide.ip.authenticate.strict property to specify IP ranges that can make inbound connections on an instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-ip-addresses-access-allowlist.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 3
breadcrumb: [Architecture, design, and threat modeling, Hardening settings, Platform Security]
---

# Reduce the scope of the IP allow List for an instance

Use the **glide.ip.authenticate.strict** property to specify IP ranges that can make inbound connections on an instance.

Use the **glide.ip.authenticate.strict** property to reduce the scope of the IP allow list of an instance and restrict the IP addresses that ServiceNow personnel can use to make inbound/outbound connections to an instance. The exact IP ranges removed from the IP allow list by this property may be adjusted over time as the ServiceNow internal network changes. When set to true, **glide.ip.authenticate.strict** always guarantees an IP allow list that is equal to or more restrictive than the default.

When **glide.ip.authenticate.strict** is set to `true`, inbound requests are validated against **glide.ip.authenticate.allow.secured** instead of the default **glide.ip.authenticate.allow** list. The **glide.ip.authenticate.allow.secured** property contains a more restricted set of ServiceNow IP ranges, limited to ServiceNow's secure VPN and data center ranges. Outbound requests are validated against **glide.ip.outbound.authenticate.allow.secured** in the same way.

For self-hosted instances only, if the self-hosted override is enabled \(`glide.ip.authenticate.allow.secured.self_hosted_enabled=true`\), the inbound list uses **glide.ip.authenticate.allow.secured.self\_hosted\_list** instead of **glide.ip.authenticate.allow.secured**. This override applies to inbound requests only. Outbound requests always use **glide.ip.outbound.authenticate.allow.secured**, regardless of self-hosted status.

Regardless of the value of **glide.ip.authenticate.strict** or if the instance is self-hosted, the allow list includes IP addresses in the **glide.custom.ip.authenticate.allow** and **glide.custom.ip.outbound.authenticate.allow** system properties, if defined.

All IP list properties share the same format, which is a comma separated range of IP addresses in IPv4 or IPv6 format. IP ranges are specified using a hyphen \(10.0.10.14-10.0.10.19\), using CIDR notation \(10.0.10.0/24\), or consist of a single IP address \(10.0.10.5\). At runtime, you can make additions to the IP allow list by adding entries to the IP Address Access Controls \[ip\_access\] table. This table can also be used to explicitly deny IP ranges access to an instance.

The IP allowlist associated with this configuration is managed by ServiceNow and is not configurable by the customer.

**Warning:** The value for this property is a no DB override. It can't be altered or overridden.

## More information

<table id="table_hhv_dvg_1xb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

-   **glide.ip.authenticate.strict**
-   **glide.ip.authenticate.allow.secured**

</td></tr><tr><td>

Configuration type

</td><td>

System Properties \(/sys\_properties\_list.do\)

</td></tr><tr><td>

Data type

</td><td>

-   Boolean
-   String

</td></tr><tr><td>

Recommended value

</td><td>

-   true
-   Managed by ServiceNow. Contains ServiceNow data center and secure VPN IP ranges. This value is deployed automatically and cannot be modified by customers.

</td></tr><tr><td>

Default value

</td><td>

-   false
-   &lt;empty&gt;

</td></tr><tr><td>

Fallback value

</td><td>

-   false
-   &lt;empty&gt;

</td></tr><tr><td>

Category

</td><td>

[Architecture, design, and threat modeling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-architecture-design-threat-molding.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 4.3
-   CVSS rating: Medium
-   Security risk details: Broader access increases the risk of unauthorized or unnecessary access to the instance by non-essential internal users, such as support or sales staff. It also reduces control over privileged access. Enforcing strict IP authentication limits connectivity to essential infrastructure, strengthening security and reducing exposure to insider threats or misconfiguration.

</td></tr><tr><td>

Functional impact

</td><td>

This should have no functional impact. It may restrict non-essential ServiceNow personnel from accessing an instance. However, these individuals don't generally require access to such instances. If access is required, you can grant it on a case-by-case basis using the IP Address Access Controls \[ip\_access\] table.

 This feature is unrelated to Adaptive Authentication and doesn't conflict with it. This property controls the network ranges that ServiceNow personnel and systems can connect from. Adaptive Authentication controls how end users authenticate to the instance. Enabling one has no effect on the other.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr></tbody>
</table>To learn more about adding or creating a system property, see [Add a system property](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AddAPropertyUsingSysPropsList.md).

**Parent Topic:**[Architecture, design, and threat modeling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-architecture-design-threat-molding.md)

