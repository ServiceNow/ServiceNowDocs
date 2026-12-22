---
title: Enforce role check on sorting tray page
description: Use the glide.sorting.sort\_template\_new.role\_gate.enabled property to limit the context ranking sorting page to users with the itil role and enforce access controls on its record lookups.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-enforce-role-check-on-sorting-tray-page.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-12"
reading_time_minutes: 2
breadcrumb: [Access control, Hardening settings, Platform Security]
---

# Enforce role check on sorting tray page

Use the **glide.sorting.sort\_template\_new.role\_gate.enabled** property to limit the context ranking sorting page to users with the itil role and enforce access controls on its record lookups.

The **glide.sorting.sort\_template\_new.role\_gate.enabled** property controls whether the [Context ranking](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/r_ContextRanking.md) sorting page is limited to users with the itil role. It also controls whether the page's record lookups enforce table and field access controls. If the property isn't set to the recommended value of `true`, the page skips the itil role check and runs record lookups without enforcing access controls.

To configure this property:

1.  Navigate to `/sys_properties_list.do` on the instance.
2.  Ensure that the property **glide.sorting.sort\_template\_new.role\_gate.enabled** doesn't exist in the sys\_properties table or is set to `true`.

## More information

<table id="table_l5b_rvy_e6k"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.sorting.sort\_template\_new.role\_gate.enabled**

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
-   Security risk details: When the **glide.sorting.sort\_template\_new.role\_gate.enabled** property is set to `false`, the context ranking sorting page doesn't apply table and field access controls to the underlying data. As a result, a user who can open the page could read values from tables and fields they aren't authorized to read. This unrestricted access could lead to unauthorized disclosure of sensitive information.

</td></tr><tr><td>

Functional impact

</td><td>

When the **glide.sorting.sort\_template\_new.role\_gate.enabled** property is set to `true`, the context ranking sorting page is available only to users with the itil role. For any other user, the page doesn't display. For users with the itil role, record lookups made by the page enforce table and field read access controls. The ranking dialog might show fewer values, or no records, for a user who lacks read access to the table or field that the dialog is built from. Users with the itil role who already have read access to those tables and fields see no change.

 After you set the property to `true`, open the sorting page as a user with the itil role. Confirm that you can still rank records and that the expected fields appear. Then open the page as a user without the itil role and confirm that it doesn't display.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr><tr><td>

Plugin applicability

</td><td>

com.glide.sorting

</td></tr></tbody>
</table>**Parent Topic:**[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

