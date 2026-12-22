---
title: Restrict knowledge bases access
description: Use the glide.knowman.block\_access\_with\_no\_user\_criteria property to control access to knowledge bases that don't have user criteria defined.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-restrict-knowledge-bases-access.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Access control, Hardening settings, Platform Security]
---

# Restrict knowledge bases access

Use the **glide.knowman.block\_access\_with\_no\_user\_criteria** property to control access to knowledge bases that don't have user criteria defined.

If the **glide.knowman.block\_access\_with\_no\_user\_criteria** property isn't set to the recommended value of **true**, knowledge bases that don't have **Can read** or **Can contribute** user criteria is set to readable and writable by all users.

Set the **glide.knowman.block\_access\_with\_no\_user\_criteria** property to **true**.

**Warning:** This property's value can't be altered after it's changed. It is non-revertible.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.knowman.block\_access\_with\_no\_user\_criteria**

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

-   Severity score: 9.1
-   CVSS rating: Critical
-   Security risk details: Knowledge bases that lack explicit **Can read** or **Can contribute** user criteria might become accessible and editable by all users. This can lead to unauthorized access and modification of sensitive knowledge content.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr><tr><td>

Functional impact

</td><td>

With the secure default value of **true**, any knowledge base that's missing **Can read** or **Can contribute** user criteria is treated as inaccessible rather than open. The info message that warns when a knowledge base's user criteria are empty, and the accessibility guidance that the Knowledge Article form shows authors when they select a knowledge base, appear only when the property is set to a value other than **true**. This property has no meaningful performance cost.

</td></tr></tbody>
</table>**Parent Topic:**[Access control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-access-control.md)

