---
title: Restrict HR case updates from personal emails
description: Use the sn\_hr\_core.restrict\_guest\_email property to control whether an HR case can be updated by an email reply sent from a personal email account.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-restrict-hr-case-updates-from.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-11-18"
reading_time_minutes: 1
breadcrumb: [Data protection, Hardening settings, Platform Security]
---

# Restrict HR case updates from personal emails

Use the **sn\_hr\_core.restrict\_guest\_email** property to control whether an HR case can be updated by an email reply sent from a personal email account.

If the **sn\_hr\_core.restrict\_guest\_email** property isn't set to the recommended value of **true**, a reply from a personal email account can add content to the case work notes.

Set the **sn\_hr\_core.restrict\_guest\_email** property to **true**:

1.  Ensure the current user has the `sn_hr_core.admin` role or has elevated to that role.
2.  Navigate to `/sys_properties_list.do` on the instance.
3.  Ensure the **sn\_hr\_core.restrict\_guest\_email** property doesn't exist in the sys\_properties table or is set to `true`.

## More information

<table id="table_ajc_b43_3kb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**sn\_hr\_core.restrict\_guest\_email**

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

[Data protection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-data-protection.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 3.5
-   CVSS rating: Low
-   Security risk details: When the property isn't set to **true**, a reply from a personal email account can update an HR case. Administrators can't verify the identity or security posture of personal email accounts, which can be insecure or compromised. This creates a risk of minor confidentiality and integrity issues for sensitive HR case information.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

None

</td></tr><tr><td>

Functional impact

</td><td>

When the **sn\_hr\_core.restrict\_guest\_email** property is set to **true**, an email reply from a personal email account can't update an HR case. The Human Resources: Core application installs the property set to **false**, so employees who reply to HR case emails from personal accounts can no longer update their cases after the change.

 HR teams often work with people who use external email accounts, so leaving the property set to **false** can be the intended configuration. Set it to **true** only if your HR process doesn't rely on case updates from personal email accounts.

 To validate the change, reply to an HR case email from a personal email account and confirm that the case isn't updated. Then reply from a work email account and confirm that the case is updated.

</td></tr></tbody>
</table>**Parent Topic:**[Data protection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-data-protection.md)

