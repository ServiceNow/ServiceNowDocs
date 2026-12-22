---
title: Enforce query ACLs on text index enabled tables
description: Use the glide.ts.restrict\_search\_calgary, glide.ts.restrict\_search\_v4, and glide.ts.force\_query\_acl properties to enforce query ACLs on keyword searches against Text Index-enabled tables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-enforce-query-acls-on-text-index-enabled-tables.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 2
breadcrumb: [Access control, Hardening settings, Platform Security]
---

# Enforce query ACLs on text index enabled tables

Use the **glide.ts.restrict\_search\_calgary**, **glide.ts.restrict\_search\_v4**, and **glide.ts.force\_query\_acl** properties to enforce query ACLs on keyword searches against Text Index-enabled tables.

These properties ensure that query ACLs are applied to table keyword searches and global searches, providing granular access control over who can query specific data. For more information about query ACLs, see [Query ACLs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/access-control/query-acl-rule.md).

-   The **glide.ts.restrict\_search\_calgary** property enforces query ACLs on keyword searches against Text Index-enabled tables that use v3 and earlier versions. A table-level attribute, ts\_v3\_unrestricted\_search\_table, can exempt specific tables from this enforcement. You can review table attributes on the Text Search Query Range ACL Checker page at https://&lt;instance-name&gt;.service-now.com/ts\_query\_range\_acl\_checker.do.
-   The **glide.ts.restrict\_search\_v4** property enforces Query ACLs on keyword searches against Text Index-enabled tables that use v4.
-   The **glide.ts.force\_query\_acl** property enforces Query ACLs globally across all Text Index-enabled tables, superseding the calgary and v4 properties and any table-level exemptions.

Use one of these remediation strategies:

1.  Ensure that the property **glide.ts.restrict\_search\_calgary** exists in the sys\_properties table and is set to `true`. Ensure that the property **glide.ts.restrict\_search\_v4** doesn't exist in the sys\_properties table or is set to `true`. For every table registered in ts\_index\_name, explicitly set the ts\_v3\_unrestricted\_search\_table table-level configuration to `false` instead of leaving it unset.
2.  Ensure that the property **glide.ts.force\_query\_acl** exists in the sys\_properties table and is set to `true`.

## More information

<table id="table_y2f_hdo_l6t"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

-   **glide.ts.restrict\_search\_calgary**
-   **glide.ts.restrict\_search\_v4**
-   **glide.ts.force\_query\_acl**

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

-   **glide.ts.restrict\_search\_calgary**: true
-   **glide.ts.restrict\_search\_v4**: true
-   **glide.ts.force\_query\_acl**: true

</td></tr><tr><td>

Default value

</td><td>

-   **glide.ts.restrict\_search\_calgary**: false
-   **glide.ts.restrict\_search\_v4**: true
-   **glide.ts.force\_query\_acl**: false

</td></tr><tr><td>

Fallback value

</td><td>

-   **glide.ts.restrict\_search\_calgary**: false
-   **glide.ts.restrict\_search\_v4**: true
-   **glide.ts.force\_query\_acl**: false

</td></tr><tr><td>

Category

</td><td>

[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 5.3
-   CVSS rating: Medium
-   Security risk details: When query ACLs aren't enforced, users with partial field-level access to a table can construct keyword queries. Users can use these queries to infer or extract data they aren't authorized to view, potentially exposing sensitive information.

</td></tr><tr><td>

Functional impact

</td><td>

Enabling query ACL enforcement during search operations might result in certain data no longer being returned to the user if they don't have permissions to query against it.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr></tbody>
</table>**Parent Topic:**[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

