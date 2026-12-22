---
title: Prevent usage of 3DES keys
description: Disable the use of 3DES static keys on your instance with a system property.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/instance-security-hardening-settings/sc-prevent-usage-of-3des-keys.html
release: brazil
product: Instance Security Hardening Settings
classification: instance-security-hardening-settings
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Stored cryptography, Hardening settings, Platform Security]
---

# Prevent usage of 3DES keys

Disable the use of 3DES static keys on your instance with a system property.

Use the **glide.security.3des.static\_keys\_usable** system property to disable the usage of 3DES static keys on your instance. This property is set automatically by the platform's TDES Key Removal Job \(`TDESKeyRemovalJob`\), a scheduled job in the System Scheduler \[sys\_trigger\] table. After your instance has finished migrating off 3DES, the job runs automatically; you don't run or configure it. The job waits an initial period, sets this property to **false**, and then deletes the 3DES static keys after a retention period.

The job tracks its progress in the **glide.security.3des.removal\_job\_status** property, which moves through the values `NEW`, `READY`, `KEYS_DEACTIVATED`, and `KEYS_REMOVED`. If this property isn't set to **false** when the status is `KEYS_DEACTIVATED`, the job waits until it is before deleting the 3DES static keys.

Ensure the **glide.security.3des.static\_keys\_usable** exists on the System Properties \[sys\_properties\] table and is set to **false**. Review [KB1704481](https://support.servicenow.com/kb_view.do?sysparm_article=KB1704481) \(link requires ServiceNow Support account\) for further information on 3DES deprecation.

**Note:** This property has been deprecated and will be removed in a future baseline.

## More information

<table id="table_hhv_dvg_1xb"><thead><tr><th>

Attribute

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Configuration name

</td><td>

**glide.security.3des.static\_keys\_usable**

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

false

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

[Stored cryptography](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-stored-cryptography.md)

</td></tr><tr><td>

Security risk

</td><td>

-   Severity score: 5
-   CVSS score: Medium
-   3DES is deprecated, and the use of 3DES and 3DES static keys outside of temporary backwards compatibility isn’t recommended. Continued use may lead to situations of sensitive information disclosure if a user were to obtain access to encrypted data.

</td></tr><tr><td>

Functional impact

</td><td>

When set to **false**, there may be unlikely situations where code and data residing on the instance still relied on by 3DES static keys are now inaccessible.

</td></tr><tr><td>

Dependencies and prerequisites

</td><td>

The property **glide.security.3des.removal\_job\_status** acts as a readiness gate. The scheduled job walks through deactivating/rotating out old 3DES static keys, and that job reports its progress via this status property. Until that job reports it's done \(KEYS\_DEACTIVATED or RESUPPLIED\), it's not yet possible to flip **glide.security.3des.static\_keys\_usable** to **false**, because doing so prematurely could break decryption of data still encrypted with those static keys.

</td></tr></tbody>
</table>To learn more about adding or creating a system property, see [Add a system property](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_AddAPropertyUsingSysPropsList.md).

**Parent Topic:**[Stored cryptography](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/instance-security-hardening-settings/sc-stored-cryptography.md)

