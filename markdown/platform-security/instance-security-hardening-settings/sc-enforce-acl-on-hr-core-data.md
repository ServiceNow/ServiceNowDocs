---
title: Enforce ACL on HR Core data
description: Use the glide.enforce\_security\_scope.sn\_hr\_core property to prevent the Human Resources Scoped App: Core \(com.sn\_hr\_core\) plugin from exposing sensitive data to access control lists \(ACLs\) from all other scopes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-enforce-acl-on-hr-core-data.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Access control, Hardening settings, Platform Security]
---

# Enforce ACL on HR Core data

Use the **glide.enforce\_security\_scope.sn\_hr\_core** property to prevent the Human Resources Scoped App: Core \(com.sn\_hr\_core\) plugin from exposing sensitive data to access control lists \(ACLs\) from all other scopes.

The **glide.enforce\_security\_scope.sn\_hr\_core** property limits ACL evaluation on global data tables — including sys\_attachment and sys\_email — to the `sn_hr_core` scope. When set to **true**, ACLs from other scopes can't read HR Core data through those shared tables.

Ensure the property is set to **true** when the Human Resources Scoped App: Core \(com.sn\_hr\_core\) plugin is active.

**Warning:** This property's value can't be altered after it's changed. It is non-revertible.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.enforce\_security\_scope.sn\_hr\_core**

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

Category

</td><td>

[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 6.5
-   CVSS score: Medium
-   Security risk details: If this property is not set to the secure value of true, then data from the Human Resources Scoped App: Core plugin will be exposed to ACLs from all other scopes.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr><tr><td>

References

</td><td>

[Activate Case and Knowledge Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/activate-case-and-knowledge-management-scoped.md)

</td></tr></tbody>
</table>**Parent Topic:**[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

