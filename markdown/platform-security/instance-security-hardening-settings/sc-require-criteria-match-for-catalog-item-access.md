---
title: Require criteria match for catalog item access
description: Use the glide.sc.catalog\_item.subscription\_enforcement property to control how access to catalog items is enforced when Available for user criteria are defined.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-require-criteria-match-for-catalog-item-access.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-12"
reading_time_minutes: 2
breadcrumb: [Access control, Hardening settings, Platform Security]
---

# Require criteria match for catalog item access

Use the **glide.sc.catalog\_item.subscription\_enforcement** property to control how access to catalog items is enforced when **Available for** user criteria are defined.

The **glide.sc.catalog\_item.subscription\_enforcement** property controls how access to catalog items is enforced when **Available for** user criteria are defined.

At the default value, `allow_bypass`, users get access either by meeting the criteria or through another access method, such as a service subscription. When the property is set to the recommended value of `require_criteria`, users must meet the user criteria, regardless of other access methods.

To configure this property:

1.  Navigate to `/sys_properties_list.do` on the instance.
2.  Ensure that the property **glide.sc.catalog\_item.subscription\_enforcement** is set to `require_criteria`.

## More information

<table id="table_w3j_fna_r5c"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.sc.catalog\_item.subscription\_enforcement**

</td></tr><tr><td>

Configuration type

</td><td>

System Properties \(/sys\_properties\_list.do\)

</td></tr><tr><td>

Data type

</td><td>

Choice list

</td></tr><tr><td>

Recommended value

</td><td>

require\_criteria

</td></tr><tr><td>

Default value

</td><td>

allow\_bypass

</td></tr><tr><td>

Fallback value

</td><td>

allow\_bypass

</td></tr><tr><td>

Category

</td><td>

[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 5.4
-   CVSS rating: Medium
-   Security risk details: Users might get access to restricted catalog items through an access method other than the defined user criteria. In that case, users who were never intended to reach those items can use them. Access through other methods undermines the controls that limit who can request sensitive or regulated catalog items. If this control isn't enforced, the result might be unauthorized access and exposure of information or capabilities beyond a user's authorized scope.

</td></tr><tr><td>

Functional impact

</td><td>

Setting **glide.sc.catalog\_item.subscription\_enforcement** to `require_criteria` helps prevent service subscriptions and other access methods from bypassing active **Available for** user criteria when a requesting user doesn't meet them. As a result, users might lose access they previously had through a subscription.

 Changing the value clears the user items cache. After the change, test catalog item visibility, service subscription access, and AI Search catalog results.

 The default value and the fallback value are both `allow_bypass`. If the property record doesn't exist, the instance behaves as if the property is set to `allow_bypass`.

 Access is evaluated in this order:

 1.  If the user matches prohibited criteria, access is denied. The property doesn't affect this step.
2.  If the user matches allow \(**Available for**\) criteria, access is granted. The property doesn't affect this step.
3.  If the item has active allow criteria and the user doesn't match them, the result depends on the property. This is the only step the property affects.
    1.  With `allow_bypass`, evaluation continues to the extension check, such as a service subscription, which can still grant access.
    2.  With `require_criteria`, access is denied.
4.  If the item has no active allow criteria, the property doesn't apply and access isn't affected.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr><tr><td>

Plugin applicability

</td><td>

com.glideapp.servicecatalog.platform

</td></tr></tbody>
</table>**Parent Topic:**[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

