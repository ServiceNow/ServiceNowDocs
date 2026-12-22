---
title: Enable ACLs to control live profile details
description: Set the glide.live\_profile.details property to ACL or STRICT\_ACL to prevent unauthorized users from viewing sensitive live profile information in the live feed feature.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-enable-acls-to-control-live-profile-details.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 2
breadcrumb: [Access control, Hardening settings, Platform Security]
---

# Enable ACLs to control live profile details

Set the **glide.live\_profile.details** property to **ACL** or **STRICT\_ACL** to prevent unauthorized users from viewing sensitive live profile information in the live feed feature.

Use the **glide.live\_profile.details** property to control how much of a user's live profile information other users can see in the live feed feature.

Live profile information falls into two groups. Detail fields include job title, phone numbers, email address, company name, location, and department. Identity fields are the user's display name, avatar, and presence status.

-   If the property is set to **Show**, or if the property doesn't exist, both groups of fields are visible to all users regardless of access control lists \(ACLs\).
-   If the property is set to **STRICT\_ACL**, both groups of fields are shown or hidden based on the viewing user's ACLs. This is the only value that extends ACL enforcement to the display name, avatar, and presence status.
-   If the property is set to **ACL**, detail fields are shown or hidden based on the viewing user's ACLs. Identity fields aren't covered by this setting and remain visible to all users regardless of ACLs.
-   If the property is set to **Hide**, detail fields are hidden from all users regardless of ACLs. Identity fields aren't covered by this setting and remain visible to all users.

To configure this property:

1.  Navigate to `/sys_properties_list.do` on the instance.
2.  Ensure the **glide.live\_profile.details** property exists in the sys\_properties table and is set to **ACL** or **STRICT\_ACL**.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.live\_profile.details**

</td></tr><tr><td>

Configuration type

</td><td>

System Properties \(/sys\_properties\_list.do\)

</td></tr><tr><td>

Data type

</td><td>

String

</td></tr><tr><td>

Recommended value

</td><td>

ACL or STRICT\_ACL

</td></tr><tr><td>

Default value

</td><td>

ACL

</td></tr><tr><td>

Fallback value

</td><td>

&lt;empty string&gt;

</td></tr><tr><td>

Category

</td><td>

[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 4.3
-   CVSS rating: Medium
-   Security risk details: Exposing sensitive user information, such as company affiliation and contact details, to unauthorized users increases the risk of data leakage. It can also violate privacy controls if ACLs aren't enforced.

</td></tr><tr><td>

Functional impact

</td><td>

Both **ACL** and **STRICT\_ACL** restrict a user's live profile detail fields, such as company affiliation and contact information, based on the viewing user's ACLs.

 **STRICT\_ACL** also restricts the display name, avatar, and presence status based on the viewing user's ACLs. **ACL** leaves those fields visible regardless of ACLs.

 If read ACLs aren't already configured on these fields, switching from **ACL** to **STRICT\_ACL** might cause some users' profiles to appear as anonymous. Before you make that change, verify the read ACLs on the relevant live profile fields.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr></tbody>
</table>To learn more about adding or creating a system property, see [Add a system property](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AddAPropertyUsingSysPropsList.md).

**Parent Topic:**[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

