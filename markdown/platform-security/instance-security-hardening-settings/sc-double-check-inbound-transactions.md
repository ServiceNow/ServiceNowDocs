---
title: Double check inbound transactions
description: Use the glide.security.strict.updates property to enable double-checking of security on inbound transactions during form submission. When you set this property to true, it adds an extra layer of table validation before a form renders in the browser.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-double-check-inbound-transactions.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 2
breadcrumb: [Access control, Hardening settings, Platform Security]
---

# Double check inbound transactions

Use the **glide.security.strict.updates** property to enable double-checking of security on inbound transactions during form submission. When you set this property to **true**, it adds an extra layer of table validation before a form renders in the browser.

The **glide.security.strict.updates** system property provides an extra layer of security on form submission/field updates by ensuring only users with the proper permissions are allowed to update a form. If **glide.security.strict.updates** is not set to the recommended value of **true**, then updates aren't strict meaning they can modify fields visible to them regardless of whether they have the appropriate permissions.

To configure this property:

1.  Navigate to `/sys_properties_list.do` on the instance.
2.  Confirm that the **glide.security.strict.updates** property exists in the sys\_properties table and is set to `true`.

**Warning:** This property's value can't be altered after it's changed. It is non-revertible.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.security.strict.updates**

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

false

</td></tr><tr><td>

Category

</td><td>

[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 8.1
-   CVSS rating: High
-   Security risk details: Users may be able to update form fields simply by having visibility into them, regardless of their actual permissions, creating a risk of unauthorized data modification and privilege escalation.

</td></tr><tr><td>

Functional impact

</td><td>

When set to `true`, the platform checks access control rules for every column included in a form submission before applying any of the changes to the record. If the current user lacks write permission on any single column in that submission, the entire update is rejected, including columns the user was otherwise permitted to change.

 Confirm that workflows, UI actions, and client scripts that update multiple fields in one submission don't depend on the permitted columns being saved when an unpermitted column is present in the same submission, since that partial-success behavior no longer occurs when this property is set to `true`.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr></tbody>
</table>To learn more about adding or creating a system property, see [Add a system property](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AddAPropertyUsingSysPropsList.md).

**Parent Topic:**[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

