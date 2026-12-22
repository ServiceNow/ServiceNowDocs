---
title: Limit asset read access for base roles
description: Use the sn\_itam\_restrict\_asset\_read property to restrict read access to asset records for users who hold only base roles or no roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-limit-asset-read-access-for-base-roles.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-12"
reading_time_minutes: 2
breadcrumb: [Access control, Hardening settings, Platform Security]
---

# Limit asset read access for base roles

Use the **sn\_itam\_restrict\_asset\_read** property to restrict read access to asset records for users who hold only base roles or no roles.

The **sn\_itam\_restrict\_asset\_read** property controls whether read access to the Asset \[alm\_asset\] table and its child tables is restricted. The restriction applies to users who hold only the base snc\_internal or snc\_external role, or no roles.

At the default value of `true`, these users can read only asset records that reference them. For example, a record can reference them through the **Assigned to**, **Managed by**, **Owned by**, **Reserved for**, **Supported by**, **Attested by**, or **Audited by** fields. When the property is set to `false`, this restriction is removed, and any authenticated user can read every asset record.

Ensure that the property **sn\_itam\_restrict\_asset\_read** doesn't exist in the sys\_properties table or is set to `true`. To make this change, you must have the asset\_system\_admin role or elevate to that role. The recommended value, `true`, is case-sensitive. Any other variation, such as `TRUE` or `True`, is treated as noncompliant.

## More information

<table id="table_z6p_lsu_h2y"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**sn\_itam\_restrict\_asset\_read**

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

[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 6.5
-   CVSS rating: Medium
-   Security risk details: When **sn\_itam\_restrict\_asset\_read** is set to `false`, anyone with basic system access can view detailed information on all company equipment and assets. This information includes serial numbers, locations, assignments, and cost data. This can expose sensitive internal infrastructure details, which might help someone identify valuable targets or misuse that information.

</td></tr><tr><td>

Functional impact

</td><td>

Changing the **sn\_itam\_restrict\_asset\_read** property from `false` to `true` turns on the asset read restriction for the Asset \[alm\_asset\] table and its child tables. Users who have only the base snc\_internal or snc\_external role, or no roles, can read only the asset records that reference them. For example, a record can reference them through the **Assigned to**, **Managed by**, **Owned by**, **Reserved for**, **Supported by**, **Attested by**, or **Audited by** fields.

 Asset records that don't reference the user through those fields, including records where the fields are empty, are no longer visible to these users. Custom portals, reports, or integrations that read asset data as base-role users return fewer records than before.

 Users who have any role beyond the base roles aren't subject to this restriction, and their access continues to be governed by the table's other access controls. Each read adds a small evaluation cost, because the access check evaluates those reference fields for every record.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr><tr><td>

Plugin applicability

</td><td>

com.snc.asset\_management

</td></tr></tbody>
</table>**Parent Topic:**[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

